---
status: in-progress
created: 2026-11-30
source: request
---

# 021 — workspace-scaffold: migrate existing workspaces to CLAUDE.md plus tickets

## Job
In every workspace the scaffold shaped, move the project overview and the architectural decisions still in force into CLAUDE.md, then remove ROADMAP.md, DECISIONS.md, and the per-repo `/wrap` and `/vet` skills, so each workspace is CLAUDE.md plus the ticket setup it already has.

## Context
- Logan's decision, 2026-11-30: abandon the scaffold's shape. CLAUDE.md is the one file every session is given; it carries the 30,000-foot overview and the architectural decisions, so they are not argued again. Sessions commit at the end without `/wrap`. Tickets stay as each repo already has them (`.claude/skills/ticket`, `tickets/README.md`), which is what keeps them aligned with factory-v2; a new repo gets its ticket setup from project-kickoff (ticket 022, not yet written, which also deletes `workspace-scaffold/`). Cost accepted: the per-repo copies of `/ticket` stay hand-adapted, so a later change to the ticket rules is still made repo by repo.
- `/wrap` is what set a ticket's status, and each `tickets/README.md` says so. With `/wrap` gone, the commit that finishes a ticket's work sets its `status`. The factory already does this for its own jobs.
- Research (`docs/research-agent-context-docs.md`) is why the decisions section is a record of what holds now, not a log: agents follow a stale line over the code, and files that only grow get worse. An entry is one line, the choice and its reason, and is replaced when the choice changes. Git keeps the history.
- Workspaces found on 2026-11-30 (a ROADMAP.md with the shape):
  - `~/repos`: `skills`, `factory-v2`, `purser` (has the factory installed), `knock`, `rcrm-api-database`, `rm-weekly`, `ff-weekly`, `factory` (retired).
  - `~/Documents/TrinityGroup`: `Webflow` (a parent, one git repo) with children `RCRM`, `Trinity`, `DJCon`, `OuachitaTerminals`; `Websites`; `Social`; `repos/ats-sync`.
  - Named in this repo's DECISIONS.md but not found by the search: `career-trajectory`, `ff-waiver-tool`. Locate them first.
- DECISIONS.md runs from 24 to 216 lines per workspace. Most lines are learnings and ticket history, not architecture. Choosing which lines are decisions in force is the judgment in this ticket, and the part that can lose something.
- What reads the old files: each CLAUDE.md's opening "read ROADMAP.md / DECISIONS.md" lines and its `## Learnings` section; a SessionStart hook in some repos that prints `## Current goal` and the DECISIONS.md tail; a script in `~/notes` (this repo's DECISIONS.md, 2026-09-11) that reads `## Current goal` across repos, not found on 2026-11-30. The factory reads only tickets, and `REVIEW.md` "if it exists".

## Scope
Per workspace: CLAUDE.md; delete ROADMAP.md, DECISIONS.md, `.claude/skills/wrap`, `.claude/skills/vet`; the SessionStart hook entry and any hook script that reads the deleted files. REVIEW.md is deleted unless the workspace has `.factory/`, where the code reviewer reads it. `.claude/skills/ticket` and `tickets/README.md` stay; only their lines that name ROADMAP.md, `/wrap` or `/vet` are reworded, and `tickets/README.md` gains the status-on-finish rule. Logan's global `~/.claude/CLAUDE.md` gets one line, by him or with his say: end a session by committing, with a message that says what changed, why any choice that closes off alternatives was made, and what is left. Does NOT touch tickets themselves, ticket fields or status words, product code, `docs/`, the check command, CI, other hooks, or `.factory/`. Does not touch `workspace-scaffold/` or `project-kickoff/` here (ticket 022).

## Done looks like
- In each migrated workspace: CLAUDE.md opens with what the project is, who it is for, the goal, and what is out of scope; it has an `## Architecture decisions` section; a search for `ROADMAP`, `DECISIONS`, `/wrap`, `/vet` in the workspace's CLAUDE.md, skills, hooks and settings returns nothing, apart from old tickets.
- Where the workspace has tickets: `/ticket` still writes a ticket with the same fields as before, and `tickets/README.md` says the commit that finishes a ticket sets its status.
- Work that existed only as a ROADMAP.md focus item is now a ticket (`approved:` empty) or was named to Logan as dropped.
- A fresh session in the workspace, asked "what is this, what has been decided, what is open," answers from CLAUDE.md and `tickets/` alone and matches what the old files said.
- purser: `/factory status` runs, and an upgrade from factory-v2 prints the same contract warnings as before the migration.
- One commit per workspace, its message naming the last commit that held the deleted files.

## Boundary
- Editing scaffolded repos from here is ask-first in this repo's CLAUDE.md; approving this ticket is that approval, for the listed workspaces only.
- The TrinityGroup workspaces are work repos. Confirm with Logan that nobody else reads their ROADMAP.md or REVIEW.md before those are deleted.
- `~/repos/factory` is retired: skip it.
- The Webflow parent's CLAUDE.md loads into every child session; an overview written there must not be repeated in the children.
- CLAUDE.md grows in every workspace. Keep the decisions section to choices a later session would plausibly reopen; a learning about a tool, or the history of a ticket, is not one.
- Non-code workspaces lose their only review step (`/vet` against REVIEW.md) and get nothing in its place. Logan accepted hands-off review; say so in each such commit.
- No push from here.

## Plan
1. **Pilot on this repo (`skills`).** Draft the overview and the decisions section from ROADMAP.md and DECISIONS.md, and show Logan the list of decisions kept and the count dropped. This is the one diff he reads, to set the bar for the rest. Then delete the files and the two skills, fix the references in CLAUDE.md, `/ticket` and `tickets/README.md`, commit. Propose the global CLAUDE.md line to Logan at this step.
2. **factory-v2, then purser.** Same steps; purser adds the factory checks in Done.
3. **The rest**, one workspace at a time, without stopping between them: `knock`, `rcrm-api-database`, `rm-weekly`, `ff-weekly`, then the TrinityGroup set once the Boundary question is answered, parent before children.
4. After each: the reference search, then the fresh-session question.
5. Find the `~/notes` script; if it exists, file a ticket there to read tickets and `git log` instead.

**Verification:** per workspace, the reference search and the fresh-session answer; for purser, `/factory status` and the upgrade warnings.

**What these checks won't catch:**
- A DECISIONS.md line that was dropped and mattered. The fresh-session check compares overview-level answers, not all 216 lines. The file stays in git history, and the commit message says where.
- A hook or script outside the workspace that read the old files and fails quietly.
- Whether sessions really commit with a useful message once `/wrap` is gone; that only shows over the following weeks.
