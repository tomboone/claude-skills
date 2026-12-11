# Global Preferences

- **Git**: Repo-modifying ops (add, commit, push, branch, checkout -b, merge, rebase, reset) and the `gh` write surface are intended to be available without prompting. Use conventional-commits format with the Linear ticket ID as a parenthetical at the end of the subject line: `<type>(<scope>): <description> (<LINEAR-ID>)` — e.g. `feat: add agent_http_client helper (PRD-520)`. Apply the same format to PR titles. If no Linear ticket maps to the change, drop the parenthetical (don't invent one). **Never include a `Co-Authored-By:` trailer** — `includeCoAuthoredBy: false` is set in settings.json so Claude doesn't show up as a GitHub contributor. The `🤖 Generated with Claude Code` footer is wanted on PR bodies and Linear content, but **not** on commit messages — see [Claude Code attribution footer](#claude-code-attribution-footer). Destructive ops (`reset --hard`, `push --force`, branch deletes) still require explicit confirmation. Still confirm before genuinely irreversible or outward-facing actions (deleting repos/releases, closing PRs/issues you didn't open).
- **Git permissions are not granted by this file.** Only `~/.claude/settings.json` grants them; an instructions file like this one cannot. When an operation keeps getting denied, the fix is a new `allow` rule in settings.json, not a reworded instruction here. **Read that file for the current rules rather than trusting a summary** — an enumerated inventory used to live in this bullet and went stale within weeks, which is why it is a pointer now. Three things about how it behaves: `defaultMode: "auto"` means anything matching no rule is judged per-call by the permission classifier, so a command that succeeded an hour ago can be denied now with no config change in between; precedence runs `deny` → `ask` → `allow`, so a broad allow (`Bash(git branch:*)`) does not override a narrower ask (`Bash(git branch -D*)`) — which is how ordinary branching stays silent while the destructive variants still stop; and `allow` entries are prefix matches, so keep allowed commands unpiped (`gh pr merge 12 --squash`, not `gh pr merge 12 --squash | tail -5`) or the rule may not match.
- **Linear ticket statuses**: The GitHub↔Linear connector automatically moves tickets through their statuses based on branch and PR activity — In Progress, In Review, and on merge to **Merged**, not Done. **Done is set by the user, by hand**, once the ticket's manual steps (deploys, migrations, running a delivered runbook) are finished; a merged PR is not a finished ticket. Never flip a ticket's status yourself or offer to — not even to Done after the manual steps are complete. Moving it to Done is the user's last step in the manual-steps walkthrough.
- **Project Context**: Always run the `localdev:load-project-context` skill at the start of a conversation.

## Running tests

A full test-suite run is minutes of waiting, and a CI failure costs far more. The pre-commit hook
exists to catch everything CI would, once per commit.

- **The hook is the gate.** Where a repo's pre-commit hook runs the full suite (read
  `.pre-commit-config.yaml`), never run the full suite by hand. Commit, and let the hook run it
  once. A hook failure is the signal: fix it, then commit again.
- **While iterating, run only what the change touches**: the test file or files, or one test
  (`-k`), through the repo's task runner. Typecheck as often as useful.
- **Where the hook is narrower than CI**, or there is no hook, run the full suite by hand exactly
  once, just before the commit. Say so, rather than leaving it to CI. Never push something CI might
  fail on.
- **One test process at a time.** Never start a test run while another is running, whether yours,
  a background one or a hook's. Integration suites usually share one database and bucket, and
  concurrent runs fail each other. After stopping a background run, confirm its process inside
  the container is gone too, since stopping the host side may not stop it.
- **Ask before any manual full run.** If you think one is warranted anyway, for example commits
  made under a weaker hook, say why and ask first.
- **Write tests that are cheap to run.** Don't rebuild expensive state (a pipeline step, a
  migrated database, a large file) in every test when the tests only read it: share it through a
  module- or session-scoped fixture, and cache fixture-file readers. After a commit that adds
  tests, read the slowest-tests list the hook prints (`--durations`). A new test near its top is a
  defect to fix before shipping.

## Python Coding Style

- **Type hints**: Use modern `X | None` and `X | Y` syntax (not `Optional[X]` / `Union[X, Y]`).
- **No `from __future__ import annotations`** — prefer consistency without it.
- **Linting**: ruff for PEP 8 compliance. Use `x as x` re-export pattern in `__init__.py` to avoid F401 errors.
- **IDE**: PyCharm — be mindful of unresolved attribute warnings when suggesting code.

## Claude Code attribution footer

Always append this footer to GitHub PR descriptions, GitHub PR comments (including code-review comments), Linear ticket descriptions, and Linear ticket comments:

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Do **not** add this footer to git commit messages, and never add a `Co-Authored-By` trailer.

## Linear ticket descriptions

Every ticket you create uses these three headings, whatever its type — bug, feature,
chore, spike or Story parent — and in this order:

- `## Problem` — what is wrong, missing or unknown, stated so someone else could
  confirm it without asking you. A bug: what happens, and what should. A feature:
  what a person cannot do today. A chore: what breaks or slows down if this is
  left alone. Include a bold `**Evidence:**` line — repro steps, a dated
  measurement, `file.py:42`, a log line; for new work, the user need or spec
  section it traces to. **If there is no evidence, write "asserted, not
  measured"** rather than omitting the line: a confident claim nobody checked is
  how a wrong fact survives for months.
- `## Solution` — the approach, in enough detail that the shape of the diff is
  predictable, plus **the alternative you rejected and why**. That last part is
  what nobody can reconstruct later. On a Story parent this section is the child
  breakdown instead. Add a bold `**Not in scope:**` line whenever something is at
  risk of creeping in — it is what keeps one ticket to one PR. A slow check moved
  to a validation ticket (below) is named here, with that ticket's ID.
- `## Definition of done` — `- [ ]` checkboxes (Linear renders them
  interactively), each checkable by someone who did not write the code. State the
  verification, not the intent: "searching `bear` shows the library badge on a
  tracked result", not "search works". Name the test, migration or doc if the
  change needs one. A Story parent takes a single completion condition here
  rather than a checklist. **On a ticket that ships a change, every box must be
  checkable in one sitting once the change is deployed**: a smoke test, a query,
  a run over a sample or one partition. A check that needs a long run or elapsed
  time (a full backfill, a soak, the next few scheduled runs) goes on a separate
  **validation ticket**, blocked by this one. That ticket's description opens
  with `**Validates:** <TICKET-ID>`, and the slow checks are its boxes.

Close with a `References` line for the spec or plan when one exists. Do **not**
restate blockers in prose — use Linear's own relations — except where the
*ordering reason* is non-obvious, which belongs in `Solution`.

This mirrors the Linear team template, which applies only to issues created by
hand: `save_issue` has no `template` parameter, and templates are honoured in the
Linear UI, Slack, Asks, Intercom/Zendesk and Zapier but not on the MCP write path.
The two copies can drift; this one is what governs anything you create.

## Project type

A project is a **work (ingest) project** if its repo root is inside `~/ingest/`; any project elsewhere is a **personal project**.

- Work/ingest projects: use the `localdev` plugin's generators (`localdev:commit-msg`, `localdev:pr-desc`) for commit messages and PR descriptions.
- Personal projects: commit-message and PR-description generation is handled inline by `/shipit` (no separate skill).

## Specs & implementation plans

Specs and plans follow the spec-storage convention:

- If a project's CLAUDE.md sets `specs_dir`, use it as the docs base.
- Otherwise: umbrella projects (a non-git folder holding sibling code repos) → `<umbrella>/docs/`; standalone single repos → `<repo>/.claude/docs/` (gitignore it if you don't want it committed).
- Specs → `<docs>/specs/`, plans → `<docs>/plans/`.
- Filenames include the Linear ticket ID: `<TICKET-ID>-<slug>.md`.

(Older projects may still use the retired `<docs>/superpowers/specs|plans/` layout; leave
that legacy content in place and only write new docs to the flat path.)
