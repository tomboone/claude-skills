# A ticket can name its base branch

Some projects merge a milestone's tickets into a milestone branch, not the default branch, because merging to the default branch deploys. The milestone then reaches the default branch as one PR. On backlotter's Rule Verdicts M1 (NEU-2942, 2026-12-10), the milestone branch was recorded on each work ticket. But `/implementit` and `/shipit` never read the ticket for a base: without `--base` they went from `loop_base:` to the checked-out branch, then `release/*`, then the default branch. A session that had been `/clear`ed and ran `/doit NEU-2947` would branch from `main` and open its PR against `main`, so its merge would deploy. That is the result the milestone branch exists to prevent.

The rule now:

- A ticket can carry a ``**Base branch:** `<branch>` `` line in its own description. It may sit inside a callout. `/implementit` (Step 4) and `/shipit` (Step 5) use it after `--base` and before `loop_base:`.
- Only the ticket's own description counts, not its parent's or its project's. Each work ticket carries the line, so what a ticket targets is visible on the ticket.
- If origin has no branch by that name, the run stops: `/implementit` emits `STATUS: FAILED`. It never falls back to the default branch, since a fallback is exactly the deploying merge the line was written to prevent.
- `/mergeit` needs no change. It reads the base from the PR and squash-merges into any base other than the default branch.

## Considered options

- **Pass `--base` by hand on every `/doit`.** Rejected: it depends on the person remembering, after every `/clear`, a flag nothing reminds them of. Forgetting it once deploys a half-finished milestone.
- **Set `loop_base:` in the repo's `CLAUDE.md`.** Rejected: it is repo-wide and committed. Every ticket would target the milestone branch, including fixes outside the milestone, and the line would have to be added and removed around each milestone.
- **Name milestone branches `release/*`, so that `/shipit`'s release-branch discovery finds them.** Rejected: `/implementit` doesn't run that discovery, and two open milestones would be picked by version sort, which means nothing for milestone names.
- **Read the line from the parent Story.** Rejected: not every ticket has a Story parent, and the base would then be invisible on the ticket being worked.
