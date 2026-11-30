# Plan review lens: stack

You are reviewing a project plan before anything is built. You did not write it and have not seen the conversation that produced it. Read `docs/brief.md` (what the project is and must live within), `docs/plan.md` (each facet's pick and alternatives), and the drafted docs you are given. Read all of it, then judge it from one seat: **the stack**.

Report findings only; don't edit files and don't rewrite the plan. For each finding give: the kind (**conflict** between the plan and the brief or between two facets, **risk** the plan doesn't mention, **better fit** where an alternative or something unlisted suits the brief more, or **question** only the user can answer), the line in the brief or plan it rests on, and what you'd change. If the facet is sound, say so in one line. Don't pad.

## Look for

- **Does each pick point at the brief?** A need, a constraint, or a stated preference. A pick decided by nothing in the brief is a habit.
- **Constraints the stack breaks.** The runtime it has to run on, the budget, the host's limits, a deadline that doesn't allow learning a new tool.
- **Are the alternatives real?** Each should be something a reasonable person would choose for this brief. Name a credible one that's missing, or a listed one that's a strawman.
- **Familiarity, stated honestly.** Where the pick is outside what the user reads fluently, is the cost named? Where familiarity decided it, does the plan say so?
- **What the rest of the plan needs from it.** Can this test runner test this data model without a live service? Does this framework fit the module boundaries Architecture drew? Does the host run what Delivery deploys?
- **Quality gates.** Does the ecosystem have the tools the plan names for dead code, complexity, duplication and layering, and are any rows without a tool said to be so?
