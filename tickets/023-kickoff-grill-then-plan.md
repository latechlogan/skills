---
status: in-progress
created: 2026-11-30
source: request
---

# 023 — project-kickoff: grill first, then one plan with a pick and alternatives per facet, reviewed by lens

## Job
Replace project-kickoff's six gated phases with two stages. Stage one runs the `grilling` skill to learn the project and writes `docs/brief.md`. Stage two has one planning agent draft every facet of the plan from that brief, each with a best fit and one or two alternatives; a reviewer per facet checks the draft; Logan confirms or changes the picks once; then it hands off to workspace-scaffold. Tickets become the default unit of work.

## Context
- Logan's design, 2026-11-30, in the same session that produced ticket 022. In his words: run the grill skill "to surface as much information about a new project as possible"; use that to hand off to an updated kickoff that "would consider each facet of the architecture in light of the information from the handoff"; "one agent would create the plan to keep it cohesive, but we could use individual reviewers for each facet, similar to what we are doing in factory"; for each facet "a best fit along with 1 or 2 alternatives worth considering", each with brief context; he confirms or changes; then workspace-scaffold. "Project-kickoff should always favor a ticket for the work process unless there is a specific reason to choose a different path. That is to keep it aligned with factory."
- Today the skill stops six times (`project-kickoff/SKILL.md`, "How a phase runs", step 6) and asks its questions phase by phase, so a constraint learned in Phase 6 (CI minutes) can arrive after Phase 4 set the architecture. Asking everything first removes that ordering problem and cuts the stops to two.
- **`grill-me` can't be invoked by a skill.** `~/.claude/skills/grill-me/SKILL.md` has `disable-model-invocation: true` and only calls `grilling`. The kickoff names `grilling`. Neither lives in this repo; naming a skill and handing off to it is allowed, loading its files is not.
- **`grilling` asks for decisions and recommends an answer to each.** Left alone it will have Logan pick the stack in the interview, and stage two's alternatives would have nothing to weigh. The kickoff has to tell it what to cover and what to leave open: the problem, the users, what done looks like, what is out of scope, the constraints inventory, what Logan already knows he wants, and how he'll use and maintain it. Solutions stay open unless Logan volunteers one, which is recorded as a preference with its reason.
- The constraints inventory in Phase 1 is the list that catches the CI-limit problem. It must survive as the grill's required coverage, or the redesign reintroduces the pain the skill was written for.
- `docs/brief.md` is already where kickoff state lives and what makes a kickoff resumable. It is the hand-off between the stages; no second hand-off file.
- factory-v2 staffs reviewers by lens (`~/repos/factory-v2/src/lenses/`: code, data, security, ui, ux). The kickoff copies the idea, not the files.
- Facets are coupled: the stack limits the data model, hosting limits CI. So each reviewer reads the whole draft through one lens and reports to the planner, who alone edits the plan. A reviewer that sees only its own facet can't catch a conflict between two.
- **The skill's goal changes (Logan, 2026-11-30).** Avoiding the "magic box" is no longer the goal. The goal is selecting the right architecture for the project from its intent and requirements. Logan understands the decisions by being in the conversation that makes them, so the skill produces nothing whose only job is to teach him the system, and it installs no walk-throughs: he asks for one when he wants it. The opening section and principle 1 ("Understanding is the deliverable") are rewritten to say this.
- **Both skills dictate more behavior than their intent needs (Logan, 2026-11-30, about this ticket and 022).** The kickoff's intent is a well-chosen architecture and a repo set up to build it. A rule about how a session should work in the finished repo has to earn its place against that; the default is to leave it out.
- Ticket 022 named a second source of rigidity in kicked-off repos: the milestone walk-through as a required stop (5 repos), the escalation list, and how much maps into "Rules that must not bend" (81 "Never" lines across fourteen CLAUDE.md files). Those are this skill's to loosen and belong in this ticket. Logan agreed to fewer "Never" lines.
- This matches nothing in ROADMAP.md's current focus. Logan's call.

## Scope
- `project-kickoff/SKILL.md`: rewritten around the two stages. The concerns inside today's Phases 2 to 6 are kept as the facets' content; what changes is who answers them and when.
- `project-kickoff/assets/brief.md`: becomes the grill's output and the stage hand-off (adds what the grill learned that has no section today; `## Kickoff status` tracks two stages).
- `project-kickoff/assets/`: new reviewer lens files for plan review, one per facet.
- `project-kickoff/assets/trust.md`, `data-model.md`, `architecture.md`: each gains the pick-and-alternatives record for its facet.
- Phase 7's mapping table, and the three "regardless of project" Working style lines.
- `workspace-scaffold/SKILL.md` Step 2 and "Decided per project": checked against the new hand-off, per the hand-off rule. Edited only so the scaffold takes the kickoff's unit-of-work answer instead of re-deciding it.

Does NOT touch: the `grilling` skill, `references/stack-familiarity.md` and `references/quality-gates.md` content, `assets/reviewer.md` and `assets/spec-reviewer.md` (those review code and tickets in the built project, not the plan), the scaffold's templates (ticket 022), factory-v2, any existing kicked-off repo.

## Done looks like
- A real kickoff conversation stops for Logan twice between "I want to build X" and the scaffold hand-off: once when the grill's frontier is empty and the brief is written, once to confirm the plan.
- `docs/brief.md` after stage one answers every item in the constraints inventory, "none" included, and names no stack Logan didn't bring up himself.
- `project-kickoff/SKILL.md` contains no "magic box", no walk-through, and no Working style lines installed regardless of project.
- The plan Logan confirms shows, for each facet (stack, data and state, architecture and interfaces, trust layer, delivery, unit of work): the pick, what decided it, one or two alternatives, and for each a few lines on when it would be the better choice. A facet that doesn't apply says "skipped" and why.
- Each facet's reviewer findings are visible in what Logan sees, as what the planner changed and what it declined with a reason.
- Changing one pick at the confirm step makes the planner re-check the facets that depend on it, and say which.
- The unit of work is tickets unless the plan states the specific reason it isn't.
- A stage-two run started in a fresh session from `docs/brief.md` alone produces the plan without re-asking what the brief answers.
- workspace-scaffold, handed the result, asks nothing the docs answer.

## Boundary
- **The hand-off to workspace-scaffold** changes on the kickoff side. The Phase 7 table and the scaffold's Step 2 are checked together in this ticket. The decision-line grammar (`- YYYY-MM-DD — [decision] entry`) is unchanged.
- **Depends on ticket 022** for the scaffold's new Permissions and Working style wording; do 022 first.
- **Ticket default vs. the scaffold's predicate.** The scaffold alone, on a repo with no kickoff, still decides the unit of work by the shape of the work (a research repo names its own). The ticket default is the kickoff's.
- **Existing kicked-off repos** (purser, knock, rcrm-api-database, rm-weekly, ff-weekly, Websites) keep their docs; nothing is migrated. rm-weekly and ff-weekly use slice specs, which the new default would not have chosen; they stay as they are.
- **Cost.** One planner plus up to six reviewers per kickoff. Kickoffs are rare, so accepted; one review round, not a loop.
- **Principle 5** ("phased, gated, resumable") is rewritten: resumable stays, through `docs/brief.md`; gated goes from six to two.
- **Principle 1** and the "magic box" framing in the skill's opening and in Phase 4's and Phase 5's "Why" lines go. The diagrams and the module map stay where they record an architecture decision; they are no longer justified as teaching material.
- Testing needs a real kickoff conversation (REVIEW.md, this repo's CLAUDE.md). Logan has a next project in mind; that is the test.

## Plan

Pattern: planner with lens reviewers (one author, several single-concern critics), the same split factory-v2 uses for code. Rejected: one agent per facet writing its own section (the facets are coupled, and six authors produce six plans that have to be reconciled), and keeping the phases with fewer stops (the ordering problem stays).

1. **Stage one, in `SKILL.md`.** Read the conversation, then invoke `grilling` with a brief that sets its coverage (today's Phase 1 concerns, the full constraints inventory, the agent-pipeline question from Phase 6, who else uses it, how Logan will use and maintain it) and its limit (ask about the problem; don't ask him to choose solutions; record any he volunteers as a stated preference). When the frontier is empty, write `docs/brief.md` and stop: one line saying what was written and that stage two can run now or in a new session.
2. **`assets/brief.md`.** Add sections for stated preferences and for open facts the grill couldn't settle. `## Kickoff status` becomes two lines.
3. **Stage two, the planner.** One agent reads `docs/brief.md` and the two references and drafts all facets in one pass, in dependency order (stack, data, architecture, trust, delivery, unit of work). Each facet records the pick, what decided it (fit, a named constraint, or familiarity, as principle 4 already requires), and one or two alternatives with when each would win. Unit of work: tickets, unless the brief gives a specific reason.
4. **The lens reviewers.** One file per facet in `assets/`, each a short list of what to look for in the whole draft from that seat (the data lens asks whether the stack and the tests can actually hold this model; the delivery lens checks the CI estimate against the brief's limits). Dispatched in parallel, each with the brief and the full draft. They report; the planner edits or declines with a reason. One round.
5. **The confirm.** Present facet by facet: pick, alternatives, reviewer changes. Logan confirms or changes. On a change, the planner re-checks dependent facets and names them. Then write `docs/data-model.md`, `docs/architecture.md`, `docs/trust.md` and the brief's Stack and Delivery sections, and the decision lines.
6. **Loosening, from ticket 022's findings.**
   - The three Working style lines the kickoff adds "regardless of project" are removed, the milestone walk-through first. The skill says nothing about walk-throughs anywhere. Build order stays in `docs/architecture.md`, where it is a decision; "tidy before /vet" goes, since the standards checks in the check command and the reviewer already cover it.
   - The Phase 7 row sending the brief's constraints and must-not-happens to "Rules that must not bend" is narrowed: a rule a mechanism already holds (a deny rule, branch rules, a lint rule) is named once in `docs/trust.md` with its mechanism and not repeated as a "Never" line; CLAUDE.md gets only the rules nothing enforces.
   - The escalation list's starting set in `assets/trust.md` is cut to what is irreversible or outward-facing, matching ticket 022's Permissions rule.
7. **Hand-off.** Update the Phase 7 table for the new files and for the unit-of-work answer. Check `workspace-scaffold/SKILL.md` Step 2 and "Decided per project" so the scaffold takes that answer from the docs.
8. `/vet`, then the test.

**Tested on:** Logan's next real project, as a full kickoff. Before that, a dry run of stage two against an existing brief (purser's `docs/brief.md`) in a scratch folder, to see whether the planner's picks and alternatives read as real choices.

**What this won't catch:** whether the picks are right. A plan can read well and still choose badly; that shows when the walking skeleton is built on it.

## Outcome (2026-11-30)
Built and dry-run. Status stays `in-progress`: the real test is Logan's next kickoff conversation, and stage one (the interview) has not been run at all.

- **What was built.** `project-kickoff/SKILL.md` is two stages. Stage 1 invokes `grilling` with a coverage list and writes `docs/brief.md`. Stage 2 has one planner draft every facet in full, records each pick with its alternatives in a working `docs/plan.md`, dispatches one reviewer per lens (`project-kickoff/assets/lenses/`: stack, data, architecture, trust, delivery), and confirms with Logan. The six phases' concerns are kept as the facets. No walk-throughs, no "magic box", and the kickoff adds nothing to CLAUDE.md `## Working style`.
- **Differs from the plan in three places.** (1) Picks and alternatives are not stored in each facet's doc: they live in `docs/plan.md` until the confirm, then become one decision line per facet and the file is deleted, so there is one home. (2) Must-never rules have one home, the brief's table, with `Held by` and `Doesn't stop` columns; only a rule held by nothing, or the gap a mechanism leaves, becomes a CLAUDE.md line. (3) `## Kickoff status` has four lines, not two, so a kickoff can resume between draft and confirm.
- **Hand-off.** The mapping table gained the unit-of-work row and the three must-never rows. `workspace-scaffold/SKILL.md` Step 2 takes the unit of work from the brief when a kickoff ran. The decision-line grammar is unchanged.
- **Dry run.** A fresh agent ran stage 2's draft and review on a brief cut from purser's, with nothing else from that repo. Reading the whole plan through one lens worked: nearly every serious finding crossed two facets (a database driver mode the tests couldn't tell apart from the right one; a sync that couldn't finish inside the host's time limit; a release gate an agent's credentials could pass). Review moved four picks.
- **Fixed from the dry run:** how detailed a draft is (complete); what `Depends on` holds; a facet with several parts gives its pick as a table; no invented alternative where the brief settles it; unit of work is decided first and reviewed by the delivery lens; the planner and reviewers look facts up (the draft had a framework version two majors stale, from memory); when a finding may move a pick and when it becomes a question for Logan; `## Review` stays short; the status line is ticked after review; branch rules on a private repo are checked against the user's GitHub plan.
- **Cost, for Logan to weigh:** the five reviewers used about 460k tokens and returned about 75 findings, with the two biggest found four times each. Fewer lenses would cut that; which ones earn their place needs a second run to say.
- **Found, not fixed (older text, each its own decision):**
  - Principle 6 says three gates "no session can skip", but `approved:` is a text field any session can write, and an agent merges with the user's credentials.
  - `assets/trust.md` says criteria are "approved by the user before implementation starts"; `assets/spec-reviewer.md` exists to let specs through without the user reading them.
  - Who writes a ticket's acceptance tests, and when the freeze starts in a hands-on session, is not stated anywhere.
  - `assets/trust.md` offers an optional Stop hook beside the factory line "no hook that blocks every stop"; two reviewers read them as conflicting.
  - `references/quality-gates.md` labels `jscpd --threshold 0` as "0% new"; a reviewer says the flag means zero in total. Unverified.
  - Protected paths cover files only; this run needed protected commands (a host's CLI) and had no place for them.
- **Still session conduct with no mechanism behind it,** kept because tickets 018 and 019 put them there on purpose: the acceptance-test freeze, "adding a dependency is a logged decision", "vertical slices, never layer by layer", and "the names in the module map are the names in the code". Logan's call whether any goes.
