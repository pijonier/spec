# Findings

What was looked up or checked on November 27, 2026, before any code. Nothing here was compiled
or prototyped: "read" means documentation, a package page or source code; "run" means a command
was executed. Many web sources are blog posts or vendor pages. What is marked **to try** needs a
short trial before the plan relies on it.

## Trials to run first

| # | Trial | What it settles |
| --- | --- | --- |
| 1 | An HTTP hook of the coding agent, in a session started through remote control inside a container | All of live session state |
| 2 | A brig·id sign-in from a desktop app, as a native client | The second way to reach a server |
| 3 | A Rust core behind a minimal Compose screen, on a phone | The Android build chain |
| 4 | A native Windows interface over the Rust core, on ARM64 | The Windows toolkit |
| 5 | A day with TaskChampion | Whether the server keeps its own task store |
| 6 | A real dev container (features, a mounted folder, Docker in Docker) on rootless Podman, and the server's Docker client on its API socket | Podman or Docker rootless as the engine |

## The server

- **Docker.** The Engine API covers state, start, stop, pause, statistics, events and `exec` with
  a terminal; the `bollard` crate is the Rust client. (read)
- **devcontainers.** The reference CLI (`@devcontainers/cli`, Node) is what features are tested
  against. Reimplementations exist — [devcontainer-rs](https://pypi.org/project/devcontainer-rs/)
  in Rust, [crunchloop/devcontainer](https://pkg.go.dev/github.com/crunchloop/devcontainer@v0.4.0)
  in Go — but they are young, and their support of features was not checked. The
  [reference CLI](https://github.com/devcontainers/cli) also documents a standalone install that
  bundles its own Node. Keep the reference CLI as a subprocess to start with. (read)
- **Embedding a mesh VPN.** Tailscale's Rust library
  ([announced 2026-04-15](https://tailscale.com/blog/tailscale-rs-rust-tsnet-library-preview))
  describes itself as [unstable and insecure](https://docs.rs/crate/tailscale/0.3.3). Rely on the
  host's own daemon and its local API for status; do not embed. (read)

## Dev containers and their alternatives

Looked up on November 28, 2026; none of these tools was installed or tried. A dev container gives
three things at once, which the alternatives split apart: the list of tools a project needs, a
boundary around what runs in it, and a unit that the server can start, stop and measure.

| Tool | Tools declared in | Boundary around what runs | A unit with a lifecycle |
| --- | --- | --- | --- |
| Dev container | `devcontainer.json`, features, an image | A container | Yes |
| Devbox | `devbox.json` and its lock file (Nix) | None: runs on the host | No |
| Flox | `manifest.toml` (Nix) | None | Its services only |
| mise, with or without direnv | `mise.toml` and its lock file | None | No |
| Distrobox | An image | Not a goal: the user's home is shared | A container |
| Docker Sandboxes | An image | A microVM with its own kernel and Docker daemon | Yes |
| Claude Code's sandbox, `srt` | — | One process: filesystem and network | No |

- **Devbox** installs Nix packages that run on the host, with no container
  ([review, 2026](https://www.devtoolreviews.com/reviews/devbox-vs-dev-containers-vs-nix-2026)).
  [`devbox generate devcontainer`](https://www.jetify.com/docs/devbox/cli-reference/devbox-generate-devcontainer)
  writes a `Dockerfile` and a `devcontainer.json` from it, and
  [containers.dev](https://containers.dev/supporting) lists it as a supporting tool. (read)
- **Flox** declares packages and [services](https://flox.dev/docs/concepts/services) in its
  [manifest](https://flox.dev/docs/man/manifest.toml);
  [`flox containerize`](https://flox.dev/docs/man/flox-containerize) builds an image from an
  environment, and its `[containerize.config]` table is marked experimental. (read)
- **mise** installs tools per directory, sets environment variables like direnv, and runs tasks
  ([site](https://mise.jdx.dev/)). Its lock file records checksums;
  [v2026.10.19](https://newreleases.io/project/github/jdx/mise/release/v2026.10.19) generates it
  by default and [v2026.11.10](https://newreleases.io/project/github/jdx/mise/release/v2026.11.10)
  adds `mise lock --check`. (read)
- **Distrobox** lists isolation and sandboxing among its non-goals
  ([Wikipedia](https://en.wikipedia.org/wiki/Distrobox)); its unshare options give "some isolation
  … not a full security sandbox" ([Arch Wiki](https://wiki.archlinux.org/title/Distrobox)), and a
  custom home does not hide the user's own
  ([Fedora forum](https://discussion.fedoraproject.org/t/howto-prevent-breakage-by-isolating-your-dotfiles-of-distrobox-toolbox-containers/125736)).
  (read)
- **Docker Sandboxes** run each agent in a microVM, with a private Docker daemon and credentials
  kept outside the VM behind a proxy
  ([Docker](https://www.docker.com/blog/why-microvms-the-architecture-behind-docker-sandboxes/)).
  Docker's [one-pager](https://www.docker.com/guide/Docker-Sandboxes-OnePager/) tags them
  experimental, and Linux support was not confirmed. (read, vendor sources)
- **Claude Code's sandbox** confines its shell commands with bubblewrap and a network proxy on
  Linux, Seatbelt on macOS; `srt` (`@anthropic-ai/sandbox-runtime`) wraps any process the same
  way, and a weaker mode exists for running inside Docker
  ([docs](https://code.claude.com/docs/en/sandboxing)). (read)
- **DevPod** runs a `devcontainer.json` on Docker, over SSH, on Kubernetes or a cloud
  ([repository](https://github.com/loft-sh/devpod)); posts and a forum thread report that its
  development stopped ([ITNEXT](https://itnext.io/where-to-put-my-devcontainers-now-that-devpod-has-been-abandoned-838805578097)).
  Not confirmed. (read)
- **What follows, as read.** The toolchain managers answer the first need only. Since agents run
  unattended, the boundary matters, and the server's projects part needs a unit to start, stop
  and measure. A toolchain manager can live inside a dev container: the same tool list then works
  on the host, in the container and in CI, and a tool can change without rebuilding an image.
  **To try.**

## The apps

- **Shared core.** [UniFFI](https://docs.rs/crate/uniffi/latest) generates bindings from Rust and
  is used in Firefox on mobile and desktop. [Crux](https://github.com/redbadger/crux/) formalizes
  the pattern "a headless Rust core, a native shell per platform"; its maintainers
  [name Proton and Photoroom](https://content.red-badger.com/resources/rust-and-crux-in-the-enterprise-cross-platform-correct-by-design)
  as users in 2026. (read)
- **GNOME.** GTK 4 and libadwaita from Rust (gtk4-rs, Relm4): established. (read)
- **Android.** Kotlin and Jetpack Compose over the core through UniFFI: an established path
  ([write-up, 2026-04](https://ac-opensource.github.io/blog/2026-04-07-one-rust-core-across-android-and-ios.html)).
  The NDK build chain inside a dev container is **to try**.
- **Windows on ARM64.** No proven path was found.
  - Rust bindings for WinUI 3 are community projects only
    ([winio-winui3](https://docs.rs/crate/winio-winui3/0.4.0/source/src/Microsoft/mod.rs)); an
    [older discussion](https://www.github.com/microsoft/microsoft-ui-xaml/issues/2488) reports
    that the official Rust projection dropped WinUI 3.
  - A C# WinUI 3 shell over the core is the likely route; the C# bindings generator was not
    checked. **To try.**
  - GTK 4 is packaged for ARM64 by [MSYS2](https://packages.msys2.org/base/mingw-w64-gtk4), but
    that would not be the system's look.
- **Sailfish OS.**
  - Native apps are Qt 5 with Silica; the store's
    [allowed APIs](https://docs.sailfishos.org/Develop/Apps/Harbour/Allowed_APIs/) list Qt 5 only.
    A [community guide](https://github.com/lillelilje/sailfishos-playbook) describes a Qt 6
    reimplementation of Silica as beta.
  - Rust runs there: [Whisperfish](https://github.com/whisperfish) is a Rust app with a QML
    interface, and the SDK ships a Rust compiler;
    [reports](https://forum.sailfishos.org/t/using-rust-library-in-sailfish-application/24657)
    mention build workarounds. (read)
  - A suspended native app receives no notification (community guide). (read)
  - The Android compatibility layer runs Android 13
    ([community news, 2026-02](https://forum.sailfishos.org/t/sailfish-community-news-february-19th-2026-hackday/27823)):
    the Android app could run there before a native one exists.
  - Not verified: passkeys in the system browser; a mesh VPN client that does not run as root.
- **Toolkits set aside**, since the goal is the look of each system:
  [Slint](https://slint.dev/blog/slint-1.17-released) (Linux, Windows, Android; no Sailfish),
  Flutter (a port exists for Aurora OS only), [Tauri](https://v2.tauri.app/blog/tauri-20/) (a web
  view), Qt everywhere (two QML code bases, 5 and 6).
- **A terminal in the apps.** VTE on GNOME; Termux's libraries on Android; nothing ready on
  Windows or Sailfish. [libghostty-vt](https://docs.rs/libghostty-vt) parses terminal sequences
  and has Rust bindings (0.2.0), with breaking changes announced. (read)
- **Notifications.** On Android without Google services,
  [UnifiedPush](https://f-droid.org/fr/2026/01/08/unifiedpush-5-years.html), with ntfy as a
  distributor. (read)

## Reaching the server

- **SSH.** OpenSSH can forward a connection to a Unix socket on the host (`direct-streamlocal`),
  which lets an app reach a server that listens on no network port. `russh` is an SSH client in
  pure Rust; whether it supports that forwarding was not checked. **To try**, on Android too.
- **brig·id** (read in the source of `brig-id/core`):
  - Authorization Code with PKCE (S256), EdDSA ID tokens, `sub` specific to the identity and the
    client.
  - Native public clients are accepted (`application_type: native`, no secret), with a redirect
    to the loopback address on any port, or to a private-use scheme derived from the `client_id`.
  - The `client_id` is the HTTPS URL of a client metadata document: no registration, but
    Pijonier must publish that document.
  - No refresh token and no device flow: the Pijonier server has to enroll the device itself.

## Coding agents (Claude Code)

- **Sessions on disk.** A session's transcript is a `.jsonl` file under the agent's
  configuration directory, one folder per working directory. The format is not a documented
  contract. (run)
- **Remote control.** `claude remote-control` takes `--name`, `--spawn`, `--capacity`,
  `--permission-mode`, `--[no-]create-session-in-dir`, `--session-id <id>` (reattach to a
  session) and `--continue` (reattach to the last one, within about four hours). (run, CLI
  2.1.319)
- **Resuming.** `claude --resume <id> --remote-control` brings a conversation back with remote
  control. A session resumed this way registers an environment of its own, which stays listed
  after the session ends. (run)
- **Background sessions.** The CLI has `--bg`, `claude agents`, `attach`, `logs`, `respawn`,
  `stop`. Their relation to remote control was not checked. **To try.**
- **No outside API.** No documented API lists or creates remote-control sessions from another
  program, or removes a stale environment. (read)
- **[Hooks](https://code.claude.com/docs/en/hooks).** An `http` hook posts an event's JSON to a
  URL; events include `SessionStart`, `Stop`, `Notification`, `PermissionRequest`, `SessionEnd`;
  the payload carries the session id and the transcript path; hooks can be set in the user's
  settings. Whether they fire in sessions started through remote control is not documented.
  **To try** (trial 1).
- **[Sandbox](https://code.claude.com/docs/en/sandboxing)**, tried on November 28, 2026 in a dev
  container of the default Docker profile, with Claude Code 2.1.332, `srt` 0.0.83 and
  bubblewrap 0.12.0 (run):
  - Inside such a container, the sandbox cannot start: a user namespace and a network namespace
    can be created, but the `docker-default` AppArmor profile refuses the mount operations
    bubblewrap needs ("Failed to make / slave: Permission denied"). `srt`'s
    `enableWeakerNestedSandbox` fails the same way. A sandbox inside a container therefore needs
    a less confined container; not tried.
  - When the sandbox is enabled but cannot start, a shell command fails instead of running
    unsandboxed; the agent then asks to run it outside the sandbox, which goes through the
    permission rules.
  - `sandbox.filesystem.denyRead` applies to shell commands only: the agent's own Read tool still
    read a file it listed. A `Read(...)` deny rule in `permissions.deny` blocked that file, in
    `bypassPermissions` mode too. Confining an agent on a host takes both.
  - Not tried: the sandbox directly on a host, where it would replace a container.
- **[Channels](https://code.claude.com/docs/en/channels)** push messages into a running session,
  but are a research preview limited to an allowlist of plugins.
- **[Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview).** Unless approved by
  Anthropic, third-party developers may not offer claude.ai sign-in in their products. Pijonier
  drives the user's own CLI and opens the agent's own apps; it does not embed a chat client.
- **[Telemetry](https://code.claude.com/docs/en/monitoring-usage).** The CLI exports
  OpenTelemetry metrics (sessions, tokens, cost, active time). A receiver is more work; later.

## Engines and confinement

Looked up and tried on November 28, 2026.

### Landlock (run)

[Landlock](https://docs.kernel.org/userspace-api/landlock.html) lets an unprivileged process
restrict itself and its children: files by allow-list of paths, TCP `bind` and `connect` by port,
signals and abstract Unix sockets by scope. It needs no namespace and no mount. Tried in a dev
container of the default Docker profile (kernel ABI 8), with a launcher of about 60 lines of
Python that applies a ruleset and then runs a command:

- It works where bubblewrap does not (see the sandbox under Coding agents).
- Under it, reading the home directory, another checkout, `~/.ssh` and `/dev/shm` was refused;
  writing outside the project was refused; TCP to a port not listed was refused; signalling a
  process outside was refused.
- Claude Code 2.1.332 ran under it in `bypassPermissions` mode, and **both its Read tool and its
  shell got `EACCES`** on a file outside the allowed paths: the kernel refuses, whatever tool asks.
- Limits seen: a Unix socket reached by its path (here an SSH agent) still answered, and a UDP
  packet was still sent. Granting a directory grants everything beneath it: granting `/dev`
  opened `/dev/shm`. The environment is inherited, so the launcher has to drop the variables the
  command must not see.
- Not tried: a seccomp filter alongside it for Unix sockets and UDP; sending all TCP through a
  local proxy port that filters by domain, the only port left open.

### Checkpoint to disk

[CRIU](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/building_running_and_managing_containers/assembly_creating-and-restoring-container-checkpoints)
writes a running container's state to disk and restores it later, even after a reboot; Podman
exposes it as `podman container checkpoint` and `restore`. Established TCP connections need
`--tcp-established`, volumes are not part of the checkpoint, and rootless Podman is reported not
to support it in most setups. It would free the memory a paused container keeps. Whether an
agent's remote-control session reconnects after a restore is not known. (read)

### Sharing storage between images

Podman's [`zstd:chunked`](https://www.redhat.com/en/blog/faster-container-image-pulls) layers
let a pull skip files already present in other layers, and reflink them where the file system
can (XFS, Btrfs); on other file systems the files are copied and nothing is deduplicated.
[composefs](https://man.archlinux.org/man/containers-storage-composefs.1.en) builds on it.
(read)

### Engines

- **Podman** speaks a Docker-compatible API, runs without a daemon, and can run rootless. (read)
  Its API socket (`podman.socket`) is started by systemd on demand, so nothing stays running
  between requests, where Docker rootless keeps `dockerd`, `containerd` and `rootlesskit` up for
  the user. The devcontainer CLI takes `--docker-path podman`; the ownership of mounted folders
  (`--userns=keep-id`) and the Docker-in-Docker feature are the known weak points. (read)
- **Rootless Podman inside an unprivileged dev container** does not start: `newuidmap` cannot
  write the user namespace's map (`Operation not permitted`), although the user has a range in
  `/etc/subuid`. A privileged container is needed to try it there. (run, Podman 5.4.2, November
  28, 2026)
- **MicroVMs with a container's interface.** [libkrun](https://github.com/containers/libkrun) is
  a Rust library that runs a process in a KVM microVM; crun's `krun` runtime lets Podman run an
  ordinary image that way (`podman run --runtime=krun`). (read)
- **macOS.** Apple's [container](https://github.com/apple/containerization) runs each Linux
  container in a lightweight VM of its own. (read)
- **Windows.** [WSL containers](https://blogs.windows.com/windowsdeveloper/2026/09/29/wsl-containers-now-generally-available/)
  are generally available since September 29, 2026: a `wslc` command, an API for Windows
  programs, and a driver for VS Code Dev Containers; Compose support is not there yet. (read)

## Tasks

| Option | For | Against |
| --- | --- | --- |
| A task store in the server | Nothing to install; a task's project is the Pijonier project; same sign-in; MCP | Offline use in the apps is to be written |
| [TaskChampion](https://github.com/GothenburgBitFactory/taskchampion-sync-server) (the Rust engine of Taskwarrior 3) | Offline replicas and merging already solved; [an MCP server exists](https://pypi.org/project/taskchampion-mcp/) | The sync server calls itself a reference implementation still in development; its data model is imposed |
| An existing service (Vikunja, a CalDAV server) as an optional source | Least code | One more service to run; CalDAV clients are uneven |

Proposed: a store in the server with a small model (project, title, Markdown description,
optional due date, priority, labels, author, links, comments), after trial 5.
