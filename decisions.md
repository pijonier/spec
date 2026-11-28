# Decisions

Dated, with the reason. A decision is changed by adding a new one that says which it replaces.

## 2026-11-27

1. **Pijonier is a new tool with its own code base.** Its organization is `pijonier`, its
   command-line client is `pij`.
2. **Everything is public, under AGPL-3.0-or-later, and generic.** Nothing confidential and
   nothing specific to one person's machines: the tool serves a setup through configuration.
3. **A server on the host and one native app per platform**, each with the look and the design
   system of its system: GNOME, Windows, Android, Sailfish OS.
4. **The server and the GNOME app come first.**
5. **Two ways to reach a server**: the host's existing SSH mechanism, for a host with nothing
   else installed; a brig·id sign-in, on a server chosen at first launch.
6. **The host is not installed from the apps.** That is done on the host with the command line;
   the apps show what is installed and its state.
7. **Tasks are kept by Pijonier itself**, so that no outside task service is needed.
8. **Folders of the host can be mounted into the containers, read-only or read-write.** This is
   the generic form of "give every container a shared knowledge base".
9. **Sailfish OS is native, and later.**
10. **A terminal inside the apps is a goal that can wait**, depending on the effort it takes.

## 2026-11-28

11. **A project is a dev container, for now.** The alternatives compared in
    [findings.md](findings.md#dev-containers-and-their-alternatives) and the confinement tried in
    [findings.md](findings.md#engines-and-confinement) (Landlock per session, microVM engines)
    may be looked at again later; nothing in the first steps depends on them.
12. **One repository per part, with plain names**: `server`, `core` (which also holds `pij`, since
    it is built on the same client library), one `app-<platform>` per platform, and `site` for
    the project's web site. See [plan.md](plan.md#repositories).
13. **The server's executable is `pijonier`**, and the client's is `pij`: the product name for
    what runs on the host (`systemctl --user status pijonier`), the short one for what is typed.
14. **The organization's dev container has a Docker daemon of its own** (Docker in Docker), so
    that the server's tests start and stop real containers without touching the ones of the
    machine they run on.
15. **The server listens on a Unix socket only, and speaks HTTP with JSON on it.** A device
    reaches it over SSH by forwarding that socket; nothing listens on a network port. See
    [plan.md](plan.md#reaching-the-server).
16. **Pijonier drives a rootless container engine of its own, never the host's root Docker.** The
    engine holds the projects' containers and nothing else, so the server cannot touch the other
    containers of the host, and reaching the engine does not mean being root. It speaks the Docker
    Engine API: Docker rootless or Podman, to be chosen after a trial (see
    [findings.md](findings.md#trials-to-run-first)). Replaces the part of 14 that said the tests
    would run against a Docker daemon: they run against the same kind of engine.
17. **Projects are declared, not discovered.** The server keeps the list in its database and
    reaches a project's container by a label of its own, `pijonier.project`; a container it did
    not declare is ignored.

## Open

- The engine: Docker rootless or Podman (after a trial).
- The Windows toolkit (after a trial).
- The task store: the server's own, or an existing engine (after a trial).
- The order of the steps after the first one ([plan.md](plan.md) proposes one).
- How the server's identity on a secrets store is allowed to mint credentials for a new scope
  without a permission over every role (see [plan.md](plan.md#the-secrets-store)).
