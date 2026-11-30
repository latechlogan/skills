# {{PROJECT_NAME}} — Brief

<!-- Written by project-kickoff. Stage 1 (the interview) fills everything down to Open facts. Stage 2 (the plan) fills Stack, Delivery, Unit of work and Decisions. Delete any section that doesn't apply rather than leaving it empty. -->

## What

{{ONE_SENTENCE}}

## Who

{{WHO_USES_IT_AND_HOW}}

**Use and upkeep:** {{HOW_OFTEN_ON_WHAT_DEVICE}}; maintained by {{WHO_WITH_HOW_MUCH_TIME}}.

## Done looks like

{{V1_AS_OBSERVABLE_BEHAVIOR}}

**Walking skeleton (milestone 1):** {{THINNEST_END_TO_END_PATH}} — tested, running on {{RUNTIME_TARGET}}.

## Explicitly out of scope

- {{NOT_THIS}}
- {{NOT_THAT}}

## Constraints

| Constraint | Value | Design response |
|---|---|---|
| Runs on | {{RUNTIME}} | |
| Hosted at | {{HOSTING_OR_NONE}} | |
| Budget | {{BUDGET}} | |
| Repo visibility | {{PUBLIC_OR_PRIVATE}} | {{CI_MINUTES_RESPONSE}} |
| Secrets | {{WHAT_THEY_ARE_AND_WHETHER_CI_HAS_THEM}} | |
| External APIs | {{NAME_AND_QUOTA}} | |
| Deadline | {{DATE_OR_NONE}} | |
| Agent pipeline | {{WILL_THE_FACTORY_BUILD_TICKETS_HERE — yes, no, or later}} | |

<!-- Design response is stage 2's column: what the plan does about each constraint. -->

**Must never happen:**

<!-- Stage 1 writes the rules. Stage 2 (Trust layer) fills the other two columns. This table is the one home for these rules; a row held fully by a mechanism gets no line in CLAUDE.md. -->

| Rule | Held by | Doesn't stop |
|---|---|---|
| {{NEVER_THIS}} | {{THE_MECHANISM_AND_WHERE_IT_IS_CONFIGURED — a deny rule, branch rules, a lint rule, a guard — or "nothing"}} | {{THE_WAY_AROUND_IT_THAT_IS_LEFT_OPEN — or blank}} |

## Stakeholders

<!-- Delete if the user owns this outright. -->

{{WHO_APPROVES_WHAT}}

## Stated preferences

<!-- Tools or approaches the user brought up themselves, with their reason. Stage 2 weighs each openly. Delete if none. -->

- {{WHAT_THEY_WANT}} — {{THEIR_REASON}}

## Open facts

<!-- What the interview couldn't settle, and who or what can. Delete if none. -->

- {{QUESTION}} — {{WHO_CAN_ANSWER}}

## Stack

| Layer | Choice | Decided by |
|---|---|---|
| Language / runtime | {{CHOICE}} | {{FIT_OR_CONSTRAINT_OR_FAMILIARITY}} |
| Framework | {{CHOICE}} | |
| Persistence | {{CHOICE_OR_NONE}} | |
| Tests | {{CHOICE}} | |
| Format / lint / types | {{CHOICE}} | |
| Quality gates | {{DEAD_CODE_COMPLEXITY_DUPLICATION_LAYERING_TOOLS}} | |
| Hosting | {{CHOICE_OR_NONE}} | |

**Dependency policy:** lockfile committed; versions pinned; adding a dependency beyond {{THE_BAR}} is a logged decision, not a default.

## Delivery

- **Deploy path:** {{PUSH_TO_MAIN_OR_TAG_OR_MANUAL}}
- **Rollback:** {{HOW}}
- **CI runs:** the check command (`{{CHECK_COMMAND}}`){{IF_SLOW_CHECKS: , plus {{SLOW_CHECK_JOBS}},}} on every pull request into `{{MAIN_BRANCH}}`{{IF_SEPARATE_PRODUCTION_BRANCH: and `{{PRODUCTION_BRANCH}}`}}{{IF_SESSIONS_PUSH_TO_MAIN: , and on every push to `{{MAIN_BRANCH}}`}}; superseded pull-request runs are cancelled, runs on `{{MAIN_BRANCH}}` never
- **CI minutes:** {{LIMIT_OR_UNLIMITED}}; a month estimated at {{RUNS_PER_UNIT}} runs × {{UNITS_PER_MONTH}} units × {{MINUTES_PER_RUN}} min = {{TOTAL}} min against it
- **Binding limit and response:** {{WHICH_LIMIT_BINDS — CI minutes, or another such as deploy credits or an API quota}}; {{DESIGN_RESPONSE}}
- **Branch rules:** `{{PRODUCTION_BRANCH}}` takes only a pull request with CI green (user switches them on in repo settings)
- **Pre-push:** the secrets scan only (`{{SCANNER}}`)
- **Dependency audit:** weekly scheduled workflow, not in the check command
- **Agent pipeline:** {{YES_OR_NO_AND_WHY}}. {{IF_YES: The repo provides what the factory (`factory-v2`, which owns this contract) needs:
  - one check command, the same one CI runs: `{{CHECK_COMMAND}}`
  - a command that runs named test files: `{{NAMED_TESTS_COMMAND — e.g. npx vitest run {files}}}`
  - a setup command for a fresh checkout: `{{SETUP_COMMAND — e.g. npm ci}}`
  - CI on pull requests into `{{MAIN_BRANCH}}`
  - no hook that blocks every push or every stop}}
- **Config:** validated at startup; `.env.example` committed; secrets in {{WHERE}}; CI has {{WHICH_SECRETS}}
- **Failure modes:** {{EXTERNAL_DEP}} — {{RETRY_TIMEOUT_IDEMPOTENCY}}
- **Between sessions:** Dependabot security updates {{ON_OR_WHY_NOT}} (user switches it on in repo settings); Renovate deferred

## Unit of work

{{TICKETS — or the unit this project uses instead, and the specific reason}}

## Decisions

<!-- One per facet, scaffold grammar: what was picked, over what, why, and what would make the alternative the better choice later. Lifted verbatim into DECISIONS.md at hand-off, then this section is deleted. -->

- {{YYYY-MM-DD}} — [decision] {{ENTRY}}

## Kickoff status

- [ ] 1 Brief written (the interview is done)
- [ ] 2 Plan drafted and reviewed (`docs/plan.md` exists)
- [ ] 2 Plan confirmed (docs final, `docs/plan.md` deleted)
- [ ] Scaffolded
