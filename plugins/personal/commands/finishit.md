---
name: finishit
description: Walk through a Linear ticket's remaining manual steps one at a time — exact commands, waiting for your confirmation or pasted output before each next step
argument-hint: "{TICKET_ID}"
---

**CRITICAL: Follow every step in order. Present one manual step per response, never several.**

This is the step-by-step walkthrough for what's left to close a ticket after its code has merged
(or, for a no-code ticket, instead of code): deploys, migrations, secrets, external-service setup,
executing a delivered runbook. The rules for *finding* the steps and *writing* each one live in
`plugins/personal/manual-steps-convention.md`. This command is the part where the user carries
them out, one at a time, with Claude checking each result before moving on.

Two replies keep a slow step from holding the ticket open: `defer` moves it to a validation
ticket, and `watch` hands its check to a scheduled task. Both follow the convention's "Slow steps
get their own ticket" and "Handing checks to a watch" sections.

It runs two ways:

- **Inline**, when `/doit`, `/mergeit` or `/implementit` asked "now or later" and the user picked
  now. The step list and the Linear comment's ID are already in context. Skip Step 0 and don't
  re-fetch anything.
- **On its own**, as `/finishit {TICKET_ID}` in a fresh session. It resolves everything from the
  ticket ID, and it resumes where an earlier walkthrough stopped.

**All GitHub operations go through the `gh` CLI** — never a GitHub MCP server. See
`plugins/personal/github-cli-convention.md`.

## Step 0 — Load the step list (skip when running inline)

1. Fetch `{TICKET_ID}` via the Linear MCP. If it doesn't resolve, stop, say so, and emit
   `STATUS: BLOCKED` as the very last line. If it is already in a completed (Done) state, say so
   and emit `STATUS: FINISHED`. The user has already judged the ticket finished.
2. Read its comments (`list_comments`) and take the **most recent** one headed
   `## Manual steps to close {TICKET_ID}`. Its checklist is the step list. Ticked lines are done,
   and lines carrying a skip note were skipped. A ticked line with a `moved to` note went to a
   validation ticket. A line with a `check failed` note is where a watch stopped, so start there.
   Note any `**Watch:**` or `**Watch ended**` line under the heading. Keep the comment's ID for
   updates.
3. **No such comment** (it predates this command, or the closing run never got that far): build
   the list yourself, following the convention's "Find the steps" and "Slow steps get their own
   ticket" sections. For the diff, find the
   ticket's PR with `gh pr list --state all --search "{TICKET_ID}" --json number,state,headRefName,title,url`
   and read it with `gh pr diff <number>`. If that PR is still open, step 1 is getting it reviewed
   and merged. Then post the comment exactly as the convention specifies.
4. **Nothing left but Done**: say so in one line, give the Done step (Step 4), and emit
   `STATUS: FINISHED`.

## Step 1 — Show where things stand (once)

Print the checklist in one compact block, marking done steps `✓` and skipped ones `–`, then say
which step you're starting at, e.g. `Starting at step 3 of 5 — steps 1–2 were verified on an
earlier run.` If the user wants a done step redone, they can say so. Then go straight to Step 2 in
the same response. Don't ask whether to begin; choosing "now", or typing the command, was the
answer to that.

**If a watch is recorded on the comment**, say so before anything else:

- `**Watch:**` — it is still running. Give its task ID, interval and deadline, and the step it is
  on. Then ask, with `AskUserQuestion`, whether to leave it running (end with Step 5) or to take
  that step by hand now. If the user verifies a watched step by hand, the watch finds its box
  ticked on its next run and carries on from the step after.
- `**Watch ended**` — give its result. `all steps verified` goes to Step 4. `step N failed`,
  `waiting on you at step N` and `still pending at the deadline` all resume at step N.

## Step 2 — Present one step

Give **one** step, written per the convention's "Write each step so it can be followed without
guessing":

```
### Step 3 of 5 — Run migration 0042_add_widgets
Why:    the new widgets table doesn't exist in production until this runs.
Where:  Deployed — production (fly), via `fly ssh console -a acme-api`
```

followed by the fenced command block, then `Expect:` and what success looks like.

- **Re-ground the step now.** Re-read the source the step comes from: the runbook section, the
  `Makefile` target, the deploy config. Don't copy the comment's text forward unchecked. The
  comment may have been written at the end of a long run, or before something changed.
- **Fill in what earlier steps revealed.** If an earlier step printed a revision ID, hostname,
  instance name or URL, put the real value in this step's command. Never leave a `<PLACEHOLDER>`
  for something already in the conversation. If a value the command needs can only come from a
  command the user hasn't run yet, make that command its own step first.
- **Secrets stay out of the chat.** Write the command so the secret is read from a prompt or stdin.
  Never ask the user to paste a secret.

**When the step is slow** (the convention's "Slow steps get their own ticket"), say so in one
line before the step, e.g. `This one outlasts the session: the full backfill runs about two
days.` Then offer `defer` and, where it applies, `watch` ahead of the other replies. On a ticket
that carries a `**Validates:**` line, don't offer `defer`. The slow steps are that ticket's job.

End the response with one short line saying what you need back. Then **stop and wait**:

- **A command step:** "Run it and paste the output." When the command runs on this machine and
  exits on its own, add: "In Claude Code you can type `! <command>` instead, so the output lands
  here directly." Don't suggest `!` for interactive sessions (an `ssh` or `fly ssh console` shell,
  a database console). The user runs those in their own terminal and pastes the result.
- **A local, non-destructive command:** also offer "or say **run it** and I'll run it here".
- **A UI step:** "Say **done** once it's saved, and tell me what <the check> shows."
- **A slow step, on a ticket that ships a change:** "**defer** to move this step to a validation
  ticket, so {TICKET_ID} can close without it."
- **A watchable step whose run is still going:** "**watch** and I'll set up a scheduled task that
  re-runs this check and ticks the box when it passes."
- **Always:** "**skip** to skip this step, **stop** to pause and resume later."

Don't present the next step in the same response, however trivial it looks. Seeing each result
before the next step is the point of the walkthrough.

## Step 3 — Check the result, then move on

When the user replies:

- **Output matches what was expected:** tick the step's box in the Linear comment (`save_comment`
  with the comment's ID, `- [ ] 3.` → `- [x] 3.`). Confirm in one line, then present the next step
  (Step 2) in the same response.
- **"run it":** run the command yourself, only if it is local and non-destructive. Show the output
  and judge it the same way. For anything deployed or hard to reverse, run it only if the user asks
  for that specific step, and confirm the exact command and target before you do.
- **"done" with nothing to check against:** if the step's check is a read-only command you can
  run locally, run it. Otherwise give the check command and ask for its output. Don't tick a step
  on a bare "done" when it has an observable check. For a UI step, the user describing what they
  see counts as the check.
- **Output doesn't match, or the command failed:** don't move on. Say exactly what in the output
  differs from what was expected and the most likely cause, then give one diagnostic or fix command
  and wait for its result, same as a step. Steps that depend on this one wait until it's resolved.
  If it can't be resolved in this session, pause (Step 5) and say what's blocking it.
- **The output reveals more work** (a second pending migration, a config key the diff didn't
  show): add it as a new step at the right point in the list. Update the comment's checklist and
  add its `###` section, and say you did.
- **Pasted output contains a secret** (token, key, password, connection string with credentials):
  don't repeat it, and never write it into the comment. Point it out. If it's a production
  credential, suggest rotating it, since it is now in the conversation transcript.
- **"skip":** append `(skipped <YYYY-MM-DD>: <reason, if given>)` to that line in the comment,
  leaving the box unticked. If a later step depends on the skipped one, say which, then continue.
- **"defer":** move the step to a validation ticket, along with every later step that depends on
  it. Say in one line which steps are going. Find or create the ticket as the convention's "Slow
  steps get their own ticket" section defines. This reply is the user's answer to its question, so
  don't ask it again. Put the moved steps in full in that ticket's
  `## Manual steps to close <ID>` comment. Then, on this ticket's comment, tick each moved line
  and append `— moved to <ID> (<YYYY-MM-DD>), not verified here`. Give the new ticket's URL and
  carry on with the next step that is left. Refuse on a ticket with a `**Validates:**` line, and
  offer `watch` or `stop` in its place.
- **"watch":** only for a watchable step, as the convention's "Handing checks to a watch" section
  defines one. If the step isn't watchable, say which condition fails and offer `stop`.
  Otherwise:
  1. Collect this step and every later step that is watchable, stopping at the first that isn't.
     Those are the checks the watch will run.
  2. Confirm with `AskUserQuestion`, showing the check commands and where each runs, the interval,
     the deadline and what the watch writes to the ticket. Don't create anything before the user
     says yes.
  3. Create the task with the convention's prompt, every `{…}` filled in. Don't set a model.
  4. Add the `**Watch:**` line to the comment.
  5. Tell the user the three things the convention lists, then go to Step 5. The watch is now
     what the ticket is waiting on.

  If the output the user pasted already matches `Pass:`, no watch is needed. Tick the step and
  move on.
- **"stop":** go to Step 5.

## Step 4 — Finish

When every step is ticked or skipped, update the comment. Add
`**All steps verified <YYYY-MM-DD>.**` under its heading, or
`**Steps verified <YYYY-MM-DD>; skipped: 2, 4.**` when any were skipped. When steps were moved,
say where: `**Steps verified <YYYY-MM-DD>; moved to NEU-124: 3, 4.**` If a watch already wrote the
line, leave it. Then give the last step:

> **Last step — move {TICKET_ID} to Done** in Linear (`<ticket URL>`), once every step above is
> verified.

If anything was skipped, say plainly that the ticket isn't finished until those steps are dealt
with. Whether to move it anyway is the user's call. A moved step is different: it belongs to the
validation ticket now, and this ticket is finished without it. Name that ticket and say
`/finishit <ID>` picks its steps up once {TICKET_ID} is Done. **Never move the status yourself,
and never offer to** (ADR 0010).

Then, as the **very last line of your response**, emit `STATUS: FINISHED`.

## Step 5 — Pause

The comment's ticks are already current, because each was written as its step was verified. Say
where things stand and how to resume:

```
Paused at step 3 of 5 (run migration 0042_add_widgets).
Resume with: /finishit {TICKET_ID}  — it picks up from step 3.
```

If a failed step is the reason for pausing, say in one line what has to be true before resuming.
If a watch is running, say what it is waiting for and when it gives up:

```
Paused at step 2 of 3 (full backfill finished) — watch-neu-124 re-runs the check every 4h
until 2026-12-14 09:00 and ticks the box when it passes.
Resume with: /finishit NEU-124  — when the watch reports, or sooner to take over.
```

Then, as the **very last line of your response**, emit `STATUS: PAUSED`.

## Token discipline

- One step per response keeps each turn small. Don't reprint the whole checklist after Step 1. The
  `Step N of M` header is enough to show progress.
- Re-read only the source section for the step at hand, not the whole runbook every turn.
- Never re-fetch the ticket or the comment mid-walkthrough. Keep the comment ID and update it
  in place.
