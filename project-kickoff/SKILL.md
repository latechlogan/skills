---
name: project-kickoff
description: Plan a new project before any code or scaffolding exists. First an interview that learns the project (what it is, who uses it, the constraints), then one plan that picks the stack, the data model, the architecture, the trust layer (tests, quality gates, reviewers), delivery, and the unit of work, each with the best fit and one or two alternatives for the user to confirm or change. Leaves the plan in docs/ and hands off to workspace-scaffold. Use whenever the user wants to start, plan, kick off, or build something new that has no repo yet — "new project," "I want to build," "let's make a tool that," "start an app/script/site/service" — even if they ask for code directly; the planning comes first and the skill says so. Also use to resume an unfinished kickoff (docs/brief.md exists with an incomplete Kickoff status). Not for adding features to an existing project.
---

# Project Kickoff

The job is to choose the right architecture for this project from what it is for and what it has to live within. That takes two things in order: learning the project well enough that nothing important is assumed, then weighing each part of the design against what was learned. The user understands the decisions by making them, so the skill puts each one in front of them as a pick with its alternatives and writes down what was chosen and why.

It runs before any code exists, in two stages, and ends by handing off to `workspace-scaffold`.

## Principles

1. **The requirements decide.** Every pick is argued from the brief: a named need, a named constraint, or the user's stated preference. A pick that can't point at one of those is a habit, not a decision.
2. **Every facet gets a considered answer, including "skip."** No branches, no tiers. The facets below are fixed; whether each is worth doing is a fact about *this* project, argued for by you, decided by the user, and logged either way. "Skipped: no persistence" is a valid decision.
3. **A pick comes with its alternatives.** For each facet give the best fit and one or two alternatives worth considering, each with a few lines on what it is and when it would be the better choice. One alternative when only one is credible, and none when the brief settles the question: say "the brief fixes this" instead of inventing a foil. The user confirms or changes.
4. **Familiarity is a real criterion.** Code the user can read is code they can review. When a tool outside their familiarity is clearly better, say so and name the trade; when familiarity is the deciding factor, say that too. Never assume a stack and never hide why one was chosen. See `references/stack-familiarity.md`.
5. **Clean code is a gate, not a request.** Agents write more code than the job needs, reuse less of what exists, and almost never tidy on their own; a paragraph asking for readable code is the weakest lever there is. So the kickoff never writes a style guide. Everything a machine can check about readability — dead code, size, complexity, duplication, layering — goes in the check command; what needs a reader goes to the reviewer as questions; CLAUDE.md gets only the rules that differ from the language's defaults. See `references/quality-gates.md`.
6. **A check blocks only someone who can fix it.** Checks sit at three gates, and each is only as strong as what holds it. What goes in: a unit of work with an approved plan. The approval is a recorded convention; the factory refuses a ticket without it, but any session can write it. What merges: CI running the check command on the pull request. CI reports; a branch rule that requires it is what blocks the merge. What ships: branch rules on the production branch. A branch rule holds for a session only if the session's credentials can't bypass or change it, and it holds "the check is green", not "the user agreed". Everything else, the hooks included, is feedback: optional, conditional, and never the only thing enforcing a rule. The one exception is what protects paths and commands (Trust layer), which has no later gate behind it for what a session reads or runs; that is why the path guard blocks by default, and why both are described as best-effort. A check that blocks the wrong party gets worked around: a dependency audit blocks a builder who can't edit the dependencies, a Stop hook that always runs blocks a session that changed nothing, a pre-push that runs the tests blocks tests pushed red on purpose. The Trust layer and Delivery facets place every check by this rule.
7. **Decide the system, not the sessions.** The kickoff's output is what the system is and which checks hold. It adds no rules about how a later session should work in the repo beyond what a decision here requires. Something a mechanism holds (a deny rule, branch rules, a lint rule) is named once with its mechanism, not repeated as a prohibition.

## The two stages

| Stage | Who does the thinking | Ends with | Stops for the user |
|---|---|---|---|
| 1. Learn the project | the user, interviewed | `docs/brief.md` | once, when the brief is written |
| 2. Plan it | one planner, checked by one reviewer per lens | the plan in `docs/`, confirmed | once, to confirm or change the picks |

State lives in `docs/`, not in the session. `docs/brief.md` is the hand-off from stage one to stage two, so stage two can run in the same session or a new one.

**Resuming.** If `docs/brief.md` exists, read its `## Kickoff status` and every doc already written, and pick up at the first unfinished line. Don't re-ask what the docs answer.

---

## Stage 1: Learn the project

Read what the user has already said and extract everything you can. Then invoke the `grilling` skill to interview them, with this brief for it:

- **Ask about the problem, not the solution.** The interview settles what the project is, who it is for, and what it must live within. It does not ask the user to choose a language, a framework, a database, a host, or a test tool; those are stage two's, where they are weighed with alternatives. If the user volunteers one, record it with their reason and move on.
- **Look facts up; don't ask for them.** A CI plan's limits, an API's quota, a host's free tier: find them.
- **The interview is done when everything under Coverage has an answer**, "none" included, and no branch the user raised is left open.

If `grilling` isn't installed, run the interview the same way yourself: rounds of numbered questions, each with the answer you'd expect and why, asking only what isn't blocked on another open question.

**Coverage.** These are what the plan is decided against. A constraint that isn't written down is one the architecture won't route around.

- **What and who.** One sentence for what it is; who uses it (the user, a stakeholder, a customer). These become CLAUDE.md's first lines at scaffold time.
- **Done looks like.** What v1 does, stated as observable behavior. Then the **walking skeleton**: the thinnest path end to end — one real input to one real output, tested, running where it will actually run. That is milestone one, always: every later slice is an increment against something that already runs. Name it concretely for this project.
- **Explicitly out of scope.** The best scope-creep control an agent has. Ask for it directly; agents add features when the boundary is implied.
- **Constraints inventory.** Go through each; "none" is an answer worth recording:
  - Where it runs (user's machine, a server, an edge runtime, a cron) and where it's hosted
  - Budget, including "must be free"
  - Repo visibility. Private repos on a free GitHub plan have a monthly cap on Actions minutes, and may not get branch rules at all — check both for the user's plan rather than assuming, and record it; Delivery designs against it
  - Secrets: what they are, whether CI can have them
  - External APIs and their quotas or rate limits
  - Time or deadline
  - Anything that must not happen (never write to the production DB, never email real users)
- **Stakeholders.** Only if someone other than the user owns it — who approves what.
- **Use and upkeep.** How often it runs or is used, by whom, on what device; who maintains it and how much time they have for that. A tool used daily on a phone and one run monthly from a terminal want different architectures.
- **Agent pipeline.** Will an agent pipeline (the factory, `factory-v2`) build tickets here? It decides what the repo must provide (Delivery) and is one reason the unit of work defaults to tickets.
- **What the user already wants.** Any tool, pattern, or approach the user brings up themselves, with the reason they give. Record it as a preference; stage two weighs it openly.

Then write `docs/brief.md` from `assets/brief.md`: the sections above, `## Stated preferences`, and `## Open facts` for anything the interview couldn't settle and who can settle it. Replace every `{{PLACEHOLDER}}`; delete every section that doesn't apply. Mark stage one done in `## Kickoff status`.

Stop and say, in one line, what was written and that the plan can be drafted now or in a new session.

---

## Stage 2: Plan it

### Draft

One planner drafts every facet in one pass, in this order: unit of work, stack, data and state, architecture and interfaces, trust layer, delivery. The planner is the session running this stage; it does not hand the drafting of facets to separate agents, because the facets constrain each other (the stack limits the data model, hosting limits CI) and one author is what keeps them consistent.

For each facet:

1. Work out the best fit from the brief, then the alternatives. Look up anything that can have changed since you learned it (a tool's current major version, a host's limits, what a plan tier includes) and mark it "(looked up)"; a version written from memory is a guess.
2. Draft the facet's document from its template, built on the pick, and fill it completely. The reviewers find conflicts in the detail, not in the summary, so a skeleton isn't worth reviewing. The cost is rework when a pick changes; accept it. While `docs/plan.md` exists, every doc is a draft.
3. Fill the brief's `Design response` column for each constraint this facet answers.
4. Add the facet to `docs/plan.md`, a working file the user confirms from. It opens with `## Questions only you can answer`, collected from every facet and from review. Then one section per facet:

```markdown
## Stack
**Pick:** …
**Decided by:** the need, constraint, or preference in the brief that settles it
**Alternatives:**
- **…** — what it is, in a line or two. Better if …
- **…** — what it is. Better if …
**Depends on:** the other facets' picks this one rests on, each named (Stack: the Netlify adapter), or "the brief only"
```

A facet with several parts (the stack's layers, the trust layer's checks) gives its pick as a table, one row per part with what decided it. Give alternatives where a real choice exists, at the level it exists: the whole stack, or one layer.

A skipped facet gets its heading and one line: skipped, and why.

**Diagrams** are Mermaid in markdown — they render in GitHub, VS Code, and Obsidian, and an agent can regenerate them. Hand-drawn diagrams show intent; where the ecosystem has a tool that emits a dependency graph from code (dependency-cruiser or madge for JS/TS, pydeps for Python), add it as a script so there is also a diagram that can't lie.

### Review

Dispatch one reviewer per lens in `assets/lenses/`, in parallel, each as a subagent with its own context; leave out the lens of a skipped facet. The delivery lens also covers the unit of work. Give each: its lens file, and the paths to `docs/brief.md`, `docs/plan.md`, and every drafted doc; the stack reviewer also gets `references/stack-familiarity.md`. Tell them to look facts up rather than recall them. Each reads the whole plan from one seat, which is how a conflict between two facets gets caught. Reviewers report; they don't edit.

Take each finding and either change the plan or decline it with a reason:

- A flaw in a drafted doc: fix the doc.
- A pick the brief doesn't support, when the brief does support another: change the pick, and keep the old one as an alternative.
- A pick that turns on something only the user knows: leave it, and add the question to the top of `docs/plan.md`.

Record the outcome under `## Review` in `docs/plan.md`, short enough to read at the confirm: each pick that moved and why, each finding declined and why. Fixes to the docs don't need listing one by one. One round; a pick changed here reaches the user unreviewed, so say which ones were. Then tick "Plan drafted and reviewed" in `## Kickoff status`.

### Confirm

Present the plan to the user from `docs/plan.md`. Lead with the questions only they can answer, since an answer can move a pick. Then facet by facet: the pick, what decided it, the alternatives, and what review changed. They confirm or change each pick. This is a conversation: answer what they ask, and take as long as they want over any facet.

When a pick changes, re-check every facet whose `Depends on` names it, say which ones moved, and update their docs.

When the user confirms:

1. Make the drafted docs final.
2. Write one line per facet to `docs/brief.md` `## Decisions`, in the scaffold's grammar so they lift straight into DECISIONS.md: `- YYYY-MM-DD — [decision] entry`. Each says what was picked, over what, and why, and what would make the alternative the better choice later. Skips are decisions.
3. Delete `docs/plan.md`; the decision lines and the docs now hold everything in it.
4. Mark the stage done in `## Kickoff status`, and hand off (below).

---

## The facets

What each facet has to settle. The planner covers every item or logs why it doesn't apply.

### Stack

The stack decides what the user can read, and reading is how review happens.

Read `references/stack-familiarity.md` first. Covers language/runtime, framework, persistence, test runner, formatter/linter, and hosting as applicable. For each pick, say which of these decided it: fit for the problem, a constraint in the brief, or the user's familiarity. When a tool outside their familiarity would be better, name it and name the cost of not reading it fluently; it is the pick or an alternative on its merits, and the user chooses at the confirm.

**Dependency policy.** Decide it here and log it: lockfile committed, versions pinned, and the bar above which adding a dependency is a decision the agent logs rather than a thing it just does. Agents add libraries freely; the policy is what stops that. Three checks travel with every addition, because agents also add packages that sound right but aren't: the name is exactly the intended package, the package is old enough and used enough to trust (`npm view <name> time.created` and weekly downloads), and the reason is stated in the unit of work. Version freshness (Renovate) is deferred by default and logged as such — it fires on a calendar, not a signal — and revisited when a repo has users or a major falls behind.

**Quality gates.** With the linter, pick the tools that make "clean" checkable in this ecosystem — dead code (unused locals *and* unused exports, files, dependencies), function size and complexity, duplication, and layering — from `references/quality-gates.md`. Name them in the stack table; the Trust layer puts them in the check command with thresholds. A row the ecosystem has no tool for is a fact to write down, because it falls to the reviewer.

Drafts `docs/brief.md` `## Stack`.

Skip when: never. Even a script has a language and a runtime.

### Data and state

The data model is usually more decisive than the architecture, and most testing and CI pain traces back to it: tests that need a real database, no fixtures, no seed data.

Drafts `docs/data-model.md` from `assets/data-model.md`.

- Entities and their relationships (a Mermaid `erDiagram` if there's more than a couple)
- What is stored versus derived — derived data that gets stored is a bug factory
- Schema and migration approach, and who runs migrations
- Seed data and fixtures: what tests run against, where it lives, how it's regenerated
- For in-memory or file-based state: the shape, and where it's read and written

Skip when: there is no persistence and no state beyond a function's arguments. Log the skip; a project that later grows state will find the decision and know it was deliberate.

### Architecture and interfaces

What owns what, how data moves, and where the boundaries are. The interface plan is what makes a later UI cheap instead of a rewrite.

Drafts `docs/architecture.md` from `assets/architecture.md`.

- **Module map.** A table: module — owns — receives — emits. One row per meaningful unit. If a row is hard to write, the boundary is wrong.
- **Container diagram.** Mermaid flowchart of the pieces and what talks to what. Intent, not detail.
- **Sequence diagram per primary use case.** One per "when the user does X" for the two to four things the system mainly does. Boxes don't show flow; these do.
- **Core and adapters.** Name the boundary between the logic and everything that touches the outside world (CLI, HTTP, DB, external APIs, a future UI). Logic behind an interface; each entry point is an adapter. This is the ports-and-adapters pattern; naming it lets the agent apply it consistently.
- **Where a new file goes.** Name the layers this project has and the one direction dependencies point, then write the placement table: kind of code → directory → what it may import. For an HTTP service the familiar vocabulary is controller → service → repository; that is ports-and-adapters with the controller and repository as adapters and the service as the core, so use the words the user reads and keep the direction. The table is what makes layering enforceable (the Trust layer writes one dependency rule per forbidden arrow) and what makes agent-written code predictable to read: a reader who knows the table knows where to look. The names in the module map are the names in the code; a module, type, or function called something else is a finding.
- **Primary interface, day one.** How the user interacts with the thing before any UI exists — a CLI, a REPL, an HTTP endpoint. Decide it so the project never lives only in files.
- **UI plan.** What a UI would show and which ports it would use, written even when no UI is built. Recommend building it only when the lift is small relative to the project; otherwise the plan is enough and the ports keep it cheap. If a UI is built in v1, that decision switches on the Trust layer's UI gates — accessibility lint, an axe run, a bundle-size ceiling — regardless of who uses it; whether anyone but the user uses it decides the judgment half.
- **Observability.** Structured logging from the start, with a debug mode that shows data moving through the sequence diagrams at runtime.
- **Build order.** Vertical slices by default, each thin and end to end. The walking skeleton from the brief is always slice one. After it, finish a layer ahead of the slices that use it only when none of them can be correct until it is complete, such as a full historical import every result is computed from, and say so. List the first three or four slices in order.
- **Generated graph.** If the ecosystem has a tool for it, add the script and name it here.

Skip when: a single-purpose script with one path gets the module table and one sequence diagram and nothing else. Log it.

### Trust layer

The user trusts green checks instead of reviewing every line. That only holds when the tests are independent of the code: tests written by the agent that wrote the implementation, in the same context, tend to pass because they test what was built, not what was asked for. This facet builds the independence.

Drafts `docs/trust.md` from `assets/trust.md`, `.claude/agents/reviewer.md` from `assets/reviewer.md`, and, when the unit of work is a ticket, `.claude/agents/spec-reviewer.md` from `assets/spec-reviewer.md`.

- **Acceptance criteria.** Every unit of work carries checkable criteria, and tests are named after them. The criteria are approved before the build, by the user or, when the unit of work is a ticket, by the spec-reviewer, which escalates to the user whatever the escalation list names. Tests trace to the spec, not the implementation. Decide the convention here. In a hands-on session the same agent may write the code and its tests, so the independence comes from criteria approved first and a reviewer with its own context; a pipeline build adds tests written by a separate stage (Delivery, "Agent pipeline"). Once a unit of work is done, its acceptance tests are regression tests: a later unit of work may change one when its Scope names the file and the change, so whoever approves the spec sees it and the reviewer can check it.
- **Test layers for this project.** Which of unit, integration, end-to-end exist and why; what each protects against. Don't prescribe a pyramid — decide what this system's failure modes are and test at the layer where they show.
- **The check command.** One command — `npm run check`, `make check`, whatever fits — holding everything a builder can fix: format check, lint, typecheck, tests, the test-integrity and code-quality rules, and a secrets scan. CI runs it on every pull request, and that is the merge gate; one command means a session and CI never disagree about what green is. A check that must hold but is too slow for every run — mutation testing, end-to-end tests, the axe run — goes in a CI job on the pull request, scoped to the paths it judges when that saves minutes. `/vet` may run it earlier in a hands-on session, but `/vet` is never its only home: a session skill never runs on work an agent pipeline builds. Hooks are optional feedback. If the project wants a Stop hook, it skips when nothing changed since its last green run, and a red result blocks for one correction round, then lets the session stop. It can still block a session that inherits a red check.
- **Who can merge.** Name who can merge to the production branch, and whether any credentials an agent uses can merge there or can bypass or change its branch rules. If an agent can merge, the user's say over what ships is a convention. If there are no branch rules, or the agent can bypass or change them, the green check is one too. Answer for hands-on sessions and any pipeline separately when their credentials differ. Write whichever is true in `docs/trust.md`.
- **Mechanical versus judgment.** Split every check into what a machine verifies (→ the check command, or a CI job on the pull request) and what needs a reviewer's judgment (→ REVIEW.md). Never both: the scaffold's principle 2, that REVIEW.md never repeats a mechanical check, applies unchanged.
- **Code quality.** Split it the same way. Mechanical, into the check command with each threshold logged as a decision: unused locals and unused exports, orphan modules, function size and complexity, duplication, the layering rules from Architecture's placement table, name shape. Judgment, into `docs/trust.md` `## Code quality` and from there REVIEW.md: do names use the module map's words, does each function do one thing, do comments say why, is anything speculative (an abstraction with one caller, an option nobody asked for, handling for a case that cannot happen), did the diff re-implement something the repo already had. `references/quality-gates.md` has the tools and starting thresholds by ecosystem. Thresholds are tripwires, not targets: start at the defaults and move them once the first slices land. Do not write a style guide — the language's conventions are already known, the gates catch the rest, and a long CLAUDE.md is how rules get ignored.
- **Test integrity.** The user reviews the plan and the checks, not the diff, so a test the agent skipped, focused, deleted, or loosened to get green hides the failure from them. A committed focused or disabled test fails the check command (the lint rule per ecosystem is in `references/quality-gates.md`; where there is none, say so in `docs/trust.md`). A removed or loosened assertion has no tool: the reviewer treats it as must-explain, not an automatic failure, because legitimate deletions happen.
- **Must-never rules.** For each rule in the brief's `Must never happen` table, find what enforces it and fill the table's other two columns: `Held by` (the mechanism and where it is configured, or "nothing") and `Doesn't stop` (the way around it that the mechanism leaves open, or blank). Split a rule that is really two. That table is the one home for these rules.
- **Supply chain.** A dependency audit — `pnpm audit --audit-level=high`, `npm audit --audit-level=high`, or `pip-audit` — runs as a weekly scheduled workflow, not in the check command: a new advisory fails for reasons unrelated to the change being checked, and blocks a builder who may not be allowed to edit the dependencies. A failed run reaches the user, who decides the bump. The reviewer checks every new dependency against the Stack facet's dependency policy. See `references/quality-gates.md` `## Supply chain`.
- **UI gates.** Only when Architecture builds a UI in v1: accessibility lint at source, an axe or pa11y run over the built pages, and a `size-limit` ceiling on the bundle. A static build runs axe in the check command; anything that needs a running server runs it in the end-to-end layer, placed like any slow check (above). Automated tooling finds roughly half of real accessibility issues; the other half is judgment, switched on by the brief's "who": if anyone but the user uses it, REVIEW.md gets a keyboard-only walk of the main flow and the reviewer asks whether every new interactive element has a name, a role, and a visible focus state. No UI → log "skipped: no UI" and move on.
- **Protected paths.** The files an agent must never read or edit in this project — each `.env` file that holds real values, `secrets/`, production migrations, anything holding real data — listed in `docs/trust.md`. Name the `.env` files one by one (`.env`, `.env.local`, `.env.production`): a pattern like `.env*` or `.env.*` also matches `.env.example`, which is committed and which agents have to read and edit. If the Bash guard matches by prefix, `.env.example` goes on its exceptions list. At scaffold time the paths become a permissions deny list for the file tools and a PreToolUse guard on Bash, because a deny rule on Read does not stop `cat .env`. CLAUDE.md's "ask first" is advisory; this is the enforced form, and it keeps a secret out of the session transcript as well as the repo. The guard is a script that blocks every mention of a protected path by default, with a short named list of exceptions, not a regex in the settings JSON: a pattern that lists the bad forms leaks each form nobody listed. The docs call it best-effort: it catches accidents in command text, and a command can reach a file without naming it. A command an agent must never run, such as a host's CLI against production, is listed beside the paths and becomes a Bash rule in `permissions.deny`. That is best-effort too: the rule matches command text, so keeping the credential out of the session is stronger where that's possible.
- **Mutation testing.** Coverage says the code ran; mutation score says the tests would notice if it broke — it is the actual measurement of whether green means anything. Recommend it for core logic where wrong-and-green is expensive (Stryker for JS/TS, mutmut for Python); recommend skipping it for glue and scripts. When enabled it is a check that must hold, placed like any slow check (above), typically a CI job on pull requests that touch the core. Log the call.
- **The reviewer agent.** Write `.claude/agents/reviewer.md` for this project from the template: it gets the spec and the diff, reads `docs/trust.md` and REVIEW.md, runs the check command, and never reads the implementer's conversation. Its own context window is what makes it independent — and it is the reader the code quality judgment items are written for, which is why they are questions and not rules. At scaffold time, `/vet` dispatches it — write the `## For /vet` section in `docs/trust.md` so the scaffold knows.
- **The spec-reviewer.** When the unit of work is a ticket, write `.claude/agents/spec-reviewer.md` from the template. It reviews the ticket alone, before anything is built, against the docs and the escalation list in `docs/trust.md`, and returns approve, changes, or escalate. Its approve is what lets a ticket's `approved:` be set without the user reading the spec; escalate always reaches the user. Decide the escalation list here: the changes that can't be taken back or that reach outside the repo (a migration against real data, something sent or published, a must-never item, a protected path), plus work beyond the brief's scope. `assets/trust.md` `## Escalation list` has the starting set. Keep it short and mechanical: every trigger is a ticket that waits for the user, and a mechanical list keeps the reviewer from judging how much a change matters.
- **What green doesn't catch.** Say it plainly in the doc: passing checks don't catch "built the wrong thing." The acceptance criteria on each unit of work are where that gets caught.

Skip when: a throwaway script may skip mutation testing and the reviewer; it still gets a check command and acceptance criteria, because those cost nothing.

### Delivery

CI/CD that gets bolted on later inherits every limit the architecture didn't plan for. Deciding it with the brief's constraints in view is what makes it fit.

Drafts `docs/brief.md` `## Delivery`.

- **Where it runs and how it gets there.** The deploy target from the brief, the deploy path (push to main, tagged release, manual), and rollback.
- **CI provider and its limits.** CI is the merge gate: it runs the check command, plus the slow-check jobs from the Trust layer, on every pull request into the main branch and into the production branch when that is a separate one (its branch rules need a green run), and on every push to the main branch when sessions push there directly. That makes Actions minutes on a private repo a design input. Cancel superseded runs on a pull request (a concurrency group with cancel-in-progress for pull requests, never for the main branch, where each push run needs a group of its own or a queued run is dropped). Then estimate a month — runs per unit of work, times units a month, times minutes per run — and record it in the brief against the plan's limit. An agent pipeline pushes after every stage, so one unit of work can start several runs.
- **Branch rules.** The ship gate: the production branch takes only a pull request with the check green, and can't be force-pushed or deleted. They are server-side, so they don't depend on how a session or machine is set up, only on its credentials (Trust layer, "Who can merge"). They are a repository setting the user switches on; name them in the hand-off. If the user's plan doesn't offer them, there is no ship gate: log that instead.
- **Pre-push hook.** A secrets scan only, because a pushed secret is the one thing a later check can't undo. It is best-effort: `--no-verify` or a clone without the hook set up skips it, so the check command's secrets scan in CI is the backstop: it can't unpush a secret, but it flags one to rotate. Everything else waits for CI on the result; a pre-push that runs the check blocks pushes that are red on purpose, such as acceptance tests written before the code.
- **Agent pipeline.** The brief says whether an agent pipeline (the factory, `factory-v2`) will build tickets here. Log the answer either way. If yes, the brief lists what the repo provides for it: one check command that CI also runs; a command that runs named test files; a setup command for a fresh checkout; CI on pull requests; no hook that blocks every push or every stop. The factory owns that contract; the list restates it so the kickoff needs nothing outside this skill. It fits only a repo with a test suite. The factory refuses a ticket whose `approved:` is empty, and runs its own reviewers, which read REVIEW.md; `/vet` and the reviewer agent are for hands-on sessions. In a pipeline build, a separate stage writes the ticket's acceptance tests before the build, and they are frozen until the ticket is done, so the builder can't edit the tests it is graded by; the pipeline's own gate checks that. The freeze applies only to pipeline builds.
- **Configuration and secrets.** Config validated at startup so a missing variable fails loudly and early; a committed `.env.example`; secrets never in the repo; which secrets CI has, and what tests do without the ones it doesn't.
- **Failure modes.** For each external dependency: what happens when it's down or slow, retries, and whether operations are idempotent.
- **Dependency security between sessions.** The check command runs only when someone is working. Dependabot security updates (repo Settings → Code security) open a PR when an advisory lands between sessions, and only then. Like the branch rules, the agent cannot switch it on — name it in the hand-off as the user's. Version-update bots stay deferred per the Stack facet.

Skip when: a local-only tool with no deploy target logs "no deploy; CI runs the check command on pull requests" and moves on.

### Unit of work

Drafts `docs/brief.md` `## Unit of work`. Decided first, because the trust layer's spec-reviewer depends on it.

**Tickets, unless the brief gives a specific reason for something else.** A ticket is `tickets/NNN-slug.md` with a job, a scope, checkable done criteria, and an approved plan; it is what the factory builds from, so a ticket repo can be handed to an agent pipeline later without changing how its work is written. Pick something else only when the work has no discrete deliverables to write a finish line for, and say in the decision line what the reason is and what the unit is instead. When it is tickets, no alternative needs listing. With tickets, the Trust layer's spec-reviewer and the `approved:` field apply; `workspace-scaffold` installs `/ticket`.

---

## Hand off to workspace-scaffold

Invoke `workspace-scaffold`. Tell it the kickoff docs are the answers to its Step 2 and it should extract rather than re-ask. The mapping:

| Kickoff produced | Scaffold consumes it as |
|---|---|
| `brief.md` What / Who / Stakeholders | CLAUDE.md intro lines, `## Stakeholders` |
| `brief.md` Done looks like, walking skeleton | ROADMAP.md `## Current goal` (the skeleton), `## Definition of done` |
| `brief.md` Explicitly out of scope | ROADMAP.md `## Explicitly out of scope` |
| `brief.md` Must never happen, rows held by nothing | CLAUDE.md `## Rules that must not bend`, one line each |
| `brief.md` Must never happen, rows a mechanism holds with a `Doesn't stop` gap | CLAUDE.md `## Rules that must not bend`, one line for the gap only |
| `brief.md` Must never happen, rows a mechanism holds fully | Nothing in CLAUDE.md; the brief's table is the record |
| `brief.md` Unit of work | The scaffold's unit-of-work decision, taken as written; tickets unless the brief says otherwise |
| `brief.md` Stack, Delivery | CLAUDE.md `## Commands` (the check command, deploy; with an agent pipeline, the setup and named-test commands too) |
| `brief.md` Decisions | DECISIONS.md, lifted verbatim; then delete the section from brief.md |
| `docs/*.md` | CLAUDE.md `## Where things live` pointers, one line each with when to read it |
| `architecture.md` Build order | ROADMAP.md `## This cycle's focus` |
| `trust.md` mechanical checks | The check command and the CI workflow, built with the walking skeleton; nothing for the scaffold to install. Hooks are optional feedback: a formatter on save and a Stop hook that skips when unchanged, offered in the scaffold's Step 4 and installed then, before the walking skeleton, with `--requires` so it stays quiet until the file the check command needs exists; user approves |
| `trust.md` judgment checks | REVIEW.md |
| `trust.md` `## Code quality` mechanical rows | Already in the check command; nothing to install |
| `trust.md` `## Code quality` judgment questions | REVIEW.md `## Readability` |
| `trust.md` `## Protected paths` | `.claude/settings.json` `permissions.deny` plus a PreToolUse guard script on Bash that blocks by default; user approves |
| `brief.md` Delivery, Dependabot and branch-rules lines | The hand-off summary names both as the user's to switch on |
| `architecture.md` `## Where a new file goes` | CLAUDE.md `## Where things live` pointer: "read before adding a file" |
| `trust.md` `## For /vet` | The project's `/vet` body — dispatch the reviewer |
| `.claude/agents/reviewer.md` | Already in place; scaffold references it, doesn't rewrite it |
| `.claude/agents/spec-reviewer.md` (tickets only) | Already in place; the scaffold's `/ticket` dispatches it before setting `approved:` |

The scaffold also installs what needs no kickoff input: `/wrap`, `/ticket` and `tickets/README.md` when tickets are the unit of work, and the SessionStart hook that prints the residue.

The kickoff adds nothing to CLAUDE.md `## Working style`. How sessions work in the repo is the scaffold's default and the project's to change.

After the scaffold runs, set `## Kickoff status` to complete. The repo is now the plan.

---

## Files this skill ships

| Path | Read when |
|---|---|
| `references/stack-familiarity.md` | Stack — the user's read/write familiarity by tool |
| `references/quality-gates.md` | Stack and Trust layer — tools and starting thresholds for dead code, complexity, duplication, layering, and focused or disabled tests, by ecosystem |
| `assets/brief.md` | Stage 1 template; Stack and Delivery sections filled in stage 2 |
| `assets/data-model.md` | Data and state template |
| `assets/architecture.md` | Architecture and interfaces template |
| `assets/trust.md` | Trust layer template |
| `assets/reviewer.md` | Trust layer — template for `.claude/agents/reviewer.md` |
| `assets/spec-reviewer.md` | Trust layer — template for `.claude/agents/spec-reviewer.md` |
| `assets/lenses/*.md` | Stage 2 review — one file per lens, given to that lens's reviewer |

This skill never edits its own references or assets. A change to the familiarity map is the user's, made by hand.
