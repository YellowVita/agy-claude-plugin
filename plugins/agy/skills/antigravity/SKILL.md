---
name: antigravity
description: Delegate a self-contained task to Antigravity (agy, Gemini) from the shell: an independent investigation, codebase exploration, second opinion, or cross-model code review. Use it to run work in parallel while you continue, or when the user asks for agy, Antigravity, or Gemini. Do not use it for trivial lookups you can do yourself, or for tasks that depend on this conversation's context you cannot put into a standalone prompt.
allowed-tools: Bash(node "${CLAUDE_PLUGIN_ROOT}/scripts/agy-task.mjs" *)
---

# Delegating to Antigravity (agy)

`agy` is Google's Antigravity CLI. This skill runs it headlessly through one wrapper script. Treat agy as a capable colleague who has not seen this conversation: hand it a self-contained job and verify what comes back.

## Calling the wrapper

```bash
node "${CLAUDE_PLUGIN_ROOT}/scripts/agy-task.mjs" [options] -- "<prompt>"
node "${CLAUDE_PLUGIN_ROOT}/scripts/agy-task.mjs" [options] --prompt-file <path>   # "-" reads stdin
node "${CLAUDE_PLUGIN_ROOT}/scripts/agy-task.mjs" --check                          # installed and authenticated?
```

Run it from the project directory (or pass `--cwd <dir>`). Output is agy's answer followed by a `[agy]` footer with the status, conversation id, and any problems.

### Writing the prompt

agy has NO access to this conversation, your files-read history, or your plans. Every prompt must stand alone and include:

- the goal and why it matters
- the relevant paths, symbols, or commands (agy can read the repository, so point at it instead of pasting large files)
- constraints (what not to touch, conventions, scope limits)
- the output you want (for example "list findings as `file:line - problem - fix`, most severe first, under 400 words")

For anything longer than a few lines, write the prompt to a file in the scratchpad directory and pass `--prompt-file <path>`; this avoids shell-quoting problems. The prompt still travels to agy as a command-line argument: the wrapper rejects prompts over 100 KB (about 30 KB on Windows) and NUL bytes (exit 2). For large material (diffs, logs, specs), write it to a file and tell agy to read that file by absolute path, adding `--add-dir <its directory>` if it is outside the workspace.

### Options

| Option | Use |
| --- | --- |
| `--mode read` (default) | Asks for read-only behaviour: agy's default Agent Mode (Auto on agy 1.5.7+), a read-only guard added to your prompt, and the sandbox. Use for investigation, review, and second opinions. NOT guaranteed, see "Read mode is a request" below. |
| `--mode write` | agy may edit files (accept-edits). |
| `--mode auto` | agy works autonomously with a reviewer agent for sandbox escapes. Linux, macOS, and Windows 11 24H2+. |
| `--no-sandbox` | Disable agy's sandbox. The sandbox is on by default; since agy 1.5.10 it hides `~/.config` (XDG_CONFIG_HOME; common developer tools' settings such as Git, Go, npm, and Python stay readable) and `~/.git-credentials` from commands. |
| `--conversation <id>` | Continue an earlier agy conversation. |
| `--model <m>`, `--effort low\|medium\|high\|xhigh\|max`, `--agent <name>` | Pick model, reasoning effort (agy validates; availability depends on the model), or agent. Omit unless the user asked. |
| `--add-dir <path>` | Give agy access to an extra directory (repeatable). |
| `--json-schema <path-or-inline>` | Structured output; the schema root must be `type: object`. |
| `--timeout <duration>` | For example `9m`. Default is unlimited. |
| `--cwd <dir>` | Working directory for agy. |
| `--raw` | agy's JSON output verbatim. |

Relative `--add-dir`, `--json-schema`, and `--prompt-file` paths resolve against `--cwd` when given, otherwise the current directory. Prefer absolute paths.

### Safety rules

- Use `--mode write` or `--mode auto` ONLY when the user explicitly asked for agy to make changes. Never escalate on your own.
- Use `--no-sandbox` only when the task truly needs network access or installs, and the user is fine with that.
- A sandboxed command that fails because it cannot read its config (for example `gh` without `~/.config/gh`) is the sandbox, not a broken tool. Report it and suggest the user allow that path in agy's sandbox rules. A config read alone is not a reason for `--no-sandbox`.
- If the footer shows `denied actions`, agy was blocked by permissions. Report what it tried to do. Do not silently rerun with a broader mode; ask the user first.

### Read mode is a request, not a guarantee

agy's own settings (`toolPermission` and `agentMode` in `~/.gemini/antigravity-cli/settings.json`) decide what is actually allowed. Read mode does not pick an Agent Mode: it uses agy's default, prepends a "do not create, modify, or delete files" instruction, and keeps the sandbox on.

- Since agy 1.5.7 the default Agent Mode is **Auto**, for headless runs too (Default where Auto is unavailable). Auto needs agy's terminal sandbox, so where the sandbox cannot run (for example Linux with AppArmor restricting unprivileged user namespaces) read mode does not run in Auto. With `--mode auto`, agy then falls back with a warning that the wrapper shows on stderr; since agy 1.5.19 it gives the reason. Auto approves file edits inside the workspace and runs commands in the sandbox, with a reviewer agent for commands that would leave it. So read mode can run commands to investigate, but nothing stops an edit inside the workspace except the prompt instruction.
- Auto also reaches beyond the workspace. Since agy 1.5.14 it reads files outside the workspace without asking, so a read-mode run can see files you did not point it at. Keep passing `--add-dir` for files agy must read. Since agy 1.5.16 it also creates or edits files outside the workspace without asking when they are inside a version-controlled repository (Git, Jujutsu, Mercurial), or, anywhere, when the change only adds content (a new file, appending, inserting). Overwriting lines outside a repository, hidden paths, `.git` and hook metadata, protected config files such as `mcp_config.json`, and system and startup folders still ask, and the user's `ask`/`deny` rules and organization policies still apply.
- Only `toolPermission: strict` makes agy ask before every edit, even under Auto; headless runs then deny edits, and most commands, as `denied actions`. With the user's `agentMode` set to Default (`""`), `request-review` also blocks edits. With `always-proceed`, nothing does.
- Check the footer's `permission=` value; `--check` prints `toolPermission` and the effective `agentMode`.
- If agy needed a permission headless mode cannot grant, it stops: the response may be empty and the footer lists `denied actions`. Report that instead of treating the run as an answer.
- Before a read task on a repo with uncommitted work, keep this in mind; unless edits are blocked (`permission=strict`, or `request-review` with `--check` showing `agentMode: default`), consider telling the user first.
- **After every read-mode run, check `git status`** in the workspace and in every `--add-dir` directory that is a repository, and in any other repository the task pointed agy at. (`--add-dir` directories count as workspace, so Auto edits them freely.) agy's output does not list the files it changed, and a new file outside any repository shows up in no `git status`, so this cannot catch everything. If there are unexpected changes, tell the user and do not revert them yourself. When the task involves other repositories or sensitive files, suggest the user set `toolPermission: strict` first.

## Foreground vs background

The wrapper prints nothing until agy finishes, and Bash kills foreground commands after 2 minutes by default.

- Default to `run_in_background: true` for anything non-trivial. You are notified when it finishes; read the output then. Give each job a distinct `description`. Do not poll or sleep.
- For a short foreground run, pass Bash `timeout: 600000` and wrapper `--timeout 9m`, so the wrapper returns `PARTIAL` instead of being killed with no output.
- Cancel a background job with TaskStop; the wrapper then terminates agy's whole process tree.
- agy may take longer than the work suggests: since agy 1.5.10 it waits and retries rate limits of up to 4 minutes, waits up to 10 minutes on a silent high-effort response before treating it as stalled and retrying, and it can fan work out to subagents. So a foreground `--timeout 9m` run can end `PARTIAL`; for anything beyond a quick question, prefer `run_in_background` with no `--timeout` or a generous one.

## Reading the result

The footer looks like:

```
---
[agy] status=OK conversation=<id> turns=3 duration=42s mode=read sandbox=on permission=request-review
[agy] continue with: --conversation <id>
```

Exit codes:

| Code | Meaning | What to do |
| --- | --- | --- |
| 0 | OK | Use the answer. |
| 4 | Partial: `--timeout` was given and expired (agy's `finished_reason: print_timeout`; agy 1.5 exits 3 for this, the wrapper still reports 4) | The answer is incomplete. Say so; retry with a larger `--timeout`, a narrower prompt, or `--conversation <id>` to continue. |
| 3 | agy runtime error: quota, model failure, any non-SUCCESS status (e.g. cancelled, `finished_reason: interrupted` or `error`), or `--json-schema` requested but no structured output | Report the error line. Retryable errors may be retried once; quota errors should not (since agy 1.5.10, spend-cap, prepaid-balance and weekly quota errors end the turn at once, while rate limits are already retried inside agy). |
| 2 | Usage error (wrapper, or passed through from agy) | Fix the command line. |
| 1 | agy rejected its arguments, including an unknown `--conversation` id (`conversation "<id>" not found`, agy 1.5.20+; the footer then has no `continue with` line) | Read the message and fix the options. For an unknown conversation, rerun as a new conversation with a self-contained prompt. |
| 126 | agy could not be started | On Windows `.cmd`/`.bat` shims are unsupported; point `AGY_BIN` at `agy.exe`. |
| 127 | agy not found | Run `--check`; suggest the user install and sign in to agy (run `agy` once in an interactive terminal). |
| 129/130/143 | Wrapper was stopped by a signal (e.g. TaskStop) | Nothing to retry unless the user wants it. |

`--check` exits 0 when ready and 1 otherwise, including agy missing or older than 1.4.0.

For follow-up questions about the same work, pass `--conversation <id>` from the footer so agy keeps its context. Before agy 1.5.20 an unknown id silently started a new conversation (exit 0), so on older agy a follow-up may have lost its context without any error.

## Verify before presenting

agy's output is a claim, not a fact. Before you relay it:

- spot-check the files, line numbers, and symbols it cites (read them);
- run or inspect anything it says is broken or fixed when that is cheap;
- drop or flag findings you cannot confirm.

When you present results, tell the user they came from Antigravity (agy), and distinguish what you verified from what you did not.

## Reviews

For a cross-model code review, have agy read a diff file and return structured findings. Do not ask agy to run `git diff` itself.

1. Write the diff to a file in the scratchpad directory: `git diff HEAD > <scratch>/review.diff` for the working tree (append the list and content of untracked files from `git status --short`), or `git diff <base>...HEAD` for a branch.
2. Write a prompt file telling agy to read that diff file (absolute path) and inspect the repository files for context. State what the change is meant to do, any focus area, and to report only real defects (bugs, security, data loss, broken contracts) with exact file and line.
3. Run in read mode with the bundled schema. If the scratchpad is outside the repo, add `--add-dir <scratchpad dir>`. Run it in the background.

```bash
node "${CLAUDE_PLUGIN_ROOT}/scripts/agy-task.mjs" --mode read \
  --add-dir <scratchpad dir> \
  --json-schema "${CLAUDE_PLUGIN_ROOT}/schemas/review-result.schema.json" \
  --prompt-file <prompt-file>
```

The output is JSON with `outcome` (`no-issues` or `issues-found`), `overview`, `issues` (each with `severity` blocker/major/minor, `path`, `line`, optional `end_line`, `problem`, `evidence`, `fix`), and `unchecked` (what agy could not verify). Verify each finding against the code before presenting it, and do not apply fixes unless the user asks.
