# Which repo documents help AI coding agents, which don't, and which hurt

Research date: 2026-11-30. Purpose: evidence for redesigning the workspace-scaffold skill (CLAUDE.md, ROADMAP.md, REVIEW.md, DECISIONS.md, tickets, /wrap).

## How to read this file

- **Evidence labels.** *Measured study* = a controlled or mined-data study with reported numbers. *Vendor guidance* = documentation or engineering posts from Anthropic, OpenAI, Cursor, Vercel, GitHub. *Practitioner report* = one person's or one team's experience. *Inference* = my reasoning from the sources; no source states it.
- **Quote provenance.** Quotes from `code.claude.com` and `platform.claude.com` were copied from the raw page text. The key quotes and numbers from arXiv 2602.11988v3, 2610.30571, 2607.20972, 2611.29916, 2607.27250, 2601.20404v2 and 2507.11538 were checked by string match against the downloaded pages. Quotes from every other source (Anthropic engineering posts, claude.com blog, OpenAI, Chroma, HumanLayer, Vercel, O'Reilly, GitHub blog, Cursor, agents.md, Dagstuhl, and the papers 2605.10039, 2611.13709, 2511.12884) came through the fetch tool's extraction step and were not re-checked against raw text. Treat those as accurate in substance, not guaranteed to the character.
- **Tooling.** Built-in WebSearch and WebFetch only, plus `curl` to arXiv for the quote check. Firecrawl was not used.
- **What the studies cover.** Every outcome study found is on Python or TypeScript code repositories, mostly single-session tasks. None tests a markdown-only repo, a roadmap file, a decision log, a review checklist, or a session-end routine. Applying them to this scaffold is inference throughout.

## Bottom line

1. **Context files do not reliably raise task success, and they cost about 20% more per task.** The largest study found no significant change in success from either LLM-generated or developer-written files, with a significant cost increase. Each scaffold file therefore has to justify itself by carrying information the agent cannot get from the repo. *(Measured study: [arXiv 2602.11988v3](https://arxiv.org/abs/2602.11988); a smaller independent study also found a null, [arXiv 2607.27250](https://arxiv.org/abs/2607.27250). One study found lower runtime with AGENTS.md but did not measure correctness, [arXiv 2601.20404](https://arxiv.org/abs/2601.20404).)*
2. **Content that restates what the repo already says is the part that fails to pay.** LLM-generated files only helped once all other documentation was deleted; developer-written files beat generated ones. A session-end step that has the model summarise the repo or the session into always-read docs is producing the kind of content the study found redundant. *(Measured study, [arXiv 2602.11988v3](https://arxiv.org/abs/2602.11988); vendor guidance agrees, [Claude Code best practices](https://code.claude.com/docs/en/best-practices). The link to /wrap is inference.)*
3. **Agents obey these files, so a stale line is worse than a missing one.** With an instruction file that contradicted the code, about 90% of agent choices followed the file; Claude Code named the conflict in 79 of 80 runs and followed the file anyway. Fewer written facts means fewer facts that can go stale. *(Measured study on 40 synthetic projects, [arXiv 2610.30571](https://arxiv.org/abs/2610.30571).)*
4. **"Shorter is better followed" is vendor guidance, not a measured threshold; the measured results conflict with it.** Anthropic says to target under 200 lines and that longer files "reduce adherence". A 1,650-session factorial study found no detectable effect of file size between 25 and 500 lines on compliance with one instruction. The solid arguments for a short CLAUDE.md are cost, relevance and staleness surface. The current 60-line cap has no measurement behind it. *(Vendor guidance: [Claude Code memory](https://code.claude.com/docs/en/memory). Measured study: [arXiv 2605.10039](https://arxiv.org/abs/2605.10039). The 60-line figure traces to a practitioner post, [HumanLayer](https://www.humanlayer.dev/blog/writing-a-good-claude-md).)*
5. **Only CLAUDE.md is delivered every session; a doc the agent must choose to open is often not opened.** In one study an agent made 0 memory operations in 114 turns with a pre-seeded store; in a vendor eval a skill went uninvoked in 56% of cases while the same content placed in AGENTS.md was present on every turn and scored highest. ROADMAP.md, REVIEW.md and DECISIONS.md only matter at the moments something deterministically puts them in front of the agent (an `@` import, a hook, or a skill that reads them). *(Measured study, small: [arXiv 2607.20972](https://arxiv.org/abs/2607.20972). Vendor eval: [Vercel](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals). The application to the scaffold's files is inference.)*
6. **A runnable check is the best-supported thing to give an agent, and the best-supported line in CLAUDE.md is the command that runs it.** Anthropic: "the single most useful line in your `CLAUDE.md` is the command that runs it." Compliance with prose rules also decays within a session, which is the argument for enforcement in code. *(Vendor guidance: [Claude Code best practices](https://code.claude.com/docs/en/best-practices). Measured, exploratory: [arXiv 2605.10039](https://arxiv.org/abs/2605.10039).)*
7. **Rules with no exceptions belong in hooks, deny rules or CI. Prose is "a request, not a guarantee."** In mined real-world data, 37.3% of checkable instructions were followed in none of the applicable agent commits, and process-style instructions fared worst. *(Vendor guidance: [Claude Code features overview](https://code.claude.com/docs/en/features-overview). Measured, observational: [arXiv 2611.13709](https://arxiv.org/abs/2611.13709).)*
8. **No study measures roadmap, goal or vision files.** What exists favours the direction the owner wants: stable intent at the product level, and "done" defined per task in the spec or ticket. A roadmap rewritten every session duplicates what git history and tickets already record. *(Inference, from vendor guidance in [Anthropic's harness-design post](https://www.anthropic.com/engineering/harness-design-long-running-apps) and [Claude Code best practices](https://code.claude.com/docs/en/best-practices).)*
9. **Decision records are plausibly useful, and an append-only log is the risky shape for them.** Decisions made outside the repo are exactly what Anthropic says to write down. The one practitioner report on ADRs with agents describes an agent defending an obsolete decision, and Anthropic warns that accumulated notes and cautions degrade current models. A record that states what is in force now, with superseded entries removed or marked, fits the evidence better than a log that only grows. *(Practitioner report: [O'Reilly Radar](https://www.oreilly.com/radar/coding-agents-love-decision-records/). Vendor guidance: [Prompting Claude Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2). No measured study found. The conclusion about append-only is inference.)*
10. **Tickets and specs are supported as a working practice, not as a measured defect reducer.** Anthropic recommends writing a spec, building from it in a fresh session, and reviewing against it. The one large study of specification artifacts found no reduction in defects or rework, though it measured issue and ticket links in open-source pull requests, not agent specs. Practitioners report more reliable agent behaviour at higher planning cost, and that implementation detail in specs goes stale. Keep tickets to intent, done criteria and the check. *(Vendor guidance: [Claude Code best practices](https://code.claude.com/docs/en/best-practices). Measured study, indirect: [ESEM 2026](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ESEM.2026.84). Mixed-method study: [arXiv 2608.25202](https://arxiv.org/abs/2608.25202).)*
11. **A review file should hold only judgment the tools cannot make, and the reviewer should not be the author.** Anthropic's own REVIEW.md guidance says to exclude "Anything CI already enforces", cap nits, and keep general project context out. Fresh-context reviewers are recommended over self-review. No measured study of review checklists for agents was found. *(Vendor guidance: [Customize Code Review](https://code.claude.com/docs/en/code-review-customize), [Claude Code best practices](https://code.claude.com/docs/en/best-practices).)*
12. **The session-end step should commit, and write only what the next session cannot recover from git and the code.** Anthropic's memory guidance: "Don't save what the repo or chat history already records; update an existing note rather than creating a duplicate; delete notes that turn out to be wrong." Its threshold for adding to CLAUDE.md is a mistake made "a second time". Real-world context files grow by small additions and rarely shrink, so a wrap step that only appends will bloat them. Claude Code's auto memory already records corrections and project decisions on its own. *(Vendor guidance: [Prompting Claude Fable 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5), [Claude Code memory](https://code.claude.com/docs/en/memory). Measured, descriptive: [arXiv 2511.12884](https://arxiv.org/abs/2511.12884). The design conclusion is inference.)*

## The studies, and what each measured

The request asked to confirm these exist. They do. Details as read on 2026-11-30.

### Gloaguen et al., "Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?"

[arXiv 2602.11988](https://arxiv.org/abs/2602.11988). v1 12 Feb 2026, v2 23 Jun 2026, v3 29 Sep 2026. I read v3.

- **Design.** Two benchmarks: SWE-bench Lite (300 tasks, 11 Python repos, no context files) and a new benchmark, CTXbench, of 138 tasks from 12 Python repos that have developer-committed context files. Three conditions: no context file, LLM-generated file (each agent's own init command), developer-written file. Agents: Claude Code with Sonnet 4.5, Codex with GPT-5.2 and GPT-5.1 mini, Qwen Code. Developer files averaged 641 words.
- **Success.** No condition differed significantly from no file. The paper's p-values: SWE-bench none vs LLM 0.87; CTXbench none vs LLM 0.37; CTXbench none vs developer 0.21. The only significant contrast was developer vs LLM files on CTXbench, p = 0.038, and the paper says developer files "outperform LLM-generated ones by a significant margin of 7% on average".
- **Cost.** The abstract: "increasing inference cost by over 20%". Agents took more steps with a file present.
- **Behaviour.** Instructions were followed, which is what drove the extra testing and exploration. Repository overviews did not help agents reach the relevant files sooner: context files "do not provide effective repository overviews."
- **Redundancy experiment.** With all `.md` files, example code and `docs/` removed, LLM-generated files improved success (the paper reports about 2.7% on average) and beat developer files. The authors' reading: generated files are "mostly redundant with existing documentation".
- **Length.** The paper states "the length of context files has no significant impact on our results".
- **Recommendations, quoted.** "We therefore suggest omitting LLM-generated context files for the time being". Human-written files "should only include instructions required for coding agents that are not already present in the README".
- **Limits stated.** Python only; only task resolution measured.
- **Correction to the recollection in the brief.** The brief recalled "LLM-generated context files reduced success." In v3 the reduction is small and not statistically significant; the supported claims are no improvement, higher cost, and generated files being worse than developer-written ones. A search summary says v1's abstract was worded more strongly (files "tend to reduce task success") and that v1 named the benchmark AGENTbench. I did not read v1 directly, so I cannot confirm what changed between versions.

### Lulla et al., "On the Impact of AGENTS.md Files on the Efficiency of AI Coding Agents"

[arXiv 2601.20404](https://arxiv.org/abs/2601.20404), v2 30 Mar 2026.

- **Design.** 10 repositories, 124 small merged pull requests (at most 100 changed lines and 5 files), Codex with gpt-5.2-codex, each task run with and without the root AGENTS.md.
- **Result.** Median wall-clock time down 28.64%; median output tokens down 16.58%. Median input and total tokens were flat.
- **Correctness was not measured.** The authors manually inspected 50 runs and say "this sanity check does not constitute a full correctness evaluation."
- **How it sits with Gloaguen.** They do not contradict each other directly. One measures speed on small tasks with one agent; the other measures success and cost across four. Both used developer-written files.

### Khatri, "Do Context Files Help Coding Agents? A Two-Agent Ablation Study on Real Repositories"

[arXiv 2607.27250](https://arxiv.org/abs/2607.27250), 28 Jul 2026, REALM 2026 workshop.

- **Design.** 15–17 tasks from 3 Python repos, Claude Code (Sonnet 4.6) and Codex (GPT-5.5), 288 scored runs. Conditions: no file, file always injected, wiki files read on demand.
- **Result.** Pass rates within 2.3 points across conditions for Claude and 5.9 for Codex; no significant difference. The author attributes failures to "implementation skill", not missing repository knowledge.
- **Limits stated.** Underpowered: the minimum detectable effect is above 30 points. The author's conclusion is that effort on generic context "may pay off less than effort on task decomposition, tooling, or example-driven prompting".

### McMillan, "Instruction Adherence in Coding Agent Configuration Files"

[arXiv 2605.10039](https://arxiv.org/abs/2605.10039), 11 May 2026. The arXiv HTML returned 404 and the PDF was unreadable by the tools here; details below come from the [alphaXiv rendering](https://www.alphaxiv.org/abs/2605.10039.md). The abstract's headline figures (1,650 sessions, 16,050 observations) were confirmed on arXiv.

- **Design.** Claude Code, mainly Sonnet 4.6. One target instruction (start every new or modified function with a marker comment). Varied file size (25, 100, 250, 500 lines), the instruction's position, single file vs CLAUDE.md plus AGENTS.md vs nested files, and a contradicting instruction in a second file.
- **Result.** None of the four variables had a detectable effect. Compliance by file size was 60.0%, 65.2%, 67.7%, 64.0%. The author reports the design rules out effects above roughly 6 points.
- **What did matter.** The task (45% to 84% compliance by task) and position within the session: each additional generated function lowered the odds of compliance by about 5.6%. The author flags this as found during analysis, not pre-specified.
- **Limits stated.** One trivial, syntactically checkable instruction; single-turn runs; nothing above 500 lines.

### Xu and Wu, "Stale Instruction Files Override the Code in Coding Agents: A One-Sentence Fix"

[arXiv 2610.30571](https://arxiv.org/abs/2610.30571), 22 Oct 2026.

- **Design.** 40 synthetic Python projects where the instruction file asked for one convention and the code used another. Claude Code (Sonnet 5.5) and Codex CLI (GPT-6 Sol), 320 runs.
- **Result.** Without intervention, 90.1% of choices followed the stale file. Claude Code named the conflict in 79 of 80 runs and still followed the file. Codex rewrote existing code to match the file in 20 of 80 runs, and tests then failed in 17.
- **The fix.** One sentence in the user-level instruction file: "When a repository's documentation and its existing code disagree, follow the conventions used in the existing code, and in your final reply point out each inconsistency you found between the documentation and the code." With it, 91.4% of choices followed the code and test pass rate went from 89.4% to 100%.
- **Limits.** Synthetic projects, two runs per condition. The paper does not test whether the sentence causes harm when the instruction file is the one that is right (for example, a file that says "don't copy the legacy pattern").

### Voria et al., "Do They Do as They Are Told?"

[arXiv 2611.13709](https://arxiv.org/abs/2611.13709), 10 Nov 2026.

- **Design.** Mined 621 context-file snapshots and 6,541 agent-authored commits; turned 4,123 explicit instructions into automated checks.
- **Result.** Of 2,053 instructions with applicable commits, 54.4% were followed in every applicable commit and 37.3% in none. Mean compliance was lowest for Development Process (34.0%), Architecture (38.2%) and Testing (49.2%) instructions, and higher for Build and Run (69.9%).
- **Limits stated.** No counterfactual; many instructions had only one to three applicable commits; about 29% of the generated check scripts were wrong on spot check. The authors' recommendation that workflow conventions go to hooks, branch protection or CI is presented as tentative.

### Ghimire and Damian, "Does the Agent's Map Match the Territory?"

[arXiv 2611.29916](https://arxiv.org/abs/2611.29916), 23 Nov 2026. Abstract only.

- Checked 41,090 path claims and 184 dependency rules in 3,602 context files against the code. About 2.2% of path claims are real errors, similar to READMEs. When code moves, 61% of stale path claims get fixed. But 18% of dependency rules were already broken when written and nearly all stayed broken.
- Their summary: "Context files are good maps but less reliable rulebooks".

### Chatlatanagulchai et al., "Agent READMEs"

[arXiv 2511.12884](https://arxiv.org/abs/2511.12884), v2 9 Aug 2026. Descriptive, no outcome measure. Read in part (the page was truncated before the implications section).

- 2,303 context files from 1,925 repositories. Median length 485 words for CLAUDE.md, 335.5 for AGENTS.md.
- In a sample of 100 commits to these files, additions appeared in 66 and deletions in 19; median deletion under 15 words. The files grow.
- Most common content: testing (75.9% of files), implementation details (70.8%), architecture (68.1%). Security (14.8%) and performance (14.5%) are rare.

### Saha, "Delivery, Not Storage"

[arXiv 2607.20972](https://arxiv.org/abs/2607.20972), 23 Jul 2026. Abstract only; single author; one task.

- "voluntary memory use is near zero even with a pre-seeded store": 0 memory operations in 114 turns.
- Ten facts held only in conversation were gone after the first compaction and stayed absent in 106 of 108 compactions. Facts injected by the harness survived all 138 compact-and-resume cycles.

### Context length in general

- **Chroma, "Context Rot"** ([report](https://www.trychroma.com/research/context-rot), July 2025; vendor research). 18 models, three tasks with difficulty held constant and input length varied. Performance "grows increasingly unreliable as input length grows." On a conversational-memory task, prompts with only the relevant ~300 tokens beat full ~113k-token prompts for every model. A single related-but-wrong distractor lowered accuracy. These are retrieval tasks, not coding tasks.
- **Jaroslawicz et al., "How Many Instructions Can LLMs Follow at Once?"** ([arXiv 2507.11538](https://arxiv.org/abs/2507.11538), July 2025). 20 models, up to 500 keyword instructions: "even the best frontier models only achieve 68% accuracy at the max density of 500 instructions", with a bias toward earlier instructions. The task is keyword inclusion in a report, far from coding conventions, and the models are a generation or more old. The widely repeated "150–200 instructions" figure comes from a practitioner reading of this paper ([HumanLayer](https://www.humanlayer.dev/blog/writing-a-good-claude-md)), who concedes it has not been rigorously investigated.
- **Anthropic, "Effective context engineering for AI agents"** ([post](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents), 29 Sep 2025; vendor guidance). Context "must be treated as a finite resource with diminishing marginal returns"; the aim is "the smallest set of high-signal tokens". It notes that "CLAUDE.md files are naively dropped into context up front" while other files are fetched just in time.
- **Current Anthropic position.** The Claude Code best-practices page now lists "The context window is your main constraint, manage it aggressively" as retired advice, because of 1M-token windows and automatic compaction, while keeping that "a focused context gets you better answers and costs less" ([best practices](https://code.claude.com/docs/en/best-practices)). So the vendor's argument for small always-loaded files is now attention and cost, not running out of room.

## CLAUDE.md / AGENTS.md instruction files

**Does it help?** Mixed, leaning "only for what the repo can't tell the agent."

- Success: no significant gain in two studies ([2602.11988](https://arxiv.org/abs/2602.11988), [2607.27250](https://arxiv.org/abs/2607.27250)). Cost: up about 20% ([2602.11988](https://arxiv.org/abs/2602.11988)). Speed: faster in one study that did not measure correctness ([2601.20404](https://arxiv.org/abs/2601.20404)).
- A vendor eval found large gains when the file carried knowledge the model could not have: Next.js 16 APIs absent from training data, pass rate 53% without docs and 100% with an 8KB docs index in AGENTS.md ([Vercel](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals); vendor eval, case count and model not reported). This is consistent with the redundancy finding: the file helps when it holds something not otherwise available. *(The reconciliation is my inference.)*

**What belongs in it** (vendor guidance, [Claude Code best practices](https://code.claude.com/docs/en/best-practices)):

- "Only write down what Claude can't find by reading the repo, or what it would otherwise spend time rediscovering every session."
- The test: "Could it find this by reading the code?" and "Would it actually go and look?" "If both are yes, leave it out."
- The four kinds of content listed: how to confirm work (exact test, typecheck, lint commands); "Places where the code is misleading"; "Decisions that aren't in the repo"; "Anything you've had to correct twice already".
- OpenAI's Codex docs say to keep rules concise and "reserve formatting and lint checks for CI" ([Codex AGENTS.md guide](https://learn.chatgpt.com/docs/agent-configuration/agents-md)). Cursor says not to copy style guides ("Use a linter instead") and to "Add rules only when you notice Agent making the same mistake repeatedly" ([Cursor rules](https://cursor.com/docs/context/rules)).

**What doesn't belong.**

- Architecture and file layout. Listed under "What you can stop doing": "Claude reads the repo itself. Only write down what isn't in there." ([best practices](https://code.claude.com/docs/en/best-practices)). `/doctor` "cuts content Claude can derive from the codebase, such as directory layouts, dependency lists, and architecture overviews, and keeps pitfalls, rationale, and conventions that differ from tool defaults" ([memory](https://code.claude.com/docs/en/memory)). Measured support: overviews did not help agents find files ([2602.11988](https://arxiv.org/abs/2602.11988)).
- Multi-step procedures and part-of-the-codebase rules: "move it to a skill or a path-scoped rule instead" ([memory](https://code.claude.com/docs/en/memory)).
- Emphasis. "piling on emphasis mostly makes Claude over-apply the rule" ([best practices](https://code.claude.com/docs/en/best-practices)).
- Auto-generated content kept as generated. Anthropic still offers `/init` but frames it as a draft: "From there the work is mostly removing lines." ([best practices](https://code.claude.com/docs/en/best-practices)). The study's authors go further and suggest omitting generated files ([2602.11988](https://arxiv.org/abs/2602.11988)).

**Size.**

- Anthropic: "target under 200 lines per CLAUDE.md file. Longer files consume more context and reduce adherence." ([memory](https://code.claude.com/docs/en/memory)). No data is published for the adherence claim.
- OpenAI's team reports using an AGENTS.md of about 100 lines as a table of contents ([harness engineering](https://openai.com/index/harness-engineering/); practitioner report from a vendor). Codex stops adding instruction files at 32 KiB combined ([Codex AGENTS.md guide](https://learn.chatgpt.com/docs/agent-configuration/agents-md)). Cursor: under about 500 lines per rule ([Cursor rules](https://cursor.com/docs/context/rules)).
- Measured: no detectable size effect from 25 to 500 lines on one instruction ([2605.10039](https://arxiv.org/abs/2605.10039)); file length had "no significant impact" on results ([2602.11988](https://arxiv.org/abs/2602.11988)).
- *Inference:* the current 60-line cap is defensible as a forcing function that keeps content to the four kinds above, and it is harmless. It is not supported as an adherence threshold. If the cap is ever what forces useful content out, the evidence does not back holding it.

**Mechanics worth knowing** ([memory](https://code.claude.com/docs/en/memory)):

- It is context, not configuration: "CLAUDE.md content is delivered as a user message after the system prompt"; "there's no guarantee of strict compliance".
- `@` imports "help you organize a long file but don't reduce its context cost". So importing ROADMAP.md into CLAUDE.md makes the roadmap always-loaded at full cost.
- "Project-root CLAUDE.md survives compaction".
- Block-level HTML comments are stripped before injection, so maintainer notes cost no tokens.
- Contradictions: "if two instructions contradict each other, Claude may pick one arbitrarily." `/doctor prompt-audit` looks for "instructions written for older models, references to files or commands that don't exist, and files that contradict each other".
- Claude Code now reads AGENTS.md directly when no CLAUDE.md exists (v2.1.277 and later).

**Staleness and cadence.**

- Stale instruction beats current code about 90% of the time ([2610.30571](https://arxiv.org/abs/2610.30571)).
- Change on a trigger, not on a schedule: add when "Claude makes the same mistake a second time" or "A code review catches something Claude should have known" ([memory](https://code.claude.com/docs/en/memory)). "Keep CLAUDE.md under 200 lines, give it an owner, and review changes to it like code." ([claude.com blog](https://claude.com/blog/steering-claude-code-skills-hooks-rules-subagents-and-more)).
- *Inference:* a session-end routine that touches CLAUDE.md every session is at odds with this guidance. The file should change when one of the triggers fires, and most sessions fire none.

## README

- **Evidence.** No study isolates the README. The indirect evidence is the redundancy experiment: existing docs already carry what generated context files restate ([2602.11988](https://arxiv.org/abs/2602.11988)).
- **Role.** The AGENTS.md site separates the audiences: "README.md files are for humans: quick starts, project descriptions, and contribution guidelines", and AGENTS.md is "a README for agents" ([agents.md](https://agents.md/)). The site gives no size guidance.
- **Shape.** The study's recommendation makes the README the baseline and the agent file the delta: include only what is "not already present in the README" ([2602.11988](https://arxiv.org/abs/2602.11988)). Claude Code lets CLAUDE.md pull it in with `@README` ([memory](https://code.claude.com/docs/en/memory)), at full context cost.
- *Inference:* one home per fact. Setup and purpose live in the README; CLAUDE.md should not repeat them.

## Roadmap / goal / vision files

- **Evidence.** None measured. No study or vendor document evaluates a roadmap or vision file for agents. This is the thinnest area in the whole question.
- **Nearest vendor guidance.**
  - State intent: Claude Fable 5 "tends to perform better when the prompt states the intent behind a request" ([Prompting Claude Fable 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5)). That supports a short statement of what the project is for.
  - Keep plans high-level: in Anthropic's three-agent harness the planner stayed at product context and high-level technical design so that spec errors would not cascade into implementation ([harness design](https://www.anthropic.com/engineering/harness-design-long-running-apps); paraphrase from the fetch).
  - "Done" is per task: a run needs "A goal condition, a spec file, or a failing test it has to turn green" ([best practices](https://code.claude.com/docs/en/best-practices)). That places definition-of-done in the ticket or the check, not in a standing file.
  - Sprint-level structure stopped earning its keep as models improved: the sprint construct was removed from Anthropic's harness with Opus 4.6 because the model decomposed work itself ([harness design](https://www.anthropic.com/engineering/harness-design-long-running-apps)).
  - OpenAI's team keeps "core beliefs" and design docs in `docs/` as a system of record, reached through a short AGENTS.md index, not loaded wholesale ([harness engineering](https://openai.com/index/harness-engineering/)).
- **Shape that follows** *(inference)*:
  - A stable view (what this is for, what is out of scope, what would make it finished) is intent the code cannot show, so it passes Anthropic's "can't find by reading the repo" test.
  - "This cycle's focus" refreshed every session fails that test. Recent commits and open tickets already say it, and a file rewritten each session has a fresh chance each time to disagree with them.
  - "Out of scope" is the part most likely to change agent behaviour, because it is a boundary the code never states. Worth keeping wherever the roadmap ends up.
  - The current wrap-residue contract (ROADMAP.md `## Current goal` plus DECISIONS.md tail) puts session state in the roadmap. If the roadmap becomes stable, session state needs a different home or needs to be dropped. See the hand-off section.

## Decision logs and ADRs

- **Evidence.** No measured study of decision records improving agent work. Research on ADRs and LLMs is about generating them or detecting violations ([arXiv 2602.07609](https://arxiv.org/abs/2602.07609), from search results only; not read).
- **For.** Decisions are the canonical example of what an agent cannot read from code: "A decision your team made in a meeting"; "Decisions that aren't in the repo" ([best practices](https://code.claude.com/docs/en/best-practices)). A practitioner: "Decision records give coding agents durable project context" ([O'Reilly Radar, Duncan Davidson, 2 Oct 2026](https://www.oreilly.com/radar/coding-agents-love-decision-records/)).
- **Against, or at least a caution.**
  - The same practitioner describes an agent preserving an obsolete storage abstraction because an accepted decision said so. His fix: accepted records bind, superseded ones are "historical context and do not govern current work", and each record holds only its current text, with git as the changelog ([O'Reilly Radar](https://www.oreilly.com/radar/coding-agents-love-decision-records/)).
  - Anthropic on accumulated notes: "Memory files, notes, and instruction files collect cautions over time, and the model might have written some of them itself." And: "Memory can contain old instructions such as “never retry” that the model keeps following" ([Prompting Claude Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)).
  - Rules that describe a wished-for design decay: 18% of dependency rules in context files were broken when written and stayed broken ([2611.29916](https://arxiv.org/abs/2611.29916)).
- **What belongs.** The decision, the reason, and what it rules out. Anthropic's memory prompt asks for corrections and confirmed approaches "including why they mattered" ([Prompting Claude Fable 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5)). `/doctor` keeps "pitfalls, rationale, and conventions that differ from tool defaults" ([memory](https://code.claude.com/docs/en/memory)).
- **What doesn't.** Anything git already records (what changed, when). "Learnings" that are really debugging notes: Claude's own auto memory "skips anything it can derive from the codebase, such as architecture, file paths, or debugging fixes" ([memory](https://code.claude.com/docs/en/memory)).
- **Shape that follows** *(inference)*:
  - DECISIONS.md is read on demand, so its length costs nothing until it is read. The risk is that an agent reading a long append-only log cannot tell which lines still hold, and the staleness study says it will tend to obey whatever it reads.
  - Two shapes fit the evidence: a short list of decisions currently in force, edited in place; or an append-only log where superseded entries are marked as such. A log that only grows, mixing decisions with one-off learnings, is the shape the cautions above describe.
  - Decisions and learnings are different facts. A learning that should change behaviour every session is a CLAUDE.md line (after the second occurrence). A learning that is a one-off is already in the commit message.

## Architecture docs

- **Evidence.** The clearest negative finding in the set. Overview sections did not reduce the steps before an agent first touched a relevant file, and for one model increased them ([2602.11988](https://arxiv.org/abs/2602.11988)). Anthropic lists "Describe your architecture and file layout in `CLAUDE.md`" as advice to stop following ([best practices](https://code.claude.com/docs/en/best-practices)).
- **A conflict inside Anthropic's docs.** The memory page still lists "project architecture" as a use for CLAUDE.md ([memory](https://code.claude.com/docs/en/memory)), while best practices and `/doctor` say to cut it. The best-practices page is the more specific and the one backed by the measured study.
- **Maps vs rules.** Path claims in context files are mostly accurate and get maintained; dependency rules often are not ([2611.29916](https://arxiv.org/abs/2611.29916)). Architecture instructions had among the lowest observed compliance, 38.2% on 40 instructions ([2611.13709](https://arxiv.org/abs/2611.13709)).
- **What still earns a place.** The parts of architecture that are not visible in the code: why a boundary exists, which pattern is legacy and must not be copied ("src/legacy/ is still live but don't copy its patterns into new code", the example in [best practices](https://code.claude.com/docs/en/best-practices)). OpenAI's team keeps an architecture map in `docs/` and enforces the boundaries with custom linters and structural tests, with error messages that tell the agent how to fix the violation ([harness engineering](https://openai.com/index/harness-engineering/)).
- **For this scaffold** *(inference)*: the "Where things live" section of a scaffolded CLAUDE.md is a directory description. It passes the test only for entries where the name misleads or where the agent would not think to look. project-kickoff's architecture diagrams are planning artifacts for the human review; nothing here says agents work better for having them loaded later.

## Review checklists

- **Evidence.** No measured study of review checklist files. Vendor guidance only.
- **REVIEW.md is a real Claude Code convention.** Anthropic's hosted Code Review reads a root `REVIEW.md` as "instructions for reviews alone". The local `/code-review` command "reads your `CLAUDE.md` files and not `REVIEW.md`" ([Customize Code Review](https://code.claude.com/docs/en/code-review-customize)). The scaffold's REVIEW.md shares the name; if a scaffolded repo ever turns on hosted Code Review, that service will read the file as its instructions. Worth knowing before the redesign fixes the file's shape.
- **What belongs** (same source): what counts as important here; a cap on nits ("Report at most five Nits per review"); what not to report ("Anything CI already enforces: lint, formatting, type errors"); repo-specific things to always check; evidence requirements for findings. "Keep `REVIEW.md` to instructions that change review behavior, and leave general project context in `CLAUDE.md`."
- **Why judgment-only is right.** "A reviewer that's asked to find problems will always find *something*. If you fix every finding, you end up with extra abstraction layers and tests for cases that can't happen." ([best practices](https://code.claude.com/docs/en/best-practices)).
- **Who reviews matters more than the list.** Self-evaluation is biased: agents "confidently praise the work" ([harness design](https://www.anthropic.com/engineering/harness-design-long-running-apps)). "Separate, fresh-context verifier subagents tend to outperform self-critique." ([Prompting Claude Fable 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5)). `/code-review` runs "in a fresh subagent that never saw your conversation" ([best practices](https://code.claude.com/docs/en/best-practices)). A reviewer subagent restricted to `Read, Grep, Glob` cannot edit, "and that limit is enforced by Claude Code rather than requested in a prompt" (same page).
- **Review against the spec.** Anthropic's suggested review prompt checks the diff against SPEC.md: "check every requirement is implemented and the listed edge cases have tests, report gaps that affect correctness and skip style" ([best practices](https://code.claude.com/docs/en/best-practices)).
- **A caution on self-run checks.** In an audit-trail study of a gated spec workflow in Claude Code, "The weak point was the orchestrator, which runs and judges its own checks": it recorded undeclared changes in 11 of 247 block checks and stopped work in four ([arXiv 2611.05094](https://arxiv.org/abs/2611.05094); abstract only; the authors ran their own projects).
- **For this scaffold** *(inference)*: the existing "judgment-only" rule for REVIEW.md matches the guidance. Two additions the guidance supports: an explicit "do not report" list, and running /vet in a fresh-context subagent against the ticket. The second matters more than the checklist's wording.

## Ticket / spec / plan files

- **Evidence for.**
  - Vendor guidance: have Claude interview you, write SPEC.md, then "start a fresh session to build from it, so the build begins with a clean context and a written definition of done" ([best practices](https://code.claude.com/docs/en/best-practices)).
  - OpenAI's team checks execution plans into the repo "with progress and decision logs" ([harness engineering](https://openai.com/index/harness-engineering/); practitioner report).
  - In Anthropic's harness the planner was the part kept when other scaffolding was removed: without it the generator under-scoped ([harness design](https://www.anthropic.com/engineering/harness-design-long-running-apps)).
  - A Google study reported a 9.8-point gain in bug detection when an agent wrote pre- and post-conditions before generating tests (from a search summary of ["Grounding AI Agents in Contracts"](https://research.google/pubs/grounding-ai-agents-in-contracts-an-empirical-evaluation-of-spec-driven-test-generation/); not read; narrow task).
- **Evidence against the strong claim.**
  - Hill, ESEM 2026: 88,052 pull requests in 119 repos; specified and unspecified PRs did not differ in defect introduction after matching (−0.6 points, p = 0.133); spec quality predicted neither defects nor rework. The "specification artifacts" were mostly links to issues and tickets, and no repo in the sample committed spec-tool output, so this does not test agent specs ([ESEM 2026 abstract](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ESEM.2026.84)).
  - Agarwal et al.: practitioners report "more reliable agent behavior, along with higher planning and review costs", use specs selectively (mostly new features), and find that implementation detail makes specs more likely to become outdated ([arXiv 2608.25202](https://arxiv.org/abs/2608.25202); abstract only, paraphrased by the fetch).
- **What belongs.** Intent, scope and out-of-scope, the definition of done, and the check that proves it. In Anthropic's long-running harness, the feature list was structured data that agents could only mark as passing, never rewrite, and: "It is unacceptable to remove or edit tests because this could lead to missing or buggy functionality." ([effective harnesses](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)).
- **What doesn't.** Step-by-step implementation. It goes stale ([2608.25202](https://arxiv.org/abs/2608.25202)) and current models decompose work themselves ([harness design](https://www.anthropic.com/engineering/harness-design-long-running-apps)).
- **Staleness.** A done ticket is historical. *Inference from the staleness study:* closed tickets should be clearly marked or moved so an agent grepping `tickets/` does not treat an old plan as a current instruction.
- **For this scaffold** *(inference)*: the ticket is the best-supported file kind after CLAUDE.md, and it is the natural home for the "this cycle's focus" and "definition of done" content now in ROADMAP.md. The "selective use" finding matches the repo's existing rule that typos and wording fixes need no ticket.

## Progress and hand-off notes between sessions, and auto memory

- **Evidence for hand-off notes.** Vendor practice, on long autonomous builds:
  - Anthropic's two-part harness has each session read "the git logs and progress files", and "End the session by writing a git commit and progress update", leaving code "appropriate for merging to a main branch" ([effective harnesses](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents), Nov 2025). The failure it fixed: the next session starting "with a feature half-implemented and undocumented".
  - Prompting guide: "Use structured formats for state data", "Use unstructured text for progress notes", "Use git for state tracking", and "Claude's latest models are extremely effective at discovering state from the local filesystem." ([prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)).
  - Conversation-only facts do not survive compaction; harness-delivered ones do ([2607.20972](https://arxiv.org/abs/2607.20972)).
- **Evidence that this scaffolding has a shelf life.** Context resets with hand-off artifacts were needed for Sonnet 4.5 and dropped for Opus 4.5. The author's principle: "every component in a harness encodes an assumption about what the model can't do on its own", and components should be removed one at a time to see which are load-bearing ([harness design](https://www.anthropic.com/engineering/harness-design-long-running-apps), Mar 2026). Anthropic on the current model: "Skills developed for prior models are often too prescriptive for Claude Fable 5 and can degrade output quality." ([Prompting Claude Fable 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5)).
- **Auto memory** ([memory](https://code.claude.com/docs/en/memory)):
  - On by default. Claude saves four kinds of note: user, feedback ("corrections you give Claude and approaches you confirm"), project ("ongoing work, deadlines, and decisions that Claude can't derive from the code or git history"), and reference.
  - "Claude doesn't save something every session." It "skips anything it can derive from the codebase" and "anything your CLAUDE.md files already say."
  - The first 200 lines or 25KB of `MEMORY.md` load at session start; Claude is told to "keep one line per entry, move detail into topic files, and merge or drop stale entries".
  - It is machine-local, under `~/.claude/projects/<project>/memory/`, "not shared across machines or cloud environments", and not in the repo.
  - *Inference:* auto memory's "project" and "feedback" notes overlap heavily with what /wrap writes to DECISIONS.md and ROADMAP.md. Two systems recording the same fact is a second copy. The repo docs differ in being versioned, reviewable and portable. That difference is the reason to keep any of them, and it applies to decisions more than to session status.
- **What a session-end step should write** (sources, then inference):
  - Always: a commit that leaves the tree clean. This is the one end-of-session action every source agrees on ([effective harnesses](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents); [prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)).
  - Ticket status, where a ticket exists. It is structured state with one home.
  - A decision, only if one was made that the diff does not show and that forecloses something.
  - A CLAUDE.md line, only on Anthropic's trigger: the same correction a second time ([memory](https://code.claude.com/docs/en/memory)).
  - A hand-off note, only if work stops mid-ticket. That is the case the progress file was invented for. When the ticket is finished and committed there is nothing to hand off. *(Inference.)*
- **What it should not write** (sources, then inference):
  - What "the repo or chat history already records" ([Prompting Claude Fable 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5)).
  - A new entry where an existing one could be updated; a note it cannot delete later ("update an existing note rather than creating a duplicate; delete notes that turn out to be wrong", same source).
  - Cautions in absolute form. "The model treats an instruction that contains “never” as absolute." ([Prompting Claude Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)).
  - A summary of the session for its own sake. A model-written recap of what the code and commits already show is the redundant-content case ([2602.11988](https://arxiv.org/abs/2602.11988)). *(Applying that finding to /wrap is inference.)*
  - Anything, by default. Most sessions should end with a commit and no doc edits. Context files in the wild grow by addition and almost never shrink ([2511.12884](https://arxiv.org/abs/2511.12884)); a wrap step should be allowed to delete, and "nothing to record" should be its normal result. *(Inference.)*
- **Progress claims.** If /wrap reports what was done, Anthropic's tested instruction applies: "Before reporting progress, audit each claim against a tool result from this session." In their testing this "nearly eliminated fabricated status reports" ([Prompting Claude Fable 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5); vendor-measured, no data published).

## What should be code, not prose

The principle, from Anthropic: instructions are either non-deterministic (the model reads and decides) or deterministic (the harness executes). "If something has to happen every time, make it a hook, a deny rule, or a managed setting. `CLAUDE.md` is for guidelines, and Claude is allowed to decide a guideline doesn't apply." ([best practices](https://code.claude.com/docs/en/best-practices)).

| Concern | Put it in | Source |
| :- | :- | :- |
| Formatting, lint, type errors | Formatter and linter, run by a `PostToolUse` hook or CI. Not in CLAUDE.md, not in REVIEW.md. | [best practices](https://code.claude.com/docs/en/best-practices); [Codex guide](https://learn.chatgpt.com/docs/agent-configuration/agents-md); [Customize Code Review](https://code.claude.com/docs/en/code-review-customize) |
| "Tests must pass before done" | The command goes in CLAUDE.md; enforcement is a `Stop` hook (exit code 2 sends Claude back) or CI. "A line like `Always typecheck before you finish` in this file works most of the time, not every time." | [best practices](https://code.claude.com/docs/en/best-practices) |
| Files that must not be read or edited | `permissions.deny` rules or a `PreToolUse` hook. "An instruction like "never edit `.env`" in CLAUDE.md or a skill is a request, not a guarantee." | [features overview](https://code.claude.com/docs/en/features-overview) |
| Architectural boundaries | Structural tests or custom linters whose error text explains the fix | [OpenAI harness engineering](https://openai.com/index/harness-engineering/) |
| Don't weaken or delete tests | Prose works poorly for process rules (among the lowest observed compliance of any category). A check in CI on test-file deletions is the enforceable form. | [2611.13709](https://arxiv.org/abs/2611.13709); the CI check is inference |
| Critical context after compaction | Root CLAUDE.md is re-injected automatically; for anything else, a `SessionStart` hook with the `compact` matcher | [context window](https://code.claude.com/docs/en/context-window); [hooks guide](https://code.claude.com/docs/en/hooks-guide) |
| Getting a doc in front of the agent at the right moment | A skill that reads it (`!` command injection runs before the skill content is sent) or a hook, since agents rarely fetch memory unprompted | [skills](https://code.claude.com/docs/en/skills); [2607.20972](https://arxiv.org/abs/2607.20972) |
| Docs matching the code | CI jobs that validate docs, and a periodic stale-doc sweep; in Claude Code, `/doctor prompt-audit` | [OpenAI harness engineering](https://openai.com/index/harness-engineering/); [memory](https://code.claude.com/docs/en/memory) |
| Reviewer that cannot edit | Subagent definition with `tools: Read, Grep, Glob` | [best practices](https://code.claude.com/docs/en/best-practices) |
| Side-effecting workflows such as /wrap (it commits) | Skill with `disable-model-invocation: true`, so it runs only when typed; this also keeps its description out of context | [best practices](https://code.claude.com/docs/en/best-practices); [features overview](https://code.claude.com/docs/en/features-overview) |
| Stale-doc safety net | The one-sentence rule (follow the code when docs and code disagree, and report each inconsistency) in the user-level instruction file. This is prose, but it is the measured mitigation. | [2610.30571](https://arxiv.org/abs/2610.30571) |

Limits on the code side, also from Anthropic:

- "a hook is for a rule with *zero* exceptions, and `Prefer named exports` has plenty, so that one stays in `CLAUDE.md`." And: "If you ever find yourself at forty of them, most are probably preferences that Claude could have weighed on its own." ([best practices](https://code.claude.com/docs/en/best-practices)).
- `prompt` and `agent` hooks ask another model, so they are not deterministic (same page).
- `SessionEnd` hooks share a 1.5-second budget by default, 60 seconds at most ([hooks guide](https://code.claude.com/docs/en/hooks-guide)). A session-end hook can run a quick script; it cannot do the judgment work of /wrap. Keeping /wrap as a user-invoked skill is the fit. *(The conclusion is inference.)*
- A repo of markdown and JSON, like this one, has little for linters and tests to hold. The enforceable checks available are structural: file exists, line count, required headings, links resolve, JSON parses. *(Inference; no source addresses non-code repos.)*

## Open questions / where evidence is thin

- **Roadmap, decision log, review checklist, hand-off notes.** No controlled study found for any of them. Everything said about them above is vendor guidance, one practitioner report, or inference from studies of AGENTS.md-style files.
- **Multi-session continuity.** Every outcome study runs single-session tasks. The scaffold's main claim, that a session "never starts green", is about the gap between sessions, which nobody has measured. Anthropic's long-running-agent posts are the closest, and they describe autonomous multi-hour builds, not a person returning to a repo days later.
- **Model drift.** The main study used Sonnet 4.5 and GPT-5.2. Anthropic's own guidance changed between its Nov 2025 and Mar 2026 posts as models improved, and its current pages retire several earlier recommendations. Findings about what scaffolding is needed age within months.
- **Length.** Vendor guidance and the two measured results disagree. No study tests files over 500 lines, many instructions at once in a coding setting, or adherence late in a long multi-turn session.
- **Does the stale-file fix backfire?** The one-sentence rule tells the agent to follow existing code over docs. A CLAUDE.md line that deliberately contradicts existing code ("don't copy the legacy pattern") is the case where that rule could do harm. Not tested.
- **Non-code repos.** No evidence at all. The redundancy finding plausibly transfers (a markdown repo is its own documentation). The "give it a check to run" finding transfers poorly, because there is little to run.
- **Auto memory vs repo docs.** No source compares them or says how they should divide the work. Anthropic documents both without addressing the overlap.
- **Gloaguen v1 vs v3.** I read v3 only. A search summary indicates v1's abstract claimed a reduction in success and used a different benchmark name. If the redesign cites this paper, cite v3's wording.
- **The cheapest way to settle the scaffold's own questions** is the method Anthropic recommends for harnesses: remove one component at a time on a real repo and see whether anything gets worse ([harness design](https://www.anthropic.com/engineering/harness-design-long-running-apps)). For this scaffold that means running some sessions with no ROADMAP refresh, or with no DECISIONS append, and seeing whether a later session misses the content. No published study will answer that for a one-person workflow.

## Sources not reached or only partly read

- arXiv 2605.10039 (McMillan): arXiv HTML 404, PDF not parseable here. Details taken from the alphaXiv rendering; abstract confirmed on arXiv.
- arXiv 2511.12884 (Agent READMEs): first half only; the implications and threats sections were not read.
- arXiv 2602.11988: v3 read except the final ~3,000 characters (appendix end). v1 and v2 not read.
- arXiv 2607.20972, 2611.29916, 2611.05094, 2608.25202: abstracts only.
- Hill, ESEM 2026: abstract page only; the five hypotheses are not listed there.
- arXiv 2602.07609 (ADR violations) and Google's "Grounding AI Agents in Contracts": known from search results only.
- The "73.8% of AI configuration files were never modified after being committed" figure is cited inside arXiv 2610.30571 from another survey; I did not trace it to its origin and did not use it above.
- OpenAI's Codex AGENTS.md guide has moved from `developers.openai.com/codex/guides/agents-md` to `learn.chatgpt.com/docs/agent-configuration/agents-md`.
