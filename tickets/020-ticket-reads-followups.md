---
status: done
kind: improvement
created: 2026-11-29
approved: 2026-11-29
---

# 020 — workspace-scaffold: /ticket reads FOLLOWUPS.md when it writes a ticket

## Job
Make the installed `/ticket` skill read a repo's `FOLLOWUPS.md`, when one exists, while writing a ticket: take in the notes the new ticket owes, and delete those from the file.

## Context
- **Where the file comes from.** The factory (`~/repos/factory-v2`, its ticket 019, done 2026-11-29) now files a job's follow-ups there. Its approver sorts reviewers' non-blocking notes into "For you" (check before merging) and "Follow-ups" (work for a later ticket), and `job.py` appends the follow-ups to `FOLLOWUPS.md` at the repo's root in the job's sync commit, one dated block per job:

  ```markdown
  # Follow-ups

  Notes from factory jobs' reviewers about work for a later ticket. Not a queue: a note leaves this file when a ticket takes it in or it is dropped.

  ## 013-transaction-categories-shown (2026-11-26)

  From 013 — Transaction categories shown: https://github.com/…/pull/2

  - The first code that writes an allocation must check the category belongs to the transaction's household.
  ```

- **Why a notes file and not tickets.** Logan's call (2026-11-29). In purser's first factory job, half the follow-ups were requirements on a ticket nobody had written yet ("owed by the Queue's spec"), and purser's session recorded that one as a line in its ROADMAP.md by hand. A stub ticket is the wrong shape for that, and it would read `open` ("not started") to other workspaces when it is really "not triaged". The file is an inbox kept apart from the queue; `approved:` stays the only way into the factory.
- **The gap this ticket closes.** A notes file has no reader. The factory prints a `NOTE:` line at `pickup` and `status` while the base's file holds blocks, but that is a reminder at build time. The notes are needed at spec time, which is `/ticket`. Until this lands, clearing the file depends on the human remembering.
- **Is it shape or behavior?** This is the question for Logan. The file is data another tool writes and `/ticket` would read, which argues shape; but only repos with the factory installed have one, which argues a conditional line in `/ticket` ("if `FOLLOWUPS.md` exists") and nothing in the core. The plan below takes the conditional line.
- **Non-code repos:** the line is inert without the file, so it holds for them.

## Scope
- `workspace-scaffold/assets/skills/ticket.md`: one rule.
- `workspace-scaffold/SKILL.md`: only if Logan decides the file is part of the shape; the plan below doesn't touch it.
- Not `/wrap`, not the templates, not project-kickoff. Not the factory: its side is done.

## Done looks like
- In a repo with a `FOLLOWUPS.md` holding a note that bears on the ticket being written, `/ticket` puts the note's substance in the ticket (Context, Boundary or Done looks like, wherever it belongs), deletes that note from the file, and removes a job's block once its last note is gone.
- A note that doesn't bear on the ticket is left alone. `/ticket` never deletes a note it didn't take in, and never turns the file into tickets on its own.
- In a repo without the file, `/ticket` behaves exactly as now.
- Re-aligning purser picks the rule up; its next spec after a factory job with follow-ups is the real test.

## Boundary
- Human-owned per this repo's CLAUDE.md: what enters the scaffold's shape. This ticket was filed from a factory-v2 session at Logan's yes (2026-11-29); approving it is his.
- workspace-scaffold changes for defects only (ROADMAP.md). This is an improvement asked for directly, the same route ticket 019 took.
- The file's name and format are the factory's (`FOLLOWUPS` in `~/repos/factory-v2/src/bin/job.py`, and its docs/design.md, Delivery, "Follow-ups"). Don't restate the format in the skill beyond what `/ticket` needs to find a note.

## Plan
Add one rule to `workspace-scaffold/assets/skills/ticket.md`'s Rules: "If `FOLLOWUPS.md` exists at the workspace root, read it before writing. Take in any note this ticket should carry, in your own words with its source job, and delete it from the file in the same commit as the ticket; delete a job's heading when its last note goes. Leave the rest. Tell the user which notes remain." Verify on a scratch repo with a two-block file: one note taken, one left; then by cold read. Purser's first real use is the test that counts.

**What these checks won't catch:** whether `/ticket` judges "bears on this ticket" well. A note taken into the wrong ticket is gone from the file; the source PR and the factory's `decision.md` still hold it.

## Outcome
- **Closed 2026-11-29.** Approved by Logan the same day. One rule added to `workspace-scaffold/assets/skills/ticket.md`; nothing else changed, and `workspace-scaffold/SKILL.md` is untouched (the conditional line, not shape).
- **Verified on a scratch repo**, with the asset installed as `/ticket` and run headless on Sonnet against a `FOLLOWUPS.md` holding two jobs and three notes. Run 1 (an allocations ticket): took the household-check note into the ticket's Context with its job and PR, deleted that one line in the ticket's commit, left the other two, and told the user which remain. Run 2 (a sessions ticket): took the login job's only note and removed its heading and source line with it. `/vet` by judgment: clear.
- **Correction to "Done looks like": re-aligning purser does not pick the rule up.** Existing-workspace mode adds a missing skill and never rewrites one that exists (`workspace-scaffold/SKILL.md`, Step 4), and purser's `/ticket` is already adapted. Purser gets the rule only if it is added to `~/repos/purser/.claude/skills/ticket/SKILL.md` on purpose, from a purser session. Until then the factory's `NOTE:` line is purser's only reminder.
- **Not verified:** a repo without the file (the rule says skip; not run), and whether `/ticket` judges "this ticket should carry it" well on real notes. Seen in the scratch runs: a session that writes each ticket on its own branch leaves a taken note visible on every other branch until that branch merges. That is the same-commit rule working, and the session said so.
