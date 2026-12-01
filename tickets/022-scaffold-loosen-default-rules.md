---
status: in-progress
created: 2026-11-30
source: request
---

# 022 — workspace-scaffold: loosen the default rules, then ticket each scaffolded repo to adopt them

Numbered 022 because `021:` already names two reverted commits in this repo's git log (the retirement of the scaffold). Nothing here continues that work.

## Job
Rewrite the stop-and-ask rules that workspace-scaffold's templates install by default, so a session stops only for what can't be undone or what leaves the machine. Then write one update ticket into each scaffolded repo that applies the same rewrites there and has that repo report where they don't fit.

## Context
- Logan, 2026-11-30: the scaffolded repos feel rigid, "everything is ask-first or set up in a way that isn't allowed to change." He retired the scaffold that morning (commits e42f9dc, 11d2688) and reverted it, here and in all fourteen workspaces. The retirement's own write-up showed the files were doing useful work: three repos lost their work queue and hand-built work lost its review step. The same session then read the skill and the fourteen workspaces to find where the rigidity lives.
- It lives in template wording, not in the shape (the four files, the line grammar, the residue). Counted across the fourteen CLAUDE.md files on 2026-11-30:
  - "Wait for approval on the plan before editing", or a rewording: 11 of 14.
  - An `Ask first` list of 2 to 8 items: 14 of 14. The template seeds it with new dependencies, schema changes and deleting files, all of which git undoes.
  - "Surprising changes outside the stated scope are a defect, not initiative": 5 of 14.
  - REVIEW.md or `/vet` sorting any out-of-scope change into must-fix: 13 of 14.
- One improvement nobody ticketed trips four rules: CLAUDE.md Working style, `/ticket` ("matches nothing in ROADMAP.md's current focus, say so before proceeding"), `/vet` ("must-fix regardless of how well built"), and `/wrap` ("a process miss"). That contradicts Logan's global `~/.claude/CLAUDE.md`: "If you touch something broken, fix it or note it."
- Nothing loosens a rule once installed. Step 3b never rewrites CLAUDE.md prose, REVIEW.md or an installed skill (DECISIONS.md 2026-09-03), so a greenfield default is permanent unless someone makes a content pass. The per-project decisions are "logged so it isn't re-litigated", in a log whose entries are never rewritten.
- Ticket 015 (2026-10-29) removed one such rule (`## Passes`) and said the run-through rule went into the global `~/.claude/CLAUDE.md`. It is not in that file on 2026-11-30. A few repos carry a local copy (purser, knock); the rest have "wait for approval" with nothing saying "then carry it through."
- factory-v2's code lens (`~/repos/factory-v2/src/lenses/code.md`) has its own rule that an unexplained change outside Scope is must-fix. That is right for an unattended builder and is not changed here. It also treats a repo's REVIEW.md must-fix items as must-fix.
- A second source of rigidity is project-kickoff (the escalation list, the milestone walk-through, what maps into "Rules that must not bend"). That is ticket 023.

## Scope
- `workspace-scaffold/assets/templates/CLAUDE.md`: Working style and Permissions.
- `workspace-scaffold/assets/templates/REVIEW.md`: `## Scope and intent`.
- `workspace-scaffold/assets/templates/ROADMAP.md`: the out-of-scope placeholder's wording.
- `workspace-scaffold/assets/templates/DECISIONS.md`: the header paragraph.
- `workspace-scaffold/assets/skills/vet.md`, `ticket.md`, `wrap.md`: the rules named in the plan.
- `workspace-scaffold/SKILL.md`: "Decided per project" opening sentence, and the core's CLAUDE.md bullet if the Permissions section changes form.
- This repo's own `CLAUDE.md`, `REVIEW.md`, `.claude/skills/*`, as the first repo to take the update.
- `project-kickoff/SKILL.md` Phase 7 table: checked, and edited only where a row names a section this ticket changed.
- One new ticket file in each scaffolded repo (list in the plan). Nothing else in those repos is edited from here.

Does NOT touch: the four core files' names or sections other than Permissions' contents, the DECISIONS.md line grammar, the ticket frontmatter and its six statuses, `approved:`, the wrap-residue contract, Step 3b's never-rewrite rules, hooks, `stop-check.sh`, project-kickoff beyond the Phase 7 check, factory-v2.

## Done looks like
- A greenfield scaffold run on a scratch repo produces a CLAUDE.md whose `Ask first` list holds only items that are irreversible or outward-facing for that project, each one specific, and whose Working style states approval and run-through in one rule.
- In that repo, a session that fixes a small adjacent problem while doing a ticket is not told to stop by CLAUDE.md, and `/vet` names the change without sorting it into must-fix by rule.
- A search of `workspace-scaffold/` for "defect, not initiative", "regardless of how well built", "process miss" and "re-litigated" returns nothing.
- Each scaffolded repo has an update ticket, `approved:` empty where the repo's tickets carry that field, readable cold: it holds the replacement wording in full and doesn't require opening this repo.
- This repo's own files carry the new wording, and `/vet` here passes on this ticket.

## Boundary
- **Holds for a non-code repo?** Yes, and that is where it must be checked hardest. In the Webflow ops repos editing is publishing, so "any publish to production" is correctly ask-first. The rule is "irreversible or outward-facing", not "fewer items."
- **Shape or behavior?** Behavior, all of it. These are greenfield defaults; the text says so. No audit operation is added to Step 3b, which still never rewrites prose.
- **Wrap-residue contract:** unchanged. `## Current goal` and the DECISIONS.md tail are untouched; `/wrap` loses one sentence.
- **Section names:** `## Permissions` stays, so 3b's audit and the fourteen repos' headings are unaffected.
- **Editing scaffolded repos from here** is ask-first in this repo's CLAUDE.md. Logan asked for the per-repo tickets on 2026-11-30; that covers writing one ticket file per repo and nothing more. The TrinityGroup workspaces are work repos.
- **ROADMAP.md** says workspace-scaffold changes for defects only and lists improvements as out of scope. Logan's call on 2026-11-30 that this goes ahead; `/wrap` updates the roadmap line.
- Hooks and permission denies are mechanisms, not prose, and stay. If the friction in a repo is Claude Code's own permission prompts (`.claude/settings.json` `permissions.ask`; Websites has six), the per-repo ticket is where that surfaces.

## Plan

**Step 1: the templates.** One principle decides every edit: a session stops for what can't be undone with git or what reaches outside the machine, and for nothing else.

1. `templates/CLAUDE.md` Working style:
   - Unit-of-work rule becomes one sentence holding both halves: nontrivial work starts as a ticket with a plan; once the plan is approved, carry it to done without stopping between steps; stop only for an ask-first item, a plan that turns out wrong, or a check that won't go green. Small work (a fix, a wording change, tidying next to the work) needs no ticket.
   - "Surprising changes outside the stated scope are a defect, not initiative" becomes: fix a small problem next to the work in its own commit and say so in the summary; park anything larger as a ticket.
   - "One piece of work at a time" stays.
2. `templates/CLAUDE.md` Permissions:
   - `Ask first` placeholder is rewritten to ask for this project's irreversible or outward-facing actions by name (a production publish, a remote migration, a message to a person), with no seeded defaults. New dependencies, deleting files and local schema changes come out of the default.
   - `Human-owned` gains one clause: where a mechanism can hold the rule (branch rules, a deny rule), name the mechanism instead of relying on the line.
   - `Free` says plainly that everything not listed below is free.
3. `templates/REVIEW.md` and `assets/skills/vet.md`: an out-of-scope change is named and judged on what it does. It is must-fix when it breaks something, crosses an ask-first line, or builds something the roadmap lists as out of scope and nobody asked for. "Regardless of how well built" is deleted.
4. `templates/ROADMAP.md`: the out-of-scope placeholder says these are not for this cycle, and that Logan moving one in is a normal edit to this file.
5. `assets/skills/ticket.md`: a job that matches nothing in the roadmap's focus is noted in the ticket's Context, not raised as a stop.
6. `assets/skills/wrap.md`: delete the "process miss" sentence.
7. `templates/DECISIONS.md` header and `SKILL.md` "Decided per project": the log records why a choice was made so a later session can reopen it knowing the reason; a later line may reverse an earlier one and says which. Entries are still never rewritten.
8. Read `project-kickoff/SKILL.md` Phase 7's table against the changed templates; fix any row that names changed wording.

**Step 2: this repo.** Apply the same wording to `CLAUDE.md`, `REVIEW.md` and `.claude/skills/`. Run `/vet`. Append the decision to `DECISIONS.md`.

**Step 3: scratch test.** Greenfield run on a scratch repo; check the first three Done points.

**Step 4: the per-repo tickets.** After Logan has read Step 1's diff, write one ticket into each of: `~/repos/factory-v2`, `purser`, `knock`, `rcrm-api-database`, `rm-weekly`, `ff-weekly`; `~/Documents/TrinityGroup/Webflow` (parent) and its `RCRM`, `Trinity`, `DJCon`, `OuachitaTerminals`; `Websites`; `repos/ats-sync`. `Social` no longer exists (Logan, 2026-11-30), so thirteen workspaces. Where a repo has no `tickets/` (rm-weekly and ff-weekly use slice specs; the Webflow parent's tickets live in its children), write it as that repo's own unit of work. Each ticket has the same three parts:
   - **Universal updates.** The replacement wording from Step 1, in full, with the old wording it replaces. The executing session finds each rule by its wording, not its heading, since repos reworded and moved them (DECISIONS.md 2026-10-29), and leaves a rule alone when the repo's version is deliberately different and logged.
   - **This repo's own rules.** Sort every remaining `Ask first`, `Human-owned` and "Never" line in the repo's CLAUDE.md into: keep (irreversible or outward-facing here), hold by a mechanism instead, or drop. Apply the keeps and the obvious drops; list the rest for Logan in the ticket's outcome. One stop, at the end.
   - **What didn't fit.** Anything the universal update handles badly in this repo goes in the ticket's outcome and as a `[learning]` line in that repo's DECISIONS.md. Nothing is sent back to this repo; Logan reads the outcomes.

**Verification:** the scratch run; the wording search; a cold read of one per-repo ticket by a fresh session, asked to say what it would change in that repo without opening `skills`.

**What this won't catch:** whether sessions actually stop less. That shows in the first week of work in two or three repos after their tickets run.

## Outcome (2026-11-30)
Steps 1 to 4 are done. Status stays `in-progress` until the per-repo tickets have run and a week of work shows whether sessions stop less.

- **Templates and this repo:** changed as planned. The wording search returns nothing in `workspace-scaffold/`. `project-kickoff/SKILL.md` Phase 7 maps to sections, not wording, and needed no edit.
- **Scratch test:** a fresh agent ran greenfield mode on a no-code ops repo (editing is publishing) and a small local CLI. No placeholder left in either. The ops repo's `Ask first` held three live-site actions; the CLI's Permissions came out as one line, "Free: everything." Both `/vet` copies judge an out-of-scope change on what it does.
- **Fixed from the test:** `Human-owned` had no "delete if none"; deleting `Ask first` stranded three sentences that point at it (SKILL.md now says to delete them too); "Git undoes it" on the Free line was false where the work is a live site (removed); "in its own commit" assumed the work is commits (now "as its own change").
- **Decided from the test, Logan to confirm:** in a repo where editing is publishing, "carry it to done" and "ask first for any live write" contradicted each other at every step. The template now says an approved plan that names an ask-first action covers it. The per-repo tickets carry the same rule and tell each repo to list any step where it wants a fresh yes anyway.
- **Small fix next to the work:** Step 4 never said to install `tickets/README.md`; it does now.
- **Found, not fixed (older gaps, each needs its own decision):** a greenfield folder is never git-tracked, so Step 4 read literally drops `/wrap`'s Commit every time; Step 2's product probe has no fallback when the session can't reach the product; Step 5's "scaffold the folder" has no referent when no inputs exist; the template doesn't mark which un-bracketed lines are meant to be adapted; `Human-owned` and `## Stakeholders` overlap when the approver isn't the user.
- **Per-repo tickets:** thirteen written, uncommitted, one per workspace (slices in rm-weekly and ff-weekly; the Webflow program folder got `Webflow/tickets/001`, its first own ticket). Generated by a script so the wording is identical; each has that repo's findings by file and line.
- **At the 2026-11-30 wrap:** rm-weekly's has run and is committed there (its slice 10). The other twelve are open and uncommitted.
