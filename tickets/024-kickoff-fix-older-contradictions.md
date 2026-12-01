---
status: done
created: 2026-11-30
source: request
---

# 024 — project-kickoff: fix the contradictions the 023 dry run found in older text

## Job
Make project-kickoff's older text agree with itself in the six places the 023 dry run found, limit the acceptance-test freeze to projects an agent pipeline builds, and fix three small wording slips `/vet` found in 023's own text.

## Context
- Ticket 023 rebuilt project-kickoff and dry-ran its plan stage. The reviewers in that run found six places where text older than 023 contradicts itself. They are listed in 023's outcome as "found, not fixed."
- 023's outcome also listed four rules about how a session behaves that nothing enforces. Logan decided each on 2026-11-30: the freeze becomes pipeline-only, "never layer by layer" loses the "never", and the other two stay as written.
- `/vet` on 022 and 023 (2026-11-30) found nothing must-fix and three small slips in 023's text. They are in the plan below.
- This matches nothing in ROADMAP.md's focus list as it stood before today; Logan asked for it.

## Scope
- `project-kickoff/SKILL.md`: principle 6; Trust layer (acceptance criteria, protected paths); Architecture (build order); the stage table and the files table.
- `project-kickoff/assets/trust.md`: the gates sentence, the acceptance-criteria paragraph, the Stop hook line, protected paths.
- `project-kickoff/assets/lenses/trust.md`, only if a "Look for" line repeats wording changed here.
- `project-kickoff/references/quality-gates.md`: the two jscpd rows.
- `.claude/skills/vet/SKILL.md`: the repo it names for tracing a scaffold change.

Does NOT touch: workspace-scaffold, the hand-off mapping table, the stage structure, the lenses' count, the dependency rule, the module-map naming rule, factory-v2.

## Done looks like
- Principle 6 and `assets/trust.md` claim only what a mechanism holds, and say what the claim depends on.
- One sentence says who approves acceptance criteria, and it is the same in `SKILL.md` and `assets/trust.md`.
- The freeze appears only as a rule for projects an agent pipeline builds, and says who writes the tests.
- A reader of `assets/trust.md` can see why the optional Stop hook doesn't break the pipeline's "no hook that blocks every stop."
- The jscpd label matches what the flag does, per jscpd's own documentation.
- A project that needs to protect a command has a place to put it.
- `SKILL.md` says "per lens" everywhere it describes the plan reviewers.

## Boundary
- **Hand-off:** the mapping table isn't edited. The protected-paths row already sends the list to `permissions.deny`, which is where protected commands go, so check that row still reads correctly once commands are included and say so in the outcome.
- **Another skill's files:** none loaded or edited.
- **Tickets 018 and 019** added the freeze and the build-order rule on purpose. This narrows one and softens one; log both as a decision line that says which earlier lines it changes.
- **The factory's contract** ("no hook that blocks every push or every stop") is the factory's wording and is restated, not reworded.

## Plan

1. **Principle 6 and `assets/trust.md` "Where the checks run."** Replace "three gates no session can skip" with what holds: CI and branch rules are mechanisms and hold for every session, provided the agent can't merge to the production branch with the user's credentials; approval of the unit of work is a recorded convention (`approved:`), not a mechanism. Add one item to the Trust layer facet: state who can merge to the production branch, and if an agent can, say that the ship gate is then a convention too.
2. **Who approves acceptance criteria.** One sentence in both files: the user approves them, or the spec-reviewer does where the unit of work is a ticket, escalating to the user per the escalation list.
3. **The freeze.** Keep it only where the brief says an agent pipeline builds tickets: there the tests are written before the build, by the ticket's author or the pipeline's test stage, and the builder can't edit them. In a hands-on session there is no freeze; a changed test shows in the diff and the reviewer sees it. Remove the freeze sentence from the general acceptance-criteria text in both files and put it under the agent-pipeline item.
4. **Build order.** "Vertical slices, thin and end to end, by default. Building layer by layer is the alternative when …" with the one case where it fits, or no case if none can be named honestly.
5. **Stop hook.** Keep it. This reverses the recommendation to delete it: the hook as written skips when nothing changed, so it already satisfies the pipeline's rule, and the scaffold offers the same hook. Add one clause at the Stop line in `assets/trust.md` saying that, so two reviewers don't read a conflict again.
6. **jscpd.** Read jscpd's documentation for `--threshold`. If it is a ceiling on total duplication, relabel both rows and check that the brownfield command beside it is still the right one for "new only."
7. **Protected commands.** One sentence in the Trust layer's protected-paths item and a matching line in `assets/trust.md`: a command an agent must never run (a host's CLI against production) goes in `.claude/settings.json` `permissions.deny` as a Bash rule, listed beside the paths.
8. **Slips from `/vet`.** The stage table says "a reviewer per facet" and the files table says "one per facet"; both become "per lens", since there are five lenses for six facets. `.claude/skills/vet/SKILL.md` names `career-trajectory`, which isn't in `~/repos`; find where it lives or name the newest scaffolded repo instead.
9. Run `/vet`. Append the decision line to `DECISIONS.md`.

**Verification:** a cold read of principle 6, the Trust layer facet and `assets/trust.md` by a fresh agent, asked to list every place two sentences disagree. Fill `assets/trust.md` once for a hands-on project and once for a pipeline project and check the freeze appears only in the second.

**What this won't catch:** whether the plan stage reads better in a real kickoff. That is 023's open test, and this ticket rides on it.

## Outcome (2026-11-30)
All nine steps are done. `/vet`: clear, nothing must-fix. The fixes made after the cold read were checked by reading the diff; the cold read was not run again.

- **Changed from the plan:**
  - Step 1: CI only reports, and a branch rule that requires it is what blocks a merge, so each gate now says what holds it. `assets/trust.md`'s gates table has a `Held by` column and a line on who can merge. The text also covers a repo with no branch rules.
  - Step 3: the ticket's author doesn't write the frozen tests; the pipeline's own stage does (factory-v2's lock stage, `docs/design.md`). The spec-reviewer template already said a ticket comes with no tests.
  - Step 4: a layer can go first only after the walking skeleton, which stays slice one.
  - Step 5: the hook stays. The claim that a session that changed nothing is "never blocked" was wrong: a session that inherits a red check is blocked for one correction round. The kickoff now says so.
- **Outside Scope, needed to meet Done or keep the skill consistent:** `assets/reviewer.md` lost its freeze rule (the pipeline's gate checks the freeze, and the reviewer agent is for hands-on sessions). Small matching edits in `assets/spec-reviewer.md`, `assets/architecture.md`, `assets/lenses/architecture.md`, and the branch-rules and agent-pipeline items in `SKILL.md`'s Delivery facet. `.claude/skills/ticket/SKILL.md` also named `career-trajectory`, which a search of the home folder five levels deep didn't find.
- **Hand-off:** the mapping table is unchanged. Its `## Protected paths` row sends that whole section to `permissions.deny`, so it covers the commands listed there. The row doesn't mention commands by name.
- **jscpd:** its CI guide (jscpd.dev/guides/ci) says `--threshold` is a limit on total duplication, and that "new only" takes `--baseline` with `--fail-on-new-clones`. It was not run: the cold-read agent's install was denied by the permission check and not retried.
- **Template fill:** a fresh agent filled `assets/trust.md` for a hands-on CLI and a pipeline web app, before the fixes. The freeze appeared only in the second. The pipeline wording moved afterwards but is still behind `IF_PIPELINE`.
- **Found by the cold read, not fixed:**
  - Protected `.env*` patterns cover the `.env.example` that Delivery requires. (Fixed afterwards the same day, without a ticket: the kickoff now names the files one by one.)
  - `assets/reviewer.md` accepts any explained test change, while `assets/trust.md` lets a finished acceptance test change only when Scope names it.
  - `assets/trust.md` says passing checks mean the code does what the criteria say; they don't prove every criterion has a test.
  - No one is named to fix a frozen test the builder reports as wrong.
  - `references/quality-gates.md` calls new dependencies "already ask-first"; the dependency policy says to log them.
  - Mutation testing is "a check that must hold", but the reviewer treats a low score as should-fix. Nothing says whether slow CI jobs must be required checks.
  - `assets/trust.md` says a check outside the check command isn't enforced, but also allows CI jobs; its ordered list of what the command runs leaves out several tools.
  - The trust lens requires every escalation trigger to be irreversible or outward-facing; two on the starting list aren't. The spec-reviewer must quote a ticket line even for the two-round limit, and that limit depends on its own Step 2.
  - The spec-reviewer reads the brief's Decisions section, which the hand-off deletes.
  - `assets/trust.md` lists the format and pre-push hooks as installed. The format hook is only offered later, and no hand-off row installs pre-push.
  - The no-deploy skip mentions only pull-request checks, and doesn't say what the production branch is.
  - Smaller template problems: nested `}}}}` markers, a missing space before "and" in the brief's CI line, no marker for removing the Stop line, `{{BASE}}` undefined, and `npm view` in the reviewer for Python projects.
  - workspace-scaffold (`SKILL.md` and `stop-check.sh`) makes the same "never blocked" claim about the Stop hook. It was out of scope here.
