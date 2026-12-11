---
name: planit
description: Research a Linear ticket, then confirm its spec is implementation-ready or grill it into shape
argument-hint: "{TICKET_ID}"
---

**CRITICAL: Follow every step in order. Do not skip or reorder steps.**

## Step 1 — Resolve the docs directory

Determine `DOCS_DIR` for this project (must resolve the same on every machine):
1. **Override:** if any loaded `CLAUDE.md` defines `specs_dir`, `DOCS_DIR` = that value (resolve relative paths from the project root); skip to "Specs live in…".
2. **No `specs_dir`? Offer to pin one** (do not silently auto-resolve): detect an existing superpowers docs tree under the repo (`<repo>/docs/superpowers`, `<repo>/.claude/docs/superpowers`, or umbrella `<umbrella>/docs/superpowers`) and propose `specs_dir` = its base; else propose the default `specs_dir: docs`. On confirm, write `specs_dir: <value>` into the repo's `CLAUDE.md` (prefer `.claude/CLAUDE.md`) and use `DOCS_DIR = <repo>/<value>`. On decline, continue to step 3. (See `spec-and-plan-convention.md`.)
3. **Auto-resolve** (only if not pinned) via `git rev-parse --show-toplevel` and the repo root's parent:
   - **Umbrella layout** — parent is *not* a git repo and holds sibling code repos (e.g. a backend and a frontend): `DOCS_DIR = <umbrella>/docs`.
   - **Single-repo layout** — the repo stands alone: `DOCS_DIR = <repo-root>/.claude/docs`.
   - If genuinely ambiguous, ask the user.

Specs live in `DOCS_DIR/specs/`, plans in `DOCS_DIR/plans/`. Filenames are `<TICKET_ID>-<short-slug>.md`. Create the folders if missing. (Older projects may still have specs/plans under the retired `DOCS_DIR/superpowers/{specs,plans}/` layout — Step 3 checks both.)

## Step 2 — Fetch the ticket

Use the Linear MCP to fetch ticket `{TICKET_ID}`. Extract:
- Title and description
- Priority and type
- Any attached documents or file links (fetch their contents)
- Parent ticket, sub-issues, and directly related tickets — fetch each and note how they relate
- Any comments containing decisions, constraints, or clarifications (ignore status-update noise)
- **Parent milestone (shared contracts):** fetch the ticket's parent milestone and read its description; surface any **Shared contracts** / cross-cutting decisions it records — the plan must honor these.
- **Project-wide spec:** fetch the ticket's parent Linear project's description; if it contains a `**Project spec:**` line (written by `/projectit` Phase 1), resolve and read that file too — it may already cover this ticket in full.
- **Merged dependencies as ground truth:** for each `blockedBy` (or directly related) ticket that is already Done/merged, read its **actual shipped spec** (`DOCS_DIR/specs/<DEP-ID>-*.md`, or `DOCS_DIR/superpowers/specs/<DEP-ID>-*.md` for older tickets) and the merged code it produced — not just the Linear text — so this plan matches what was really built.

Summarise what you've gathered. Flag any ambiguities that would need resolving before implementation.

## Step 3 — Check for an existing spec

Either of these sources can satisfy this ticket:

- A **per-ticket spec or plan**: any file whose name contains `{TICKET_ID}` (case-insensitive), in **both** supported layouts — `DOCS_DIR/{specs,plans}/` (current convention) and `DOCS_DIR/superpowers/{specs,plans}/` (retired layout, older tickets only). Also scan for files whose names match the ticket title closely enough to be the same thing.
- The **project-wide spec** fetched in Step 2 (if any), if its coverage of this ticket is detailed enough on its own.

Read whichever exists (both, if both exist) fully. Evaluate whether the two together are sufficient for a developer or AI agent to begin implementation without further clarification. Sufficient means covering:
- What to build and why
- Acceptance criteria or observable outcomes
- Key technical decisions and constraints
- Any known unknowns explicitly called out as out of scope or deferred
- How each acceptance criterion is verified. A check that waits (on a schedule, a soak, a next-day or next-week run) or carries state through a long process (counts held in memory, a watcher that must stay up) must name the direct alternative it was weighed against: a manual trigger run now, or a query or command that tests the underlying property (e.g. "no duplicate rows" instead of "row count moved under 1%"). If waiting is genuinely required, the spec says why.
- That every criterion left on this ticket can be checked in one sitting once the change is deployed (`manual-steps-convention.md` → "Slow steps get their own ticket"). A slow one (a full backfill, a full-scale outcome check, a soak) is listed as out of scope, with the validation ticket that holds it. This doesn't apply to a validation ticket itself, one whose description carries a `**Validates:**` line: the slow checks are its criteria.

**If sufficient:** Clear the `planit` label (see Step 5). Tell the user it looks implementation-ready — name which source(s) covered it (per-ticket file, project-wide spec, or both) and give a one-paragraph summary. Tell the user to clear context and run `/implementit {TICKET_ID}` when ready. Stop here — do not begin implementation.

**If insufficient (or nothing found at all):** Tell the user what's missing. Then continue to Step 4.

## Step 4 — Grill it into a spec

Present the ticket context you gathered in Step 2 — including the parent milestone's **Shared contracts**, the project-wide spec (if any), and any merged dependencies' shipped specs/code — as the starting point for design, then run a `/grilling` session, using `/domain-modeling` alongside it. Frame the problem using the ticket title, description, and any relevant attached docs or related ticket context you fetched, so the design honors the established contracts and matches what was actually built. Update `CONTEXT.md` and any ADRs inline as decisions crystallize. Do not implement anything yourself.

**Ask one question at a time.** Every question goes out as its own `AskUserQuestion` call — one entry in `questions`, answered before the next is asked, never a batch. Give each one 2–4 concrete options with your recommendation first, labelled `(Recommended)`, so the user can answer with a single keystroke; fall back to prose only when the answers genuinely can't be enumerated.

**Grill the verification, not just the design.** For every step that waits on something or watches for something, ask whether it can be done now instead: trigger the run by hand, or query for the property the wait is a proxy for. Put the direct option first among the choices unless there is a concrete reason it can't work, and record that reason in the spec.

**Split off what stays slow.** When a check can't be made fast, ask whether the pipeline can assert it itself: a final task in the run that fails loudly when the outcome is wrong. That assertion is code and belongs in this ticket. For whatever is still slow after that, keep a bounded version here (a sample, one partition, a dry run) and move the full-scale version to a validation ticket. Check the tickets this one blocks for a `**Validates:** {TICKET_ID}` line first. If one exists, add the check to its `Definition of done`. If none does, ask whether to create one, and on a yes create it as `manual-steps-convention.md` → "Creating a validation ticket" defines. Either way, name that ticket in the spec's out-of-scope section.

`/grilling`/`/domain-modeling` sharpen the design and the repo's shared vocabulary — they do not, on their own, produce a per-ticket spec file. Once the session reaches shared understanding, write the spec yourself to `DOCS_DIR/specs/{TICKET_ID}-<slug>.md` (create the folder if missing): what to build and why, acceptance criteria and how each is verified, key technical decisions and constraints, anything explicitly out of scope or deferred. This is the file `/implementit` will look for by ticket ID — no separate step-by-step implementation plan is authored; `/implementit` implements straight from this spec.

When done, clear the `planit` label (Step 5), then tell the user to clear context and run `/implementit {TICKET_ID}` when ready. Stop here.

## Step 5 — Clear the `planit` label

`/projectit` labels a ticket `planit` when its project-wide spec doesn't cover the ticket, and
`/implementit` refuses to fall back to the project spec while the label is on. Once this command has
judged the ticket implementation-ready (Step 3) or written its per-ticket spec (Step 4), the label's
job is done: if the ticket fetched in Step 2 carries it, remove it with
`save_issue(id={TICKET_ID}, removeLabels=["planit"])`. Leave every other label alone. Skip this step
if the ticket isn't labelled.

**If Step 3 judged it sufficient on the project-wide spec alone, still clear the label** — that
judgement is exactly the per-ticket check the label asked for, and `/implementit` will then fall back
to the project spec as normal. Say so in one line, so the user knows `/projectit`'s flag was
overruled.
