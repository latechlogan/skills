# Roadmap

Last updated: 2026-12-10 <!-- /wrap refreshes this; if this date is more than ~2 weeks old, treat the goal as suspect and ask before optimizing for it -->

## Current goal
One repo holds all of Logan's skills, and adding a skill is a new folder plus a symlink, nothing more. Consolidation landed 2026-11-04. workspace-scaffold and project-kickoff came in with full history, and the symlinks point here. The next skill is the first one to start in this repo, and it's the test of whether "new folder plus symlink" is really all it takes. workspace-scaffold's shape stays stable: the core files, their sections and the line grammar change for defects only, when Logan decides by looking at repos. The shape changed once on 2026-11-26 by that route (ticket 019: the `approved:` ticket field), after purser and factory-v2 showed the need. factory-v2 was abandoned on 2026-12-09; the field stays for what it records, that a plan was approved (ticket 027). The wording its templates install is a separate thing and changed on 2026-11-30 (ticket 022): a session now stops only for what git can't undo or what reaches outside the machine. A stale date on this file means "check that's still true," not "find work."

## This cycle's focus
0. **The first kickoff after ticket 023** is the real test of that ticket and of 018 and 019 before it. 023 rebuilt project-kickoff as an interview and then one reviewed plan. The plan stage was dry-run once on a brief cut from purser's; the interview has never been run. Watch what the five plan reviewers cost and which of them only repeat the others. Since 027 it also tests that nothing plans for an agent pipeline and that the spec-reviewer only advises. Expect a follow-up ticket.
1. **Ticket 022's update tickets.** rm-weekly's is done (2026-11-30). The other twelve are open and uncommitted in their repos, one each. Run purser's and one Webflow child's next (code, and a repo where editing is publishing). If Logan finds a wording problem in an outcome, fix it in the tickets that haven't run; each holds its full wording, and the script that wrote them was temporary. 022 closes after a week of work shows whether sessions stop less.
2. **Purser's own update** is purser's ticket 027 (written 2026-12-10, waiting on Logan's approval). It removes the factory's leftovers, rebuilds purser's `/ticket` in two halves and adds 025's `/wrap` sentence. Its plan first asks whether purser's ticket 020 runs before it, since both edit the same CLAUDE.md lines. The other repos got 025 and 026 as trinity-websites #58, ats-sync #2 and knock #2; ff-weekly is skipped (season ending).
3. **What 024's cold read left.** 024 fixed the contradictions 023's dry run found. Its cold read found more in older text, listed in its outcome. Take them up with whatever the first kickoff turns up, not before.
4. **The next skill.** Logan has one in mind. Start it as `<name>/` with a ticket, symlink it, and log anything the repo's shape made awkward.
5. **workspace-scaffold ticket 005** closes on the next greenfield ops-repo scaffold.
6. **workspace-scaffold ticket 008** stays deferred until a third non-standalone workspace exists.

Done items from before the consolidation (the hook and opening line rollout, the cross-workspace toolkit in `~/notes`, ticket 015) are in DECISIONS.md and git history.

## Explicitly out of scope
- A plugin marketplace (`.claude-plugin/marketplace.json`) or any packaging or release layer. Add one only when someone other than Logan needs to install these skills.
- Shared code or files between skill folders. Each folder stands alone.
- Multi-user or team features. These are solo-developer skills.
- For workspace-scaffold specifically:
  - Routines and scheduled agents as part of the shape. Suggested only when a project has real inputs.
  - Tiers, project-type templates, or any per-project-type fork of the shape.
  - The skill editing its own templates, or collecting findings from the repos it scaffolds.
  - Propagating behavior between workspaces: skill bodies, hooks, ticket conventions. A project that wants another project's behavior copies it deliberately.
  - Improvements to the shape. The shape changes for defects only: shipped instructions that contradict reality or leave a session improvising. Default wording in the templates changes when Logan decides it should (ticket 022).
  - A standing "take initiative" instruction in the shape. Initiative is a mode a repo invokes (a `/next` skill, a routine), per project.

## Definition of done for this cycle
The next skill exists as a folder here, is symlinked and loading in sessions, and went through /ticket → /vet → /wrap without a change to this repo's workspace files beyond its own entries.
