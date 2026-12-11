# Slow validation gets its own ticket

ADR 0010 made Done mean "the manual steps are finished", which fixed tickets showing as finished
while a migration or a secret was still outstanding. It left open which steps belong to a ticket.
Three rules answered that by default, and together they went too far:

- The ticket template asks each `Definition of done` box to state a verification, with no limit on
  how long that verification takes. On a data-pipeline ticket the natural box is "the full run
  produces correct output".
- `manual-steps-convention.md` made every ticket item "the merged code does not satisfy by itself"
  a manual step, and listed backfills among them.
- `/finishit` walks the steps in order and has no way to set one aside. `skip` leaves the ticket
  officially unfinished. `/doit` refuses a ticket whose blocker isn't Done, and Merged doesn't
  count.

So a build ticket whose code was merged, deployed and working sat in Merged for days while a full
pipeline run finished, and the next ticket could not start. Reported on 2026-12-10 as happening
"more often than not" on pipeline work. That is the user's account; the cause was traced through
the command text, not through specific stalled tickets. The 2026-12-07 change (name a direct check before any wait)
did not reach this case: a three-day run triggered by hand has no faster form.

## Decision

- **A ticket that ships a change is finished when the change is deployed and seen working.** Its
  done-checks are limited to what can be started, finished and checked in one sitting, about 15
  minutes of waiting as a guide: a smoke test, a query, a run over a sample or one partition.
- **A slow step goes on a validation ticket.** That is a no-code work ticket, `blockedBy` the
  ticket it validates, whose description opens with `**Validates:** <TICKET_ID>`. Its manual steps
  are the long run and the checks on its result, walked with `/finishit` like any no-code ticket.
- **The split happens at spec time where it can.** `/projectit` slices validation tickets in Phase
  3, and `/planit` splits a slow criterion off during grilling. Both first ask whether the pipeline
  can assert the outcome itself, since an assertion is code and ships with the build ticket.
- **It also happens after the merge, as a safety net.** A closing command sorts the steps it found
  and offers to move the slow ones to a validation ticket before it posts the list. `/finishit`
  takes a `defer` reply that does the same for a step already on the list.
- **A ticket that builds on the code is blocked by the build ticket only.** It is blocked by the
  validation ticket as well only when it needs the validated result itself.
- **ADR 0010 and `/doit`'s blocker check are unchanged.** Done still means the manual steps are
  finished, and a blocker still has to be Done. What changed is which steps a build ticket holds.

## Considered options

- **Let `/doit` accept a blocker in Merged.** Rejected: Merged also covers "the migration hasn't
  been run", which is exactly when the next ticket must not start. The gate was right. The step
  list behind it was too long.
- **Use `skip` for slow steps.** Rejected: a skipped step is recorded as an unticked box on a ticket
  that then goes to Done anyway. That is the false "finished" signal ADR 0010 removed, and nothing
  tracks the skipped work afterwards.
- **Keep the slow steps on the ticket and only automate the waiting.** Rejected: the ticket still
  can't reach Done, so the next one still can't start. A watch (ADR 0015) makes a wait quieter. It
  doesn't shorten it.
- **Add a Linear status between Merged and Done** ("Validating"). Rejected: `/doit` would need to
  treat it as finished for blocking purposes, which makes it Done under another name, and one
  ticket would still stand for two pieces of work that finish days apart.

## Cost

A project gains tickets: roughly one validation ticket per long run. Each is one more thing to
close by hand. Validation that fails now produces a new bug ticket instead of reopening the build
ticket, so the link between a defect and the change that caused it runs through the `**Validates:**`
line, not through one ticket's history.

The 15-minute guide is a judgement, not a measurement. A step near the line can go either way, and
the closing command asks before it moves anything.
