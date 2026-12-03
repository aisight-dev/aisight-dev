# How I lead AI agents on a production codebase

> From Vectora, a private CRM I lead. File paths refer to its repository. [← Back to profile](../README.md)

**Context.** Vectora went from fork to production pilot in about 16 weeks: ~2,300 commits,
70 releases, Python and Vue, an ERP integration, offline mode and a security boundary that has
to hold. Claude agents wrote most of the code. My job was to make that output trustworthy.

These are the practices, all versioned in the repo so anyone can inspect them.

## 1. The repo explains itself to an agent

- **`AGENTS.md`** is a routing table: for each kind of task, the document to read first. It
  also keeps the gotchas no code index will tell you (for example, which colour token steps pass
  contrast in both themes).
- **`.pi/` holds the project's memory**: `PLAN.md` (what's next), `SPEC.md` (stable API
  contracts), `ARCHIVE.md` (why the code is the way it is), and a reference per feature. When a
  phase completes, its spec moves from plan to archive. Agents start from the current truth, not
  from the git log.
- **Machine facts and repo rules are separate.** Ports and local paths live in an untracked
  local file; the rules every contributor needs are tracked.

## 2. Guardrails are enforced, not requested

Instructions in a prompt are advice. Hooks are guarantees.

- **`guard-paths`** refuses writes to generated files, build output, `.env` and lockfiles.
- **`guard-compose`** resolves what `docker compose up` will actually run and reports a *change*,
  not every difference. A guard that fires on the normal case is one you learn to click through.
- **`format-file`** pins prettier and ruff to CI's exact versions, so an agent's formatting never
  bounces off pre-commit.
- **`verify-tests`** runs the unit suite before a turn ends if the turn touched the frontend,
  and stands down after three red runs so a pre-existing failure cannot wedge a session.
- **A deny list** for destructive commands: force-push, `reset --hard`, volume deletion, dropping
  sites, `sudo`. Commands with side effects (`/deploy`, `/release`) can only be started by me.

## 3. Specialist reviewers where bugs are silent

Generic code review misses the bugs that do not crash. I wrote review agents with the
invariants spelled out:

- **permissions-reviewer**: both boundary layers, both Frappe code paths, the manager-with-no-team
  edge case, every new endpoint.
- **clock-and-timezone-reviewer**, **doctype-migration-reviewer**, **theme-contrast-reviewer**,
  **upstream-port-reviewer**.

Each one is told to report the concrete path to a wrong result (*role X, endpoint Y, row Z*), or to
say plainly that the change is sound and which invariants it checked.

## 4. Spec, plan, then build

Big features start as a written design spec and an implementation plan that I review and
approve: 26 of them in `docs/superpowers/`. The standing rule for agents: where more than one
valid approach exists, present the options with trade-offs and wait for a decision.

The decisions themselves are recorded in the feature docs with dates ("the user's call,
2026-11-16; it was 14 days"), so the reasoning survives the session that made it.

## 5. Audit like an outsider would

Every few weeks, a full-app audit: eight read-only passes, one per area, each finding verified
against the code and the pinned framework source, anything unconfirmed dropped, the rest ranked.
The September audit produced 74 findings (1 critical, 15 high), fixed in severity order. A
weekly full-tree Semgrep scan catches what diff-only PR scans miss.

## 6. What I'd change

- **History.** Over 1,000 of the commits are `fix:`. Agents commit at every green step, which is
  great for bisecting and noisy to read. Squash-merging feature branches would keep the
  fine-grained history on the branch and a readable one on `develop`.
- **File size.** Agents extend whatever file is open. A few files (the planner page,
  the ERP push module) passed 1,500 lines; a size budget enforced by a hook would catch that early.

## The point

AI didn't remove the engineering work. It moved it: from typing code to deciding what is
correct, writing down what must never break, and building the checks that hold agents to it.
That is the work I do.
