---
status: open
created: 2026-12-09
source: request
---

# 027 — workspace-scaffold and project-kickoff: decide what stays now that the factory is gone

## Job
Logan abandoned factory, factory-v2 and their skills on 2026-12-09. Find everything in both skills that exists for the factory or is justified by it. For each item, decide with Logan whether it's kept on its own merits, reworded, or cut, then make those changes.

## Context
- The factory was an agent pipeline that built tickets from a queue. Several choices in both skills were made for it: tickets 018, 019, 020 and 024, and the 2026-11-26 and 2026-11-30 lines in `DECISIONS.md`. Most were added for the factory as their reader. With it gone, each one is either still worth having for a hands-on session or dead weight that a session reads and follows anyway.
- **It matters before the next kickoff.** ROADMAP.md focus item 0 is the first real kickoff after ticket 023. As written, project-kickoff asks whether "the factory, `factory-v2`" will build tickets here and plans around the answer, which would plan for a tool that no longer exists.
- **The items, found by searching both folders for factory, pipeline, pickup and FOLLOWUPS** (the "bug factory" hits in `project-kickoff/SKILL.md` line 150 and `assets/data-model.md` aren't about it):
  - **workspace-scaffold**
    1. `approved:` in the shape. `SKILL.md` line 31 and `assets/templates/tickets-README.md` line 26 justify it by "an agent pipeline's pickup refuses a ticket without it." It entered the shape on 2026-11-26 because of that. It still records "this plan was approved," and every scaffolded repo's tickets carry it.
    2. The FOLLOWUPS.md rule in `assets/skills/ticket.md` (ticket 020). The file was written only by factory-v2.
    3. The optional spec-reviewer step in `assets/skills/ticket.md`: the reviewer's approve sets `approved:` without Logan reading the ticket. It's tied to item 6.
  - **project-kickoff**
    4. Principle 6 (`SKILL.md` line 19) names the factory refusing an unapproved ticket.
    5. The agent-pipeline question and everything it switches on: `SKILL.md` lines 60, 210 and 238; `assets/brief.md` lines 37 and 91; `assets/lenses/delivery.md` line 13; the `IF_PIPELINE` parts of `assets/trust.md` lines 13 and 35. That includes the pipeline-only acceptance-test freeze from ticket 024.
    6. The spec-reviewer as an approver: `SKILL.md` lines 182, 195 and 251, `assets/trust.md` line 11, and `assets/spec-reviewer.md`. It exists so a ticket can be approved without Logan reading it. Ticket 026 goes the other way: Logan reads every ticket's first half.
    7. Tickets as the default unit of work "to stay aligned with the factory" (`SKILL.md` line 221, and the 2026-11-30 decision line). Tickets may still be the right default; the reason given is gone.
- The search is a starting list. Rules get restated under other headings and in other words (`DECISIONS.md` 2026-10-29), so read the surrounding text, not just the matching lines.
- Fits ROADMAP.md: it clears the way for focus item 0. Removing a dead reader fixes text that no longer matches reality, which counts as a defect fix.

## Scope
- Both skill folders, limited to the items above and anything found next to them that only makes sense with the factory.
- The kickoff → scaffold hand-off: if items 3 and 6 change, the hand-off table row for `.claude/agents/spec-reviewer.md` (`project-kickoff/SKILL.md` line 251) and the scaffold `/ticket` step it points at change together.
- `ROADMAP.md`, where its Current goal names factory-v2 as a reason.
- **Not touched:** `DECISIONS.md` history (old lines stay; new lines supersede them); tickets 018–024 (closed history); scaffolded repos, purser included, even where they carry factory leftovers (FOLLOWUPS.md, `approved:` comments). Editing them is ask-first; the outcome can list them for Logan.
- Coordinate with 026: both edit `workspace-scaffold/assets/skills/ticket.md`. Whichever runs second re-reads it first. 023 is open: this ticket doesn't touch project-kickoff's interview stage unless an item is in it.

## Done looks like
- A search of both skill folders for factory, factory-v2, pipeline and pickup finds only what Logan chose to keep, each with a reason that doesn't depend on the factory.
- Every item has one dated `DECISIONS.md` line (kept, reworded or cut, and why), or one line covering several items decided for the same reason.
- If item 1 changes the shape, Step 3b's note on `approved:` (`workspace-scaffold/SKILL.md` line 96) still describes what re-alignment does with older tickets.
- A dry read of project-kickoff from the interview to the hand-off, on the purser-cut brief ticket 023 used, never asks about or plans for a pipeline, and its hand-off rows still match what the scaffold writes.

## Boundary
- **Shape changes are Logan's call** (CLAUDE.md, human-owned). Item 1 is a shape question. The plan stops for his decisions before any edit.
- **Non-code repo:** whatever stays of `approved:` has to mean the same in a Webflow ops repo as in a code repo.
- **Wrap-residue contract:** untouched; no item is the goal or the decisions tail.
- **Scaffolded repos:** if `approved:` leaves the shape or changes meaning, the outcome lists which repos' `tickets/README.md` say otherwise. Updating them is a separate, ask-first step.

## Plan
(proposed)

1. Read each item in context in both folders, plus the decision lines and tickets that added them, and look for restated copies the search missed.
2. Bring Logan one list: each item, what it does today without the factory, and a recommendation (keep, reword or cut) with the alternative. **Stop here for his calls.** This is the one stop the plan names.
3. Make the changes, one item at a time: scaffold first, then kickoff, then the hand-off row they share.
4. Test: the search from Done looks like, and the dry read of project-kickoff on purser's brief, checking the hand-off rows.
5. `/vet`, `DECISIONS.md` lines, ticket to done, commit, push.
