---
name: ticket
description: Park work for later with its context intact — a future session, or another workspace, picks it up cold. Use when the user describes nontrivial work, asks to "make a ticket," or when something surfaces mid-session that shouldn't be tackled now but shouldn't be lost.
---

# /ticket

Write the ticket to `tickets/NNN-short-slug.md` (next number in sequence). A ticket has two readers, so it has two halves. The first half is for the user, who reads it to approve the change: what it does, what they will see, what was decided. The second half is for the session that builds it, which wasn't here: write everything it will need now, while the context is deep.

**Interview first only when the request is big or unclear:** several parts, a choice the user hasn't made, or a finish line you can't write yet. Ask in rounds of 3–4 numbered questions, each with the answer you'd expect. After each round, say what's still open and that it's fine to pause there. Stop as soon as the first half can be written honestly. A small, clear request goes straight to the draft; don't guess to avoid asking.

Use this exact structure:

```markdown
---
status: open
kind: defect | improvement
created: YYYY-MM-DD
approved:
---

# NNN — [short title]

<!-- The first half is for the user to read and approve. The second half is for the builder, and can't add or change a result or decision. -->

## Job
[What changes and why, in a few sentences, in plain words. Explain each project name the first time it appears, not just technical terms.]

## Done looks like
1. [Numbered results the user can see or check, each with a real example: the actual text shown, the actual numbers, the actual page.]

## Not included
[What a reader might expect here that this ticket leaves out, and where it goes instead.]

## Decisions
[Choices already made, by whom and when, then the new ones this ticket makes: each with why, and whether it's easy to change later. End with how this is undone if it goes wrong once it's done.]

## How you'll try it
[How the user checks the result themselves: what to open, what to do, roughly how long. Then what that check could miss.]

---

# For the builder

## Context
[What the writer knows that the builder won't: what was observed, where, why it matters now, and what was already tried or ruled out. Name files in full.]

## Scope
[Which parts of the product/files this touches. What it deliberately does NOT touch.]

## Boundary
[Constraints: consistency requirements, things that need ask-first approval per CLAUDE.md's permissions, anything intentionally deferred.]

## Plan
[Written now, by the writer, who has the context: the files that change, the order of the work, and how it will be verified. Mark it `(proposed)` if it hasn't been approved; the executor confirms before editing.]
```

Rules:

- **Write the first half for someone who wasn't in the conversation.** Explain each project name, and when one is close to something the user has discussed elsewhere, say how the two differ. A ticket that changes a screen links a wireframe or mockup: a text description doesn't show a screen. When a minor choice changes what the user sees, put it in Decisions and say what it adds to the build. Length isn't the test; a long first half that reads easily is fine.
- **The second half can't add or change a result or decision.** If the plan needs one, put it in the first half, where the user will see it.
- Set `kind` deliberately. `defect` = something a user hits today that fails, misleads, or embarrasses; it jumps the queue per ROADMAP.md's triage rule. `improvement` = real work with no active harm behind it. Ticket number is creation order, not priority. If the project only ever has one kind, delete the field and the triage rule together.
- One ticket = one task, one finish line, one reviewable change. If the request contains two jobs, write two tickets and ask which comes first.
- If "done looks like" can't be written as something observable, the ticket isn't ready — keep narrowing.
- If the job matches nothing in ROADMAP.md's current focus, say so in the ticket's `## Context` and carry on. The user asked for it; the note is for the reader.
- **Name files so a path can't resolve twice.** Two different readers resolve a ticket's paths: the session executing it, from the workspace root, and whoever opens the file, from `tickets/`. Those differ by one level, so a bare `../DECISIONS.md` is wrong for one of them — and where workspaces nest, both levels hold a real file, so the wrong one loads with no error. Write paths from the workspace root, and when a parent and child share a filename, name both in full (`parent-dir/DECISIONS.md`, `child-dir/DECISIONS.md`).
- Write `## Plan` at creation, not later — the writer has the context and the executor won't. Whether work may start before the plan is approved is CLAUDE.md's Working style rule, not this skill's; the ticket just makes sure the plan exists to approve.
- **`approved:` stays empty until the plan is approved.** When the user approves it, set `approved:` to that date (`YYYY-MM-DD`), drop `(proposed)` from `## Plan`, and commit if the repo is git-tracked. Status doesn't change. A ticket parked for later keeps `approved:` empty.

**Optional review step.** If `.claude/agents/spec-reviewer.md` exists, dispatch it with the ticket path before showing the ticket to the user. On **changes**, apply them and dispatch it once more; after the second round, go on either way. Then show the user the ticket, and name any change the reviewer asked for that you didn't make, and why. The reviewer never approves: only the user's approval sets `approved:`.

<!-- ADAPT WHEN INSTALLING: if this project uses GitHub Issues instead of tickets/, change the destination to opening an issue with the same fields. -->
