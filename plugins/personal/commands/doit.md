---
name: doit
description: Take one unblocked Linear ticket from planned to merged — implement → ship → merge — in a single interactive session
argument-hint: "{TICKET_ID} [--base <branch>] [--no-merge]"
---

**CRITICAL: Follow every step in order. Do not skip or reorder steps. Do not jump ahead to
implementation.**

This runs the `implementit → shipit → mergeit` state machine inline, in one Claude Code session, on
one ticket. Run it, let it finish, `/clear` (or `/compact`), then run it again on the next ticket. See `docs/adr/0007-doit-is-the-attended-single-ticket-pipeline.md`.

**Execute the phases in this session.** Do not spawn sub-agents for them, do not shell out to
`claude -p`, and do not re-launch the pipeline any other way. Running all three phases in one context
is the entire point: phase 2 and phase 3 reuse state phase 1 already resolved (branch name, base,
spec, diff), which is what makes this cheaper than three cold-started headless runs.

Invoke each phase with the **Skill tool** — `Skill({skill: "implementit"})` and so on. A
command loaded that way is injected into *this* conversation and runs inline, in this context, with
everything the earlier phases resolved still visible; it does not start a sub-agent. That is what
makes the warm-context saving real rather than aspirational. The **Overrides** in each phase below
take precedence over anything the loaded command says about stopping or handing off.

## Step 0 — Preflight: confirm the ticket is workable

Fetch `{TICKET_ID}` via the Linear MCP. Then:

1. **Ticket exists.** If it doesn't resolve, stop and say so. Emit `STATUS: BLOCKED`.
2. **Blockers are done.** Check the ticket's `blockedBy` relations. If any blocking issue is not in a
   `Done`/completed state, stop — do **not** start implementing. Name each unfinished blocker (ID,
   title, current status) and emit `STATUS: BLOCKED` as the very last line.

   **If the user tells you to proceed past the blocker anyway**, continue, but run as if
   `--no-merge` was passed, whether or not it was. A PR built ahead of its blocker must not land
   before the blocker does, so the merge stays with the user. Name the bypassed blocker in the
   one-liner below (`merging: off — blocker <ID> bypassed`). Everything downstream then follows the
   `--no-merge` path: Step 2 skips phase 3, Step 4 closes the run as `--no-merge`, and the sentinel
   is `STATUS: READY_FOR_REVIEW`.

Say in one line what you're about to do (ticket ID, title, and whether merging is in scope), then go
straight into phase 1 — no confirmation gate.

## Step 1 — Phase 1: implement

Invoke `implementit` via the Skill tool for `{TICKET_ID}`, threading `--base <branch>`
through if `/doit` was invoked with it.

**Overrides.**
- Its closing instruction to "tell the user to clear context and run `/shipit`" does **not**
  apply — you are the thing that runs `/shipit`, immediately, in this same context.
- Its "Do not invoke `/shipit`" line is likewise overridden here. It exists to keep
  `implementit` single-purpose when run standalone; `/doit` is the composed pipeline.
- Everything else stands unchanged — in particular the pre-ship `/code-review` pass and its
  severity scoping (ADR 0006) are **mandatory** and must not be skipped or trimmed for speed.

**Outcomes.**
- Emitted `STATUS: NO_CODE` → the ticket needs no repository change. Skip phases 2 and 3 (there is
  nothing to ship or merge) and go straight to Step 4. There, the manual steps are the whole
  deliverable.
- Emitted `STATUS: NO_PLAN` → stop the whole run. Report which sources were checked, tell the user to
  run `/planit {TICKET_ID}`, and emit `STATUS: NO_PLAN` as your very last line.
- Did not reach `STATUS: IMPLEMENTED` for any other reason (error, ambiguity, stopped early) → stop.
  Report what happened and emit `STATUS: FAILED`.
- Reached `STATUS: IMPLEMENTED` → continue to phase 2. **Do not** echo the phase's `STATUS:` sentinel
  as a standalone final line of its own; only the run-level sentinel in Step 4 is emitted.

Carry forward, without re-deriving them later: the **branch name**, the resolved **base**, and which
**spec/plan** files were used.

## Step 2 — Phase 2: ship

Invoke `shipit` via the Skill tool for `{TICKET_ID}`, threading the same `--base <branch>`
if it was supplied.

**Overrides.**
- Its Step 1 guard rails (not on main, branch name contains the ticket ID) are already satisfied by
  phase 1, which just created that branch. Confirm from context in one line; don't re-interrogate git
  for it.
- Its Step 5 base resolution is already answered — reuse the base carried forward from phase 1.
  Only run the `release/*` discovery in Step 5 if phase 1 somehow left the base unresolved.
- Its closing "tell the user to clear context and run `/mergeit`" does **not** apply.
- Do **not** run `/reviewit` — the post-ship review remains manual and opt-in (ADR 0005).
  If a PR warrants it, the user runs it by hand after this command finishes.

**Outcomes.**
- No PR created → stop, report why, emit `STATUS: FAILED`.
- PR created → capture the **PR number**, **PR URL**, and **base branch**, and continue. If
  `--no-merge` was passed, skip phase 3 and go to Step 4.

## Step 3 — Phase 3: merge

Invoke `mergeit` via the Skill tool for `{TICKET_ID}`.

**Overrides.**
- Its Step 1 PR resolution is already answered — use the PR number and base captured in phase 2.
  Do not re-resolve them through `pr-resolution-convention.md`.
- Its Step 2 review-verdict check still applies as written: an explicit "Needs changes" verdict
  blocks; a missing `## Code Review` comment does not.
- Its CI handling (Steps 3a–3c) applies **in full, unchanged**. Do not shorten the waits and do not
  merge past an unregistered or failing check. CI is the merge gate.
- Its Step 6 close-out (manual-steps list, comment, "now or later") is deferred to this command's
  Step 4, so it happens once.

**Outcomes.**
- `STATUS: MERGE_BLOCKED` → stop. Report the blocking reason (failed check + log URL, no check
  registered, or a "Needs changes" verdict) and emit `STATUS: MERGE_BLOCKED` as your very last line.
  The branch and PR are left intact for the user to pick up.
- Merged → continue to Step 4.

## Step 4 — Report

Print one compact block — no phase-by-phase retelling, the user watched it happen:

```
{TICKET_ID} — <ticket title>
Branch:  <branch name>  (base: <base>)            # omit for a no-code ticket
PR:      <PR URL>  (<merged | open>)              # "none — no-code ticket" when NO_CODE
Merge:   <commit sha>, <squash|merge> into <base>   # omit when not merged
Next:    the manual steps below, then /clear and /doit <next ticket>
```

If the pre-ship review left any judgement-call smells unfixed (ADR 0006), list them here in one
line each — this is the one place the user sees them, since the PR is already merged.

**Then close the run** as `plugins/personal/manual-steps-convention.md` → "Closing a run" defines,
whenever the run ended **merged**, **PR open (`--no-merge`)**, or **no-code**. This is mandatory,
not a courtesy. It is how the user learns what still stands between this run and a finished
ticket, without having to ask. In short: find the steps, move the slow ones (a full backfill, a
soak, a full-scale check) to a validation ticket, post the rest to the ticket as a checklist
comment, show a one-line-per-step outline, and ask whether to work through them now. Build the
list from the ticket, the spec and the diff already in context. Don't re-fetch what earlier phases
read.
- **Merged:** everything the merged code does not do by itself — deploy (if merging doesn't deploy),
  migrations, config and secrets, external-service setup, executing any runbook or script the ticket
  delivered, one step per runbook step.
- **`--no-merge`:** getting the PR reviewed and merged comes first (PR URL, then `/mergeit {TICKET_ID}`),
  then everything that will remain after it merges. Don't ask "now or later". Point at
  `/finishit {TICKET_ID}` for after the merge.
- **No-code:** the ticket's entire implementation, as steps that can be followed start to finish.
  A validation ticket (its description carries a `**Validates:**` line) is the usual case, and its
  slow steps stay on it.

On **now**, invoke `finishit` via the Skill tool. It runs inline in this context, like the three
phases did.

**Overrides for `finishit`.**
- Its Step 0 is already answered: the step list and the comment's ID are in context. Don't
  re-fetch the ticket, its comments, or the diff.
- Its `STATUS:` sentinel (`FINISHED` / `PAUSED`) ends the response in place of the run-level one
  below. The report block above already records whether the run merged.

Say `No other steps — <why>` only when the evidence shows nothing else is left. In that case
there is no comment and no question. Either way the closing section ends with the user moving the
ticket to Done, since the merge only takes it to **Merged**. Skip all of this for runs that stopped
as `BLOCKED`, `NO_PLAN`, `MERGE_BLOCKED` or `FAILED`. Their report already says what to do next.

Do not touch the Linear ticket's status. The GitHub↔Linear connector moves it as far as **Merged**, and **Done** is the user's to set once the manual steps are finished (the walkthrough's last step tells them to).

Unless `finishit` took over, emit exactly one run-level sentinel as the **very last line of your
response**:

| Situation | Sentinel |
|---|---|
| Merged | `STATUS: MERGED` |
| PR open, `--no-merge` was passed | `STATUS: READY_FOR_REVIEW` |
| No repository change needed; steps recorded | `STATUS: NO_CODE` |
| Merge blocked (CI, or "Needs changes") | `STATUS: MERGE_BLOCKED` |
| No design context found | `STATUS: NO_PLAN` |
| Unmet blocker, or ticket not found | `STATUS: BLOCKED` |
| Anything else stopped the run | `STATUS: FAILED` |

## Flags

| Flag | Effect |
|---|---|
| `--base <branch>` | Force the branch/PR base. Threaded to both `/implementit` and `/shipit`. Without it, phase 1 resolves the base itself (the ticket's `**Base branch:**` line → `loop_base:` hint → current integration branch → repo default). If the ticket names a branch that origin doesn't have, the run stops. |
| `--no-merge` | Stop after the PR is opened. Use it on repos where PRs need team approval. Implied when you tell `/doit` to proceed past an unfinished blocker (Step 0). |

## Token discipline

The reason this command exists is that three phases in one warm context cost less than three cold
`claude -p` runs. Protect that:

- **Never re-read a file you already read** in an earlier phase (spec, plan, PR template, `CLAUDE.md`).
- **Never re-derive resolved state** — branch, base, PR number, project type. Each is resolved once
  and carried forward, per the Overrides above.
- **Don't re-summarize** the implementation for the ship phase; the diff and the plan are already in
  context, so `shipit`'s commit message and PR body come straight from what you know.
- **Run the full suite once per ticket, through the pre-commit hook.** Run targeted test files while
  implementing, review the uncommitted tree, and commit once. Never a manual full run where the hook
  runs it, and never two test runs at once (`implementit` step 2, `claude-global.md` → *Running
  tests*, ADR 0012).
- Keep phase transitions to one line. The final report in Step 4 is the only summary.
