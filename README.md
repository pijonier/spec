# Pijonier — spec

**Pijonier** runs your dev containers and coding agents from any of your devices, without a
terminal. It is two things:

- **a server** on the machine that hosts your dev containers;
- **a native app** on each device you work from, plus **`pij`**, a command-line client.

It answers two questions: *what is running, and where?* and *what is waiting for me, project by
project?*

Nothing is built yet. This repository is where the project is thought out before it is written.

| Document | Content |
| --- | --- |
| [plan.md](plan.md) | The parts, how a device reaches a host, the steps and their gates |
| [findings.md](findings.md) | What was checked, with sources, and what is still to be tried |
| [decisions.md](decisions.md) | The decisions taken, dated, with their reason |

## Principles

- **Generic.** The tool serves anyone's machines. Nothing in the code, the defaults or the docs
  names a particular host, account or organization.
- **Public.** Every repository is free software under AGPL-3.0-or-later, and holds nothing
  confidential.
- **Optional integrations stay optional.** A secrets store, an identity server, a task source or
  a folder mounted into the containers is something a user turns on. A host with Docker and
  nothing else is enough to start.
- **One native app per platform.** Each app follows the look and the design system of its
  system. What the apps share is the core, not the interface.
- **The core does everything but draw.** Fetching, rules, filters, sorting and view-models live
  in a shared core; an app renders what the core gives it and sends actions back.
- **The host is set up on the host.** Installing and configuring its services is done with the
  command line. The apps show what is installed and in what state.
- **Each step ends at a gate** the maintainer checks on their own devices. The next step starts
  once the gate is passed.

## License

[AGPL-3.0-or-later](LICENSE).
