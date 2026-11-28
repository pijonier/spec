# Plan

## Parts

```text
 a device                                the host
┌───────────────────────────┐          ┌─────────────────────────────────────────────┐
│ the platform's interface   │          │ the server                                   │
│ (GTK, Compose, WinUI, …)   │          │  ├ projects    an engine + devcontainer CLI  │
│          ▲ view-models     │          │  ├ injections  what a container is handed    │
│ core + client (Rust,       │◄────────►│  ├ agents      sessions: list, state, resume │
│ local cache)               │          │  ├ host        metrics, housekeeping, alerts │
└───────────────────────────┘          │  ├ sources     GitHub and others → cache     │
 pij: the same client, in a terminal    │  ├ tasks       things to do by hand          │
                                        │  └ MCP         the same actions, for agents  │
                                        └─────────────────────────────────────────────┘
```

## The server

A single executable, `pijonier`, written in Rust, running as an ordinary user on the host, with
its state in one SQLite file. It listens on a Unix socket in the user's runtime directory and
speaks HTTP with JSON on it; `pij` and the apps are its clients.

### Projects

A project is a dev container and what it works on.

- Start, stop, pause, resume and rebuild a container; run a command in one.
- **Projects are declared.** The server keeps their list; a project's container carries the
  label `pijonier.project`, and a container without it is none of the server's business.
- **The engine is Pijonier's own**: a rootless engine (Docker rootless or Podman) that holds the
  projects' containers and nothing else, never the host's root Docker. The server talks to it
  through the Docker Engine API for state and actions, and leaves `devcontainer.json` (features,
  lifecycle commands) to the reference devcontainer CLI.
- **A build runs in the background.** The apps show its current step, the time elapsed, and a
  warning when it has printed nothing for a while.
- **Starting is done in two phases**, so that injections land before the container's lifecycle
  commands run: create the container without its post-create commands, inject, then run them.
- **A rebuild never leaves a project without a container**: the new image is built first, and
  the current container is kept when the build fails. A rebuild is refused while the container
  is in use, unless forced.
- **Before a start, the checkouts are moved to their default branch** only when nothing can be
  lost (no local change, no unpushed commit); generated files do not count as changes.
- Adding a project sets up what the host needs for it; removing one says first what would be
  lost (unpushed work, volumes) and asks for a confirmation.

### Idle containers

A container that nobody uses is stopped after a delay (an hour by default); its volumes and
clones are kept.

- A container is *in use* while anything runs in it beyond its baseline (its init, the agent's
  remote-control server, what the devcontainer features keep running): an editor server, a dev
  server, a build, an attached terminal.
- An agent session is not use by itself, since it stays alive after its work is done: it counts
  through its transcript, as activity at the time of its last write.
- An editor server whose client is gone is not use.
- The apps say what keeps a container alive.

### Housekeeping

- Before a container stops: the agent's stale scratch directories; and, when the disk is nearly
  full, the caches marked with a `CACHEDIR.TAG` that nothing touched for a week. Cargo marks its
  `target/` directories this way.
- **Cache volumes.** A named volume that a project declares as a cache (a build output directory,
  a package store) has a size limit; above it, what nothing used for a week goes first, then the
  oldest. A volume not declared as a cache is never cleaned.
- Daily: Docker's old build cache, dangling images, unused old images, unused anonymous volumes.
- Never: sources, dependency directories, version-control data, files mounted from the host,
  named volumes not declared as caches, the images of existing containers.

### Disk space

- **Space per project**: its image, the part of it no other project shares, what the container
  wrote outside its volumes, and each of its volumes. The apps show where the space goes before
  any cleaning is offered.
- **What a container writes outside its volumes** is lost at the next rebuild and is not shared:
  the apps warn when it grows past a threshold, and say which folders hold it.
- **A shared base image.** Projects can build on one common image that holds the tools most of
  them use, so that its layers are stored once.

### Injections

What a container is handed without it being written in `devcontainer.json`, so that the same
devcontainer still works anywhere else. Each injection is declared per host or per project and
says when it acts: before the container is created, before or after its lifecycle commands, on a
timer, before it stops.

| Injection | Content |
| --- | --- |
| Folders | Folders of the host mounted in the container, read-only or read-write |
| Secrets | Short-lived, single-use credentials for a secrets store; the server never reads the secrets they open |
| Git identity | The user's name and e-mail, and commit signing through an agent on the host: the private key never enters the container |
| Agent settings | The coding agent's default model, its hooks towards the server |
| Agent access | A token for the server's MCP endpoint, limited to the container's own project |

A secret value never travels as a command-line argument, and never reaches a log.

#### The secrets store

The store is OpenBao, or HashiCorp Vault, which shares its API. A *scope* is what a container
reads from it: an organization, a project. For each scope, the store holds:

- a secret path with the scope's values;
- a read policy on that path, plus the shared paths the scope also needs;
- an AppRole with that policy, whose tokens are short-lived (an hour, four at most) and whose
  credentials only work from the addresses of the host and its containers.

The container's own list of paths matches that policy. The server has an identity of its own on
the store, allowed to read the role id of these roles and to mint a single-use, response-wrapped
secret id for them, nothing more. It hands both to the container on its standard input, into
memory-only storage; the container unwraps them, signs in and keeps the values in memory.

- **One declaration, one operation.** A scope is declared once — its name, the shared paths it
  needs — and one idempotent operation on the host sets up the secret path, the policy, the role,
  the server's permission on that role and the container's paths. Running it again repairs what
  drifted.
- **No wildcard over roles.** The server's identity never gets a permission over every role of the
  store, since it could then mint credentials for unrelated ones, a backup role for instance. A
  policy limited to a naming prefix, or a templated policy, is to be tried, so that a new scope does
  not mean rewriting a shared policy by hand.
- **Elevation stays with the user.** Setting up a scope needs administrator rights on the store.
  The user grants them on the host, interactively, with their own short-lived sign-in; no
  long-lived administrator token is left in a file or handed to an agent.
- **A check says what is missing.** For a scope: the secret path, the policy, the role, the
  server's permission, the container's paths, and for each one how to fix it. A refusal of the
  store is reported as what it means ("this scope is not set up on the store; run …"), not as a
  bare permission error.
- **No half-success.** Storing a secret and reloading a container are reported apart: "stored; the
  container was not reloaded because …".
- **One place for expiries.** A secret's expiry date is kept with it on the store; the host's
  status and the reminders read it from there.
- **Values are never seen.** The user types a value, and it travels on standard input or in
  memory-only files: never in an argument, a log or an agent's context.

### Agents

The server supervises the coding-agent sessions of a container; it is not a chat client.

- List the sessions, with their title and last activity.
- Tell which ones are waiting for their user, and notify.
- Resume a session after a restart.
- Open a session in the agent's own app.
- Sign the agent in, in a new container.

### Host

- Processor, memory, disks; the space containers, images and volumes take; per container, what
  it uses.
- Whether the services a setup relies on (a secrets store, an identity server, a reverse proxy,
  a mesh VPN) are installed, running and healthy.
- What is about to expire (tokens, certificates).
- A short history, enough for a curve over a few days, and alerts.

### Sources and tasks

- The accounts (GitHub first) are connected once, on the server; every app sees the same list of
  pull requests, issues and roadmap items, by project.
- Tasks to do by hand — written by the user or by an agent, with or without a date, filed by
  project — are kept by the server itself: no outside task service is needed.

### MCP

The server offers its actions to coding agents over MCP. A container's token reaches its own
project only: a session cannot stop another project's container or read its tasks.

## The core and the client

A shared Rust core holds everything that is not drawing: the client of the server, the local
cache, the rules, filters, sorting and view-models. On platforms whose interface is not written
in Rust, it is exposed through generated bindings.

## The apps

| Platform | Interface | Order |
| --- | --- | --- |
| GNOME | GTK 4 and libadwaita | First |
| Android | Jetpack Compose | Second |
| Windows | The system's own toolkit, to be chosen after a trial | Third |
| Sailfish OS | Silica | Later |

A terminal inside the apps (a shell in a container) is a goal with no step yet: it needs a
terminal widget on each platform, and waits until running a command and opening the system's
terminal are no longer enough.

## `pij`

The command-line client: the same client library as the apps, in a terminal. On the host, it is
also how the server and the services around it are set up.

## Repositories

| Repository | Content | From step |
| --- | --- | --- |
| `server` | The server, its executable and its tests | 1 |
| `core` | The core and the client library, and `pij` | 1 |
| `app-gnome` | The GNOME app | 1 |
| `app-android` | The Android app | 4 |
| `app-windows` | The Windows app | 6 |
| `app-sailfish` | The Sailfish OS app | 7 |
| `site` | The project's web site, served by a Cloudflare Worker | 1 |

`spec` holds this plan; `nid` holds the organization's dev container and agent rules.

## Reaching the server

Two ways, chosen when an app first connects to a host:

1. **SSH.** The app reaches the server through the host's own SSH service, with a key the host
   already trusts, by forwarding the server's Unix socket (`direct-streamlocal`). Nothing new
   listens on the network and there is no certificate to manage: a host that accepts SSH is
   enough.
2. **[brig·id](https://brig.id).** The user signs in with a passkey on a brig·id server of their
   choice, picked at first launch. The server then enrolls the device, so that later launches do
   not need the passkey again; dangerous actions ask for it anew.

Whatever the way in:

- the server is meant for a private network; it is not built to face the Internet;
- it runs no arbitrary command on the host: its actions are the ones listed here;
- deleting a project, or granting write access to a secrets store, asks for a confirmation;
- every action is logged with the device it came from.

## Steps

| Step | Content | Gate |
| --- | --- | --- |
| **1 — The server, over SSH** | Projects, their state, start, stop, pause, a build followed live; idle containers and housekeeping; the host's metrics; `pij`; the GNOME app | A week without a terminal to run containers |
| **2 — Injections** | Folders, secrets and the setup of a scope on the secrets store, git identity, agent settings, declared per host and per project | A new container is ready to work with no manual step |
| **3 — Agents** | Sessions listed with their state, resumed after a restart, opened in the agent's app | Resuming a session from the app |
| **4 — Identity and the phone** | Sign-in with brig·id, devices; the Android app with projects, host and alerts | Starting a container from the phone |
| **5 — Sources and tasks** | Accounts held by the server; pull requests and issues by project; tasks; MCP | Agents file their tasks in Pijonier; no other task service |
| **6 — Windows, projects** | The Windows app; adding and removing a project from the apps | Adding a project without a terminal |
| **7 — Sailfish OS** | The Sailfish app | To define |

The order puts first what removes a terminal from daily use. It is a proposal: see
[decisions.md](decisions.md) for what is settled.
