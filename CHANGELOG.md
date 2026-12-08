# Changelog

## 0.5.6

Checked against real agy 1.5.26 runs (`--check`, read mode with `--json-schema`, `--timeout` expiry). No wrapper changes were needed.

- Recommend agy 1.5.26 or newer.
  - agy 1.5.24 fixes `default`, `accept-edits`, and `auto` modes bypassing built-in protections on sensitive paths such as `.env`, `.git`, and `~/.gemini`, user Ask rules, and `force_ask` hooks during file reads and writes. Read mode runs in Auto by default, so it was affected.
  - agy 1.5.24 also stops `-p` runs from resuming unrelated interrupted conversations in the background.
  - agy 1.5.22 stops `-p` JSON output from replacing a run error such as `--print-timeout` with an earlier error from the conversation.
  - agy 1.5.25 stops retrying 5-hour usage limit errors as if they were transient.
  - agy 1.5.23 stops approvals of Ask-rule or `force_ask` prompts from being saved as lasting allow rules.

## 0.5.5

Checked against real agy 1.5.21 runs (read mode, `--json-schema`, `--timeout` expiry, unknown `--conversation` id).

- An unknown `--conversation` id no longer gets a `continue with: --conversation <that id>` footer line. Since agy 1.5.20, headless runs reject such an id with `conversation "<id>" not found` and exit 1 (the wrapper's exit 1), instead of silently starting a new conversation with exit 0. The skill and README now explain that exit 1 can mean an unknown conversation, and the README notes that on older agy a follow-up could lose its context without an error.
- Recommend agy 1.5.21 or newer. Besides the conversation fix, agy 1.5.19 stops sessions stalling indefinitely while background tasks or subagents run, which matters because the wrapper has no timeout by default. Security fixes: permission rules now apply to `file:///` paths (1.5.18), and "Always allow" rules an admin removed no longer come back mid-turn (1.5.19). agy 1.5.21 no longer signs you out on a proxy `407` or captive portal, and `GEMINI_API_KEY` sessions no longer keep retrying responses blocked by safety policy.
- Document that read mode does not run in Auto where agy's terminal sandbox cannot run (for example Linux with AppArmor restricting unprivileged user namespaces). With `--mode auto`, agy's fallback warning gives the reason since agy 1.5.19.
- Trim agy version history and internals from the skill, `/agy:review`, and `/agy:setup`, keeping only the current behavior and what Claude should do about it. The skill now states that it describes agy 1.5.21 or newer; the history stays in this changelog and the README. If `--check` shows an older agy, Claude tells the user behavior may differ and suggests updating.

## 0.5.4

Checked against real agy 1.5.17 runs (read mode, `--json-schema`, `--timeout` expiry). No wrapper changes were needed.

- Recommend agy 1.5.17 or newer. Before agy 1.5.13, a run that succeeded after agy retried a model request still reported `status: ERROR` in its JSON output, so the wrapper reported it as a runtime error (exit 3). agy 1.5.17 also no longer fails a long turn with `401` when the Google OAuth token expires mid-turn (it refreshes tokens ahead of expiry and retries a pre-stream `401`), resumes a multi-part response after a `503` capacity error instead of restarting it, and stops Gemini Enterprise and model-gateway sessions with non-workspace access from bypassing protections on files such as `.git`, `.env`, and `mcp_config.json`.
- Document that Auto mode, which read mode runs in by default, reaches outside the workspace: since agy 1.5.14 it reads files there without asking, and since agy 1.5.16 it creates or edits files there without asking when they are in a version-controlled repository or, anywhere, when the change only adds content. Protected paths, `ask`/`deny` rules, and organization policies still apply.
- Claude now checks `git status` after a read-mode run in the workspace and in any `--add-dir` directory or other repository the task involved, notes that agy's output does not list changed files, and suggests `toolPermission: strict` for tasks that touch other repositories or sensitive files. `/agy:review` and `/agy:setup` say the same.

## 0.5.3

Checked against real agy 1.5.12 runs (read mode with `--json-schema`, `--timeout` expiry). No wrapper changes were needed.

- Recommend agy 1.5.12 or newer. agy 1.5.10 waits and retries rate limits of up to 4 minutes instead of ending the turn, and agy 1.5.12 retries brief connection failures, so fewer headless runs end in exit 3. agy 1.5.10 also waits up to 10 minutes before restarting a silent high-effort response.
- Document that agy 1.5.10's sandbox hides `~/.config` and `~/.git-credentials` from commands (common developer tools' settings stay readable), so tools such as `gh` may fail in read mode. Claude suggests allowing the path in agy's sandbox rules instead of using `--no-sandbox`.
- Tell Claude that agy runs can take longer (rate-limit waits, subagent fan-out with `run_workflow`, available to everyone since agy 1.5.9), so it prefers background runs over a tight `--timeout`, and that spend-cap, prepaid-balance, and weekly quota errors end the turn at once since agy 1.5.10.

## 0.5.2

Updated for agy 1.5.x, checked against real agy 1.5.8 runs.

- Report `--timeout` expiry as PARTIAL (exit 4) again. Since agy 1.5.0 a print timeout exits 3 with status `ERROR`, which the wrapper reported as a runtime error. The wrapper now trusts agy's `finished_reason: "print_timeout"` (agy 1.4.11+) and keeps the old stderr check for agy 1.4.0–1.4.10. Any other `finished_reason` (`interrupted`, `error`) is an error even when agy exits 0 with `SUCCESS`, and a timed-out `--json-schema` run is PARTIAL instead of "structured output missing".
- `--check` now shows the effective `agentMode`: an unset value is `auto` on agy 1.5.7+, where Auto became the default Agent Mode for interactive and headless runs.
- Read mode keeps following agy's default Agent Mode, so on agy 1.5.7+ it runs in Auto: commands run in the sandbox (with a reviewer agent for sandbox escapes) instead of being denied, and edits inside the workspace are auto-approved. The skill, README, and `/agy:setup` now say so: only `toolPermission: strict` blocks edits, and checking `git status` after every read-mode run matters more.
- `--mode auto` is no longer described as Linux/macOS only; agy supports it on Windows 11 24H2+ since 1.4.4.
- Recommend agy 1.5.8 or newer, which fixes `--json-schema` follow-ups with `--conversation` that could end without structured output.

## 0.5.1

Verified against real agy 1.4.2 runs (success, follow-up, timeout, denied actions, schema review).

- Show agy 1.4's `denied_actions` entries as `command (RunCommand)` instead of just `command`.
- Show an unset `toolPermission` as `request-review`, agy's default, instead of `default`. agy removes default values from `settings.json`.
- Use agy's real timeout wording in the tests. On `--print-timeout` expiry agy exits 0 with status `SUCCESS` and prints `[agy] print timeout after …; returning partial output` to stderr, which the wrapper reports as PARTIAL.
- Tell Claude that a run stopped by a denied permission can return an empty response.

## 0.5.0

Breaking restructure: the plugin is now a model-invocable skill plus one thin wrapper script instead of human slash commands, a forwarding subagent, and hooks.

- Replaced the last files adapted from the OpenAI Codex plugin with original ones: a new review result schema (`schemas/review-result.schema.json`: `outcome`, `overview`, `issues`, `unchecked`) and a rewritten `scripts/bump-version.mjs`. NOTICE no longer carries third-party attribution.
- Added the `antigravity` skill so Claude decides on its own when to delegate investigations, exploration, second opinions, and cross-model reviews to agy, and how to write self-contained prompts, verify results, and report them as coming from Antigravity.
- Added the `agy-task.mjs` wrapper (`--mode read|write|auto`, `--no-sandbox`, `--conversation`, `--json-schema`, `--timeout`, `--prompt-file`, `--check`, and more) with a status footer and distinct exit codes (0 ok, 4 partial, 3 agy error, 126 cannot start, 127 not installed, 129/130/143 signal).
- Long and parallel work now uses Claude's background Bash (`run_in_background`) with completion notifications and TaskStop for cancellation, replacing the plugin's own job tracking.
- Removed `/agy:run`, `/agy:rescue`, `/agy:continue`, `/agy:status`, `/agy:result`, `/agy:cancel`, and `/agy:adversarial-review`, the `agy-rescue` subagent, the `agy-cli-runtime` skill, the Stop and UserPromptSubmit hooks (including the stop-time review gate), `--full-access`, and persisted job state. See "Migrating from 0.4" in the README.
- `/agy:setup` now runs the wrapper's `--check`; `/agy:review [--base <ref>] [focus]` has Claude run a schema-validated agy review in read mode and verify the findings before presenting them.
- Fixed plan mode being silently ineffective in 0.4: `--mode plan` is ignored when `--disable-slash-commands` is passed. Read mode now relies on agy's default permission mode plus a prompt guard (see below).
- Fixed truncated output being returned as success: with agy 1.1.28 and newer, hitting `--print-timeout` exits 0 with partial output, and the 0.4 default timeout was 5 minutes. The timeout is now unlimited by default, and a timeout is reported as `PARTIAL` (exit 4) with a notice.
- agy runtime errors (exit 3, `AGY_ERROR`, such as quota or model failures) and `denied_actions` (permission-blocked actions) are now surfaced in the footer instead of being hidden.
- Raised the minimum Antigravity CLI version to 1.4.0. `--check` now enforces it (exit 1 when agy is missing or older) and prints agy's `toolPermission` and `agentMode`.
- Read mode requests read-only behavior (no edit mode, a read-only guard instruction prepended to the prompt, sandbox on) but is enforced only when agy's permission setting is `request-review` or `strict`; with `always-proceed` agy can still edit. The footer now reports `permission=<toolPermission|default|unknown>`, and the skill tells Claude to check it and to report unexpected `git status` changes after a read run.
- Stricter result handling: any non-SUCCESS status (such as cancelled) exits 3, and requesting `--json-schema` without getting structured output is an error.
- Cancelling the wrapper (for example via TaskStop) terminates agy's whole process tree; signal exits are 129/130/143.
- Prompts are validated before launch: over 100 KB (about 30 KB on Windows) or containing NUL bytes is a usage error (exit 2). Reviews now write the diff to a file for agy to read instead of having agy run `git diff`.

## 0.4.0

- Raised the minimum Antigravity CLI version to 1.1.12 so headless mode, model, and effort controls use their corrected upstream behavior.
- Preserved delegated task text by disabling Antigravity slash-command expansion for companion runs.
- Added machine-readable model and agent catalog readiness checks to setup, with backend diagnostics and authentication guidance.
- Prevented concurrent continuations of the same Antigravity conversation with cross-workspace, deadline-backed claims and stale-owner recovery.
- Preserved successful Antigravity stderr diagnostics without contaminating JSON or stream-JSON stdout.

## 0.3.0

- Added read-only review and adversarial-review commands with git scope selection and schema-validated findings.
- Added safe structured progress summaries, child conversation metadata, and JSON status output.
- Added agy feature probing, an optional experimental stop-time review gate, version synchronization, and CI.
- Hardened review refs with immutable commit OIDs, repository-root stale detection, ephemeral turn evidence, fixed hook feedback, internal gate-job isolation, active-continuation rejection, and exactly one terminal stream result.

## 0.2.0

- Added json and stream-json task output, custom JSON schemas, conversation continuation, token usage, and tool/subagent counts.

## 0.1.0

- Added safe, write, and confirmed full-access task delegation with background job management.
