# skills

Source repo for Logan's Claude Code skills. One folder per skill, each symlinked into `~/.claude/skills/`, so edits here are live in every session immediately.
For: Logan alone.

**Goal.** One repo holds all of Logan's skills, and adding a skill is a new folder plus a symlink, nothing more. The skills plan and set up repos that agents then build in, so they stay small and they agree with factory-v2 (`~/repos/factory-v2`), which builds from the tickets those repos hold.

**Out of scope.** A plugin marketplace or any packaging layer, until someone other than Logan installs these. Shared code or files between skill folders. Multi-user or team features.

## Commands
No build, test, or lint — this repo is markdown and JSON.
- `/ticket` — write a ticket before changing a skill

## Where things live
- `<skill-name>/` — one skill, exactly what gets installed: `SKILL.md` plus whatever it loads (`assets/`, `references/`). Nothing else goes in a skill folder.
- `project-kickoff/` — plans a new project and leaves it ready to build in.
- `workspace-scaffold/` — retired (see the decisions below). Don't extend it, and don't run it on a repo; ticket 022 deletes it.
- `tickets/` — this repo's unit of work, one numbered sequence for all skills. `tickets/README.md` has the statuses.
- `docs/` — research behind a decision. Read `docs/research-agent-context-docs.md` before adding a doc or a rule to what a skill generates.
- README.md — the symlink setup and how to add a skill.

## Architecture decisions
What holds now, one line each with its reason. When a choice changes, replace its line in the same commit; git keeps the history. A line belongs here only if a later session would plausibly reopen the question.

- **One repo for all skills, a folder each, symlinked.** project-kickoff's hand-off crossed two repos when each skill had its own. Rejected: a repo per skill, a plugin marketplace, monorepo tooling (there is nothing to build).
- **A skill never loads a file from another skill's folder.** It may name another skill and hand off to it. That keeps each folder movable on its own.
- **A skill never edits its own templates, references or assets, and collects nothing from the repos it runs in.** What a skill generates changes when Logan decides, by looking at real repos.
- **A repo's standing context is CLAUDE.md and its tickets, nothing else (2026-11-30).** ROADMAP.md, DECISIONS.md, REVIEW.md, `/vet` and `/wrap` are gone, and workspace-scaffold with them. CLAUDE.md is the only file every session is given; a doc a session must choose to open often isn't opened, and a stale line gets followed over the code. A session ends with a commit whose message says what changed, why, and what is left.
- **Checks sit at the gates, and a check blocks only someone who can fix it.** The gates are an approved ticket (what goes in), CI running the repo's one check command on the pull request (what merges), and branch rules (what ships). Hooks are optional feedback. Working code is the bar; the exceptions worth a reviewer are security, data loss, weakened tests, and building the wrong thing.
- **factory-v2 owns the ticket contract.** `tickets/NNN-*.md`, the six statuses, `approved:`, a "Done looks like" a test can pin, and `FOLLOWUPS.md` are read by its scripts (`~/repos/factory-v2/docs/design.md`, "What a target repo provides"). A change to any of them starts there, and what project-kickoff installs follows.
- **project-kickoff picks a stack by fit, not by Logan's familiarity.** Familiarity sets how much is explained, and it has one home, `project-kickoff/references/stack-familiarity.md`.

## Working style
- A change to a skill starts as a ticket (/ticket) with its plan written in; wait for approval before editing. Typos and wording fixes don't need one.
- A change to what project-kickoff installs for tickets, the check command or CI is checked against factory-v2's contract in the same ticket.
- Test on a real repo or a real conversation, not in the abstract. A real kickoff is project-kickoff's test.
- The commit that finishes a ticket sets its `status`.

## Permissions
- Free: read anything, edit files here, propose plans.
- Ask first: renaming a skill (it cascades to its symlink and to anything that names it), deleting a skill or a template, editing any other repo from here.
- Human-owned: deciding what a skill generates into a repo.
