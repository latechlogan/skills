---
status: open
created: 2026-12-09
source: request
---

# 026 — workspace-scaffold and project-kickoff: two-half tickets, a door, and a short interview

## Job
Make the `/ticket` that workspace-scaffold installs write tickets in two halves: a first half Logan reads and approves, and a second half for the builder. The first half says whether the change is a one-way or two-way door. Teach it to interview briefly first for big or unclear tickets. Make project-kickoff's spec-reviewer template check the two halves.

## Context
- **Why: v3, approved 2026-12-09.** The source is `factory-v2/tickets/024-queue-pilot.md`, its Outcome section, and `factory-v2/docs/v3-proposal.md`, "A spec you can read". Today's tickets are written for the builder, so Logan had stopped reading them. With two halves he read every pilot spec in 5–15 minutes without an ELI5 (`factory-v2/docs/v3-pilot/log.md`).
- **The two halves, as the pilot used them** (purser `tickets/022-queue.md` and `023-queue-card-stack.md` are the examples):
  - **First half, for Logan:** Job, Done looks like (numbered results with real examples), Not included, Decisions, How you'll try it.
  - **Second half, for the builder:** Context, Scope, Boundary, Plan.
  - A comment between them says the second half can't add or change a result or decision.
- **Lessons the template must carry** (`factory-v2/docs/v3-pilot/log.md`):
  - Explain project names, not just technical terms. Logan didn't know "Queue", "pilot" or "proposal".
  - If a name is close to something else Logan has discussed, say how the two differ.
  - A UI ticket links a wireframe; a text sketch doesn't show a screen.
  - When a minor choice affects what Logan sees, say what it adds to the build.
  - Length alone isn't the test: 1,045 words read fine.
- **The door** (`factory-v2/tickets/027-one-way-doors-wait-for-acceptance.md`): frontmatter `door: one-way | two-way`, explained in the first half. One-way means hard to undo, like sending an email or dropping data. The factory will hold a one-way PR in draft until Logan accepts it. Whether a missing `door:` is refused is 027's open question; match whatever 027 decides.
- **Interview:** only for big or unclear tickets. Rounds of 3–4 questions; say what's left and allow a pause. The pilot's long interview, plus its planner comparison, was "a terrible experience" because of the time. Two independent planners are dropped and must not appear.
- **Inbox:** GitHub Issues as the inbox suits actively maintained codebases, not side projects. `FOLLOWUPS.md` stays the default. project-kickoff may offer Issues for a long-lived project; nothing else changes here.
- Ticket 023 here (project-kickoff, grill first) is in progress and touches the same skill. Coordinate: don't edit `project-kickoff/SKILL.md`'s interview section while 023 is open; this ticket changes only `assets/spec-reviewer.md` in project-kickoff.

## Scope
- `workspace-scaffold/assets/skills/ticket.md`: the two-half structure, `door:`, the lessons, and the interview rule.
- `project-kickoff/assets/spec-reviewer.md`: check that the halves agree, that no decision hides in the second half, that the first half is clear to Logan and explains project names, and that `door:` is set and fits.
- **Not touched:** `/vet`, `/wrap`, the factory, purser's own `/ticket` (purser adopts this with its own ticket).

## Done looks like
- A fresh scaffold's `/ticket` writes a ticket with both halves, `door:` in frontmatter, and the comment between the halves.
- For a ticket it judges big or unclear, it asks 3–4 questions per round before drafting.
- The spec-reviewer template has a check for each item in Scope.
- A test scaffold into a throwaway folder shows both.

## Boundary
- Wait for factory-v2 027's decision on a missing `door:` before writing that rule.
- Ask first before changing purser.

## Plan (proposed)
1. Read purser's `tickets/023-queue-card-stack.md` as the model.
2. Rewrite the ticket template and rules in `workspace-scaffold/assets/skills/ticket.md`.
3. Add the checks to `project-kickoff/assets/spec-reviewer.md`.
4. Scaffold a throwaway folder and write one ticket to check it.
5. `/vet`, commit, push.
