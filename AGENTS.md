# AGENTS.md — Pijonier `spec`

The specification of Pijonier: what it is, how it is built, in what order, and what was found out
along the way. The org-wide rules (language, public and generic, commits, git workflow) are in
[`pijonier/.dev`](https://github.com/pijonier/.dev/blob/main/AGENTS.md) and apply here.

## Scope

- `README.md` — what Pijonier is and its principles
- `plan.md` — the parts, how a device reaches a host, the steps and their gates
- `findings.md` — what was checked, with sources, and what is still to be tried
- `decisions.md` — the decisions taken, dated, with their reason

No code. A document says what is true today: when something changes, rewrite the passage rather
than add a note about the change; the reason goes in `decisions.md`.

## Rules

- Write what was checked as checked, and what was only read as read. "Not verified" is a valid
  state and must be written.
- A finding has a source: a link, or the command or trial that showed it.
- Nothing confidential and nothing specific to one person's machines, as everywhere in the org.

## Commit scopes

`scopes.json`: `spec` (README, plan, decisions), `docs` (findings), `ai`, `ci`, `deps`.
