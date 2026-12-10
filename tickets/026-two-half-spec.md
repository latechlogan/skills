---
status: done
created: 2026-12-09
source: request
approved: 2026-12-10
---

# 026 — workspace-scaffold: /ticket writes two-half tickets and interviews briefly when a ticket is big

## Job
Change the `/ticket` that workspace-scaffold installs so a ticket has two halves: a first half Logan reads and approves, and a second half for whoever builds it. For big or unclear requests, it asks a few questions in short rounds before drafting.

## Context
- **Why.** Tickets written for the builder had stopped getting read: Logan approved them without reading. In the v3 pilot (purser, early December 2026) each ticket had a first half written for him, and he read every one in 5–15 minutes. The worked examples are purser `tickets/022-queue.md` and `tickets/023-queue-card-stack.md`. The pilot's log and proposal lived in factory-v2, which is gone (see below), so this ticket carries everything they said that matters here.
- **Rewritten 2026-12-09, after Logan abandoned factory, factory-v2 and their skills.** The first draft was built around the factory. It added a `door: one-way | two-way` field the factory read to hold a PR in draft, and checks in project-kickoff's spec-reviewer. Both are gone from this ticket: nothing reads `door:` now, and the spec-reviewer's purpose (approving a ticket without Logan reading it) is in question, which ticket 027 audits. What survives is about Logan as a reader, and it holds with or without a pipeline.
- **The two halves, as the pilot used them** (purser 023 is the model):
  - **First half, for Logan:** Job, Done looks like (numbered results with real examples), Not included, Decisions, How you'll try it.
  - **Second half, for the builder:** Context, Scope, Boundary, Plan.
  - A comment between them says the second half can't add or change a result or decision.
- **What a first half has to do** (lessons from the pilot):
  - Explain project names, not just technical terms. Logan didn't know "Queue", "pilot" or "proposal" when they appeared.
  - If a name is close to something else Logan has discussed, say how the two differ.
  - A ticket that changes a screen links a wireframe. A text sketch doesn't show a screen.
  - When a minor choice affects what Logan sees, say what it adds to the build.
  - Say how the change is undone if it goes wrong. Purser 023's Decisions ends with this, and it replaces the `door:` field.
  - Length alone isn't the test: 1,045 words read fine.
- **Interview:** only for big or unclear requests. Rounds of 3–4 questions; after each round, say what's left and allow a pause. The pilot's long interview was "a terrible experience" because of the time it took. It also compared two independent planners; that step is dropped and must not appear.
- **What the template keeps.** The frontmatter keeps `status`, `kind`, `created`, `approved` (the shape's required fields). The `approved:` rule, the optional spec-reviewer step and the FOLLOWUPS.md rule stay as they are. Ticket 027 decides each of them, and this ticket shouldn't move them before it does.
- Fits ROADMAP.md only loosely: it's a wording change to a template, the same route as tickets 022 and 025, not a shape change.

## Scope
- `workspace-scaffold/assets/skills/ticket.md` only: the ticket structure, the first-half rules, and the interview rule.
- **Not touched:** workspace-scaffold's `SKILL.md` and the core templates (`tickets-README.md` included). The section names other files read (`## Job`, `## Scope`, `## Done looks like`, `## Plan`) keep their names. Also not touched: `/vet`, `/wrap`, project-kickoff (its `assets/spec-reviewer.md` included), this repo's own `.claude/skills/ticket/`, and repos already scaffolded (purser has its own two-half `/ticket` already).

## Done looks like
- The template's structure has the two halves in the order above, with the comment between them.
- Its rules cover each lesson in Context and the interview rule, and never mention a second planner.
- A fresh agent that has never seen this conversation, given only the installed `/ticket` and a made-up request, writes a ticket with both halves and an undo line in Decisions. Given a big, vague request, it asks a round of 3–4 questions before drafting.
- The template's diff touches nothing listed under "What the template keeps."

## Boundary
- **Non-code repo:** every first-half section works for a Webflow page change or a research task. "How you'll try it" means how Logan checks the result, which a non-code repo has too. The wireframe rule only applies to tickets that change a screen.
- **Shape or behavior:** behavior. The required frontmatter fields, the H1 grammar and the sections other files read are unchanged, so Step 3b has nothing new to check and the wrap-residue contract isn't involved.
- **Scaffolded repos:** none are migrated. A repo picks this up with its own ticket if Logan wants it there.
- If 027 runs first and changes `approved:`, the spec-reviewer step or FOLLOWUPS.md in the same file, re-read the file before editing.

## Plan
1. Re-read purser `tickets/023-queue-card-stack.md` as the model.
2. Rewrite the structure block in `workspace-scaffold/assets/skills/ticket.md`: the frontmatter as today; the first half (Job; Done looks like as a numbered list with real examples; Not included; Decisions, ending with how it's undone; How you'll try it); the divider comment; then `# For the builder` with Context, Scope, Boundary and Plan.
3. Add the rules: who each half is for and the lessons as one short list; the interview rule (big or unclear only, rounds of 3–4, say what's left, allow a pause). Edit existing rules only where they name a section that moved.
4. Test: copy the template into a throwaway folder in the session scratchpad, as Step 4 installs it. Run two fresh agents on it, one with a small clear request and one with a big vague one, and check the Done looks like items. Delete the folder.
5. `/vet`, a dated line in `DECISIONS.md`, ticket to done, commit, push.

## Outcome (2026-12-10)

`workspace-scaffold/assets/skills/ticket.md` now writes two-half tickets:
- First half: Job, Done looks like (numbered, with real examples), Not included, Decisions (ending with how it's undone), How you'll try it.
- The divider comment, then `# For the builder`: Context, Scope, Boundary, Plan.

Two new rules carry the pilot's lessons, and the opening adds the interview rule: big or unclear requests only, rounds of 3–4 questions, say what's open, allow a pause. Unchanged: the frontmatter fields, `approved:`, the review step (as 027 left it), and the GitHub Issues note.

**Tested** by installing the template into a throwaway static-site repo, then running two fresh agents on it:
- **Small request** ("bold the meeting time"): it went straight to a draft with both halves in order, the divider, a before and after example, an undo line ending Decisions, and project names explained.
- **Big request** (RSVPs, book suggestions, "updates itself"): it wrote no ticket and asked one round of four numbered questions, each with its expected answer. It offered a pause and proposed splitting the request into three tickets.

Neither agent mentioned a second planner. /vet: clear.

**Kept:** `# For the builder` is a second H1, matching purser. The shape's "H1 of `# NNN — title`" still holds as the first H1, and nothing on this machine parses ticket headings.

