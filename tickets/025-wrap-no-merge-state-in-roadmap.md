---
status: done
created: 2026-12-08
source: request
approved: 2026-12-09
---

# 025 — workspace-scaffold: /wrap names a PR by number, never as merged or waiting

## Job

Add one sentence to step 1 of the /wrap that workspace-scaffold installs. A PR goes into ROADMAP.md by its number only, never as "merged" or "waiting on merge", because GitHub holds that state.

## Context

rm-weekly showed the problem on 2026-12-08. Its roadmap recorded merge state ("PR 29, waiting on Logan's merge", and "merged" on every slice). In that repo only Logan merges, and the agent never pushes to `main`. So each merge left the roadmap stale, and fixing it took a PR of its own. Recording that PR's merge would take another, with no end. The fix was to keep the fact in one place, GitHub (CLAUDE.md's "every fact gets one home"). rm-weekly PR 30 removed the merge wording from `ROADMAP.md` and added this sentence to its `.claude/skills/wrap/SKILL.md` step 1:

> Name a PR by its number only, never whether it's merged or waiting: GitHub holds that, and writing it here makes every merge need a PR of its own.

The scaffold's template `workspace-scaffold/assets/skills/wrap.md` doesn't have the sentence, so every new repo can fall into the same loop. Neither the template nor `workspace-scaffold/assets/templates/ROADMAP.md` asks for merge state; sessions add it by habit.

This doesn't match the current focus in ROADMAP.md ("the shape changes for defects only"). It is a wording change, not a shape change: the precedent is ticket 022.

## Scope

- `workspace-scaffold/assets/skills/wrap.md`: one sentence added to step 1 (Roadmap freshness).
- Not touched: `workspace-scaffold/SKILL.md`, the core templates, the wrap-residue contract, project-kickoff, and this repo's own `.claude/skills/wrap/`. This repo commits to `main` with no PRs, so the loop can't happen here.
- Not touched: repos already scaffolded. Their /wrap is a copy and keeps the old wording until each repo is updated. rm-weekly already has the change (PR 30).

## Done looks like

- Step 1 of `workspace-scaffold/assets/skills/wrap.md` carries the sentence, worded so it reads correctly in a repo with no PRs.
- Scaffolding a throwaway folder installs a /wrap with the sentence in it.
- Nothing else in the template's diff.

## Boundary

- **Non-code repo:** the Webflow ops repos may never open a PR. The sentence is conditional ("When the work went through a PR, …"), so it doesn't apply there.
- **Shape or behavior:** behavior (wording). `## Current goal`, the DECISIONS.md tail and the step labels are unchanged, so the wrap-residue contract holds.
- **Scaffolded repos:** no migration in this ticket. Writing update tickets into other repos is ask-first in `CLAUDE.md`. Logan decides whether any repo besides rm-weekly needs it. Those that merge their own PRs on `main` hit the loop less, but still write stale state.

## Plan

1. Edit `workspace-scaffold/assets/skills/wrap.md` step 1. After "never silently rewrite direction.", add: "When the work went through a PR, name it by its number only, never whether it's merged or waiting: GitHub holds that, and writing it here makes every merge need a PR of its own."
2. Test: run workspace-scaffold into a throwaway folder in the session scratchpad. Confirm the installed /wrap carries the sentence and nothing else changed against the template. Remove the folder.
3. /vet against `REVIEW.md`, then log a dated line in `DECISIONS.md` and set this ticket to done.

## Outcome

Done 2026-12-09. Step 1 of `workspace-scaffold/assets/skills/wrap.md` carries the sentence, after "never silently rewrite direction." Tested by copying the template into a throwaway folder the way Step 4 installs it: the installed /wrap has the sentence, and it is the template's only change. /vet: clear. Step 3b doesn't audit skill bodies, so existing repos see no operation; only rm-weekly has the rule, from its PR 30. Whether any other repo gets it is still Logan's call.
