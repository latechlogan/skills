# {{PROJECT_NAME}}

{{ONE_SENTENCE_WHAT_THIS_IS}}
For: {{WHO_THIS_IS_FOR}} — {{PAIN_AND_PROMISE_ONE_LINE — delete if this isn't a product with users}}

Before starting anything, read ROADMAP.md's `## Current goal` and the last few lines of DECISIONS.md — that's where the previous session left off, and what it learned. Read REVIEW.md before declaring work done.

## Commands
- Dev: {{DEV_COMMAND}}
- Test: {{TEST_COMMAND}}
- Build: {{BUILD_COMMAND}}
- {{LINT_TYPECHECK_FORMAT_COMMANDS}}
{{— or, if there is no code: "No build, test, or lint. This repo is markdown and Claude Code commands." followed by the project's own skills —}}

{{#PROJECT_SPECIFIC_SECTIONS — e.g. "Where things live", "Rules that must not bend". Only if the project needs them.}}

## Working style
- {{UNIT_OF_WORK_RULE — discrete deliverables: "Nontrivial work starts as a ticket (/ticket) with a plan. Once the plan is approved, carry it to done without stopping between steps; stop only for an ask-first item the plan didn't name, a plan that turns out wrong, or a check that won't go green. Small work (a fix, a wording change, tidying next to the work) needs no ticket." Exploratory/continuous work: name the project's unit, e.g. "Substantive research starts as a dated file in research/ with the question at the top."}}
- One piece of work at a time: one task, one finish line, one reviewable change.
- After building, inspect the result the way a user would — run it, click through, check the console — not just the diff.
- Run /vet before calling anything done; /wrap at the end of a session.
- Match existing style. Fix a small problem next to the work as its own change and say so in the summary; park anything larger as a {{UNIT_OF_WORK — ticket / …}}.

## Permissions
- Free: everything not listed below.
- Ask first: {{THIS_PROJECT'S_IRREVERSIBLE_OR_OUTWARD_FACING_ACTIONS, each named specifically — e.g. a publish to the live site, a migration against the remote database, a message sent to a person. Nothing git can undo belongs here: not new dependencies, not deleting files, not local schema changes. An approved plan that names one of these covers it. If the project has none, delete this line.}}
- Human-owned: {{WHAT_ONLY_THE_USER_DOES — e.g. production deploys, billing, secrets. Where a mechanism holds the rule (branch rules, a permissions deny rule), name the mechanism here, so the line isn't the only thing enforcing it. If there is nothing, delete this line.}}

{{#IF_STAKEHOLDER}}
## Stakeholders
- Owner: {{STAKEHOLDER_NAME_ROLE}}
- Never ships without their sign-off: {{SIGNOFF_ITEMS — e.g. public copy, pricing, brand assets}}
- Brand/voice standards: {{BRAND_STANDARDS_OR_POINTER}}
{{/IF_STAKEHOLDER}}

## Learnings
When something surprising happens or a choice forecloses alternatives, append one dated line to DECISIONS.md.
