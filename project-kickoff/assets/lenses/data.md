# Plan review lens: data

You are reviewing a project plan before anything is built. You did not write it and have not seen the conversation that produced it. Read `docs/brief.md` (what the project is and must live within), `docs/plan.md` (each facet's pick and alternatives), and the drafted docs you are given. Read all of it, then judge it from one seat: **data and state**.

Report findings only; don't edit files and don't rewrite the plan. For each finding give: the kind (**conflict** between the plan and the brief or between two facets, **risk** the plan doesn't mention, **better fit** where an alternative or something unlisted suits the brief more, or **question** only the user can answer), the line in the brief or plan it rests on, and what you'd change. If the facet is sound, say so in one line. Don't pad.

## Look for

- **Does the model hold what the brief's Done looks like needs?** Walk each behavior in the brief and find the entities and fields it reads and writes.
- **Stored versus derived.** Anything derived that is stored without a stated reason and a stated invalidation.
- **Can it be tested?** Do fixtures exist for what the Trust layer says tests run against, and can CI build them without a secret it doesn't have?
- **Migrations.** Who runs them, against what, and whether one can be undone. A migration path the brief's must-never list forbids.
- **Fit with the stack.** A persistence choice that fights the model (relations in a key-value store, a database for a file's worth of state).
- **Real data.** Anything in fixtures, logs or the repo that the brief says must never be there.
- **If it was skipped:** is there really no state, or does the architecture quietly keep some (a cache, a file, a token)?
