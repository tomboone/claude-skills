# `/finishit` hands read-only checks to a watch

ADR 0014 moves slow steps to a validation ticket, so they no longer hold a build ticket open. The
validation ticket still has to be walked, and its steps are mostly waiting: start a long run, then
check its result hours or days later. `/finishit` could only `stop` there. The user had to remember
to come back, re-run the check by hand, and find out then whether the run had finished or failed.

## Decision

- **`/finishit` takes a `watch` reply.** It creates a scheduled task in the Claude desktop app,
  `watch-<ticket id>`, that re-runs the checks of the ticket's remaining steps on an interval. A
  check that passes gets its box ticked in the `## Manual steps to close` comment. A check that is
  still pending is left for the next run.
- **A watch ends itself** when a check fails, when the next step needs a person, when every step is
  ticked, or when its deadline passes. It writes the result on the comment and pauses its own task.
- **Only read-only checks are watched.** A watch never runs a step's own command, never starts or
  fixes anything, and never moves a status. The check commands are copied into the task's prompt
  when the user confirms it, and the task runs those and no others. A command added to the comment
  later is not run.
- **A watched check has three outcomes**, written on the step as `Check:`, `Pass:` and `Pending:`.
  Any other output is a failure. A check that can't tell "still running" from "broke" can't be
  watched, because silence would look the same as progress.
- **The ticket comment is the status page.** `/finishit` reads the `**Watch:**` or
  `**Watch ended**` line on its next run and resumes from there.

## Considered options

- **Poll inside the session** (a background command, a monitor, `/loop`). Rejected: all of these
  end with the session, and a monitor expires after 30 minutes at most. The waits in question are
  hours to days.
- **A cloud scheduled task.** Rejected as the default: it survives a closed laptop, but it runs
  outside the user's network and can't reach a production database or a tailnet host, which is
  where these checks run.
- **Let the watch read its commands from the comment on each run.** Rejected: the comment can be
  edited after the user confirmed the watch, and an unattended task would then run a command nobody
  approved. Freezing the commands in the prompt keeps the confirmation meaningful.
- **Put every check in the pipeline as an assertion and drop the watch.** Kept as the first choice
  (ADR 0014 has `/projectit` and `/planit` ask for it), but not every check can be written as an
  assertion, and it does nothing for a pipeline that already exists.

## Cost

A watch runs only while the desktop app is open and the computer is awake. A missed run fires at
the next launch. Each run is a full agent session, so a short interval on a long run costs real
tokens, which is why the interval is tied to the run's expected length and capped at one run per 30
minutes.

Not yet exercised end to end as of 2026-12-10: whether a scheduled run is allowed to pause its own
task, and what the app's per-run notification shows. If pausing is refused, the watch says so, and
each later run stops at its first step on seeing `**Watch ended**`.
