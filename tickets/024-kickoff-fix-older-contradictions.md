---
status: open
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

## Plan (proposed)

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
