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

## Tasks

| Option | For | Against |
| --- | --- | --- |
| A task store in the server | Nothing to install; a task's project is the Pijonier project; same sign-in; MCP | Offline use in the apps is to be written |
| [TaskChampion](https://github.com/GothenburgBitFactory/taskchampion-sync-server) (the Rust engine of Taskwarrior 3) | Offline replicas and merging already solved; [an MCP server exists](https://pypi.org/project/taskchampion-mcp/) | The sync server calls itself a reference implementation still in development; its data model is imposed |
| An existing service (Vikunja, a CalDAV server) as an optional source | Least code | One more service to run; CalDAV clients are uneven |

Proposed: a store in the server with a small model (project, title, Markdown description,
optional due date, priority, labels, author, links, comments), after trial 5.
