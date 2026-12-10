---
status: done
created: 2026-12-09
source: request
approved: 2026-12-09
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
- **Shape changes are Logan's call** (CLAUDE.md, human-owned). Item 1 is a shape question. The plan stops for Logan's decisions before any edit.
- **Non-code repo:** whatever stays of `approved:` has to mean the same in a Webflow ops repo as in a code repo.
- **Wrap-residue contract:** untouched; no item is the goal or the decisions tail.
- **Scaffolded repos:** if `approved:` leaves the shape or changes meaning, the outcome lists which repos' `tickets/README.md` say otherwise. Updating them is a separate, ask-first step.

## Plan
1. Read each item in context in both folders, plus the decision lines and tickets that added them, and look for restated copies the search missed.
2. Bring Logan one list: each item, what it does today without the factory, and a recommendation (keep, reword or cut) with the alternative. **Stop here for Logan's calls.** This is the one stop the plan names.
3. Make the changes, one item at a time: scaffold first, then kickoff, then the hand-off row they share.
4. Test: the search from Done looks like, and the dry read of project-kickoff on purser's brief, checking the hand-off rows.
5. `/vet`, `DECISIONS.md` lines, ticket to done, commit, push.

## Outcome (2026-12-09)

Logan took all seven recommendations.

1. `approved:` stays in the shape. Its reason is now "the plan was approved, so a session may carry the ticket to done" (`workspace-scaffold/SKILL.md`, `assets/templates/tickets-README.md`).
2. `/ticket`'s FOLLOWUPS.md rule is cut.
3. The spec-reviewer is an advisor. It returns ready or changes, never approves, and has no escalation list or round numbers. The scaffold's `/ticket` sends it the draft, applies its changes (two rounds at most), then shows the user. Only the user's approval sets `approved:`. Changed: `project-kickoff/assets/spec-reviewer.md`, `assets/trust.md`, `assets/lenses/trust.md`, `SKILL.md` (Trust layer and hand-off row), `workspace-scaffold/assets/skills/ticket.md`.
4. Principle 6 drops the factory.
5. The agent-pipeline question and everything it switched on are gone: the interview coverage item, the brief's row and Delivery bullet, the Delivery facet bullet with the test freeze, the CI-minutes note, the delivery lens line, the Commands hand-off row, and the `IF_PIPELINE` parts of `assets/trust.md`. The regression rule for finished tests stays. "hands-on session", which only meant something next to a pipeline, is gone too.
6. Tickets stay the kickoff's default, for the scaffold's reason: discrete deliverables with a finish line.
7. `ROADMAP.md`'s Current goal notes that factory-v2 is gone and why `approved:` stays.

**Tested.** A search of both folders finds nothing left but two "bug factory" idioms. A fresh agent read project-kickoff cold against purser's brief: nothing asks about or plans for a pipeline, and every hand-off row still matches the scaffold. It raised four wording points. One was fixed: `assets/trust.md`'s approval gate now says "only the user's approval sets it, and nothing stops a session writing it". Three were left as they are, since each is still true without the factory: principle 6 calling approval a convention, "pushes that are red on purpose", and the spec-reviewer getting a ticket "with no tests". /vet: clear.

**Leftovers in scaffolded repos, not touched (ask-first):** only purser has any: `FOLLOWUPS.md`, `.claude/agents/spec-reviewer.md` (old approve/escalate version) and `.claude/skills/ticket/SKILL.md` (FOLLOWUPS and escalate rules). No other repo's `tickets/README.md` mentions the pipeline.

