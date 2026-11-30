# /tickets

One file per ticket, created by /ticket. Naming: `NNN-short-slug.md`. The approved plan lives in the ticket under `## Plan`.

A ticket here is a change to any skill in this repo: a `SKILL.md`, a template or reference it loads, or a project skill. Numbers are one sequence across all skills; name the skill in the title. Wording fixes don't need one.

## Status

**This list is closed — these six are the only values.** The commit that finishes a ticket's work sets its status.

| status | means | still needs attention? |
| --- | --- | --- |
| `open` | not started | yes |
| `in-progress` | started, not finished | yes |
| `blocked` | can't proceed — someone else owes something | yes, chase the blocker |
| `deferred` | could proceed, deliberately not now | no |
| `done` | finished | no, permanently |
| `dropped` | abandoned, won't be done | no, permanently |

`blocked` and `deferred` both mean "not now," but only `blocked` has a person to chase. Keep them apart.

**Need a seventh word? Don't add it here.** factory-v2 and other workspaces read `status` without knowing this repo, so a new word is a change to the factory's contract (`~/repos/factory-v2/docs/design.md`) and starts as a ticket there.
