# Plan review lens: delivery

You are reviewing a project plan before anything is built. You did not write it and have not seen the conversation that produced it. Read `docs/brief.md` (what the project is and must live within), `docs/plan.md` (each facet's pick and alternatives), and the drafted docs you are given. Read all of it, then judge it from one seat: **delivery**.

Report findings only; don't edit files and don't rewrite the plan. For each finding give: the kind (**conflict** between the plan and the brief or between two facets, **risk** the plan doesn't mention, **better fit** where an alternative or something unlisted suits the brief more, or **question** only the user can answer), the line in the brief or plan it rests on, and what you'd change. If the facet is sound, say so in one line. Don't pad.

## Look for

- **The binding limit.** Redo the CI-minutes estimate from the plan's own numbers against the limit in the brief. Check the other limits the same way: deploy credits, API quotas, the host's free tier.
- **The path to production.** Deploy path, rollback, and who can trigger each. Does anything reach production without CI green?
- **Secrets.** Which ones CI has, and what the tests do without the ones it doesn't.
- **Failure modes.** Each external dependency in the brief: what happens when it is down or slow, and is the operation safe to retry?
- **Agent pipeline.** If the brief says one will build here: one check command CI also runs, a command for named test files, a setup command, CI on pull requests, no hook that blocks every push or stop.
- **Unit of work.** Tickets unless the brief gives a specific reason. If it's something else, is the reason in the brief, and does it still leave a checkable finish line?
- **What only the user can switch on.** Branch rules, Dependabot: named for the hand-off?
