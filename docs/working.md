# Working log

## Changelog

### 2026-12-12

- Added a "Batch Fan-Out (Isolated Material Processing)" subsection and three Known Traps rows to `skills/claude_code.md`: an isolated per-item `claude -p` recipe (`--safe-mode`, empty `--strict-mcp-config`, `--tools Read,Write`, `--max-budget-usd`, `--no-session-persistence`), per-item acceptance via exit code, `is_error`, exact `modelUsage` keys and result-file read-back, receipt files without blind retries, concurrency timeout guidance, nested-launch behavior, and a structured-edits design note. Verified on CLI 2.1.299 (macOS) across 18 one-shot runs with `claude-haiku-5-5` and `claude-sonnet-5-5`, up to 6 concurrent processes; all flags rechecked against `claude --help`.

### 2026-12-07

- Rechecked Antigravity CLI 1.5.25 help and live model availability. Added Gemini 4 Hydrogen IDs and verified High in isolated file-output runs. Successful Neon High runs used the same contract. One Neon run hit its four-minute limit and returned a terminal error; a timed-out attempt cannot supply a valid candidate. The file-output example requests JSON mode and checks for both a clean process exit and `SUCCESS` before accepting the artifact. Removed stale model examples; callers select from the current account's model list.

### 2026-11-18

- Rechecked Antigravity CLI 1.5.12 version, help, and model list. Added the Neon High/XHigh/Medium/Low identifiers to the focused skill's selected-model list. A fresh text-only `gemini-4-neon-high` call with `--mode plan --print-timeout 2m --output-format json` exited 0 and returned `SUCCESS` with the requested Chinese notice. No model-quality comparison or file-tool verification was performed; the generic Flash default is unchanged.

### 2026-10-29

- Added an on-demand Grok native Imagine video reference covering the in-session `reference_to_video` contract, explicit paid-call/retry authorization, credential and ZDR boundaries, headless permissions, correlated session-output recovery, stream/decode verification, and evidence-based loop acceptance. Routed it through the existing Grok focused skill and single root.
- Rechecked Grok Build 1.0.70 (`f50904eaee6c`) version/help/models, login/update help, and the installed bundled Imagine skill. This documentation verification made no paid image/video calls and changed no privacy configuration; prior generation observations are identified separately from current interface checks.

### 2026-10-18

- Added a bounded progress-checkpoint standard to the root skill: the parent still waits for the host's native completion notification; the wrapper that owns the foreground CLI may read its structured event stream at coarse checkpoints (for example, every 30–60 seconds) to capture the session handle, detect early failure, and report stage changes. Checkpoints are not completion signals, must not duplicate the work or become a tight loop, and must not treat log growth or a tool call as success.
- Documented Cursor's `stream-json` event taxonomy for host-asynchronous turns (`system/init` session handle, `tool_call/started|completed`, `connection/reconnecting|reconnected`, `retry/starting|resuming`, `thinking` and `assistant` output) and the remaining acceptance gate: exit 0, a final `result`/`success`/boolean `is_error: false`, and independent artifact readback.
- Recorded a 2026-10-18 isolated stream probe: exit 1 with `RetriableError: WritableIterable is closed`, 226 events, the requested artifact present, and no final `result` event. This is a failed invocation; keep the init `session_id` for a possible `--resume` and do not infer success from the artifact alone. Documentation only; no CLI, model, authentication, or runtime configuration changes.

### 2026-10-17

- Added pre-dispatch supervision and recovery guidance to the root skill and linked Cursor stream-supervision guidance: define a bounded stage, caller-owned total and no-progress budgets, evidence paths, owned process scope, and stop/recovery actions before dispatch. Evaluate existing stream logs rather than archiving NDJSON passively; preserve native no-polling contracts and keep failed invocation recovery separate from success. Documentation only; no vendor flag, model, authentication, or runtime configuration changes.
- Rechecked Cursor launcher **3.24.18** and agent CLI **2026.10.16-e3cb207** (`cursor --version`, `cursor agent --version`, current help, `--list-models`). `grok-4.7-high-fast` is still listed. `--trust`, `--force`, `--output-format stream-json`, `--stream-partial-output`, and `--resume` are supported. Still no `--print-timeout` and no `--fast` flag. The 2026-10-16 isolated read/write probe stays on agent CLI **2026.09.18-9a7762b**; this recheck did not repeat it. The skill default remains `gemini-3.8-flash-high`.
- Updated `skills/cursor_cli.md` from completed Cursor client rounds: `stream-json` partial deltas and keeping the init `session_id` for a same-UUID `--resume`; structured-output success is exit 0 plus last `result`/`success`/boolean `is_error` false (`jq` `//` drops `false`) plus artifact readback; failed timeout/transport turns can leave recoverable files without becoming successful invocations; capture `ec=$?` because zsh `status` is readonly and unknown is not 124; split oversized turns; the host wrapper waits, does not redo the work, and does not assume `timeout` reaped every child; keep the requested Fast route and retry only after no colliding writer. `persist` stays help-only.

### 2026-10-16

- Re-verified Cursor launcher **3.24.18** and agent CLI **2026.09.18-9a7762b** on an eligible paid tier, using current help, `--list-models`, and one isolated read/write probe. Updated `skills/cursor_cli.md`. Left the generic default model `gemini-3.8-flash-high` unchanged; the probe used a caller-selected `grok-4.7-high-fast`.
- Recorded the account-relevant Grok 4.7 IDs without the old `cursor-` prefix: `grok-4.7-low`, `grok-4.7-low-fast`, `grok-4.7-medium`, `grok-4.7-medium-fast`, `grok-4.7-high`, `grok-4.7-high-fast`, `grok-4.7-xhigh`, `grok-4.7-xhigh-fast`. Availability stays account-dependent; `--list-models` stays authoritative.
- Documented the probe command: `cursor agent -p` with `--model grok-4.7-high-fast --trust --force --workspace <scratch> --output-format json`. Still no `--print-timeout`; the parent applies the process timeout. The probe exited 0 with JSON `type=result`, `subtype=success`, `is_error=false`, and the requested output file was read back. stderr showed one connection-lost/retry sequence; the same requested model then succeeded. That sequence was recoverable, not a fatal failure and not a model fallback.
- Documented foreground `-p` versus a lightweight host wrapper that waits, captures stdout and stderr, validates JSON and the artifact, and returns a completion manifest. The wrapper must not redo the work. A background wrapper completed automatically on this probe. `cursor agent persist` (`list` / `attach` / `stop`) is in help only as surviving terminal or SSH disconnect. Its detached lifecycle, headless suitability, and completion callbacks are unverified, so it is not a validated async job API.
- This entry is the initial verified probe. At the time, Android and iOS implementation rounds and final review were not complete, and lessons were to be appended only after those rounds finished. That checkpoint is historical. The 2026-10-17 entry supersedes it.

### 2026-10-14

- Re-verified Antigravity against the live binary **1.3.5** (`agy --version`, `agy --help`, `agy models`, and back-to-back headless `--print` runs). Updated the model menu (`gemini-4-argon-*`, `gemini-3.8-flash-*`, `claude-opus-5-5-*`, `claude-sonnet-5-5-*`, `gpt-oss-120b-medium`), `--mode` (`auto`), and `--effort` (`xhigh`, `max`).
- Removed the recommendation to pass `--new-project` on every one-shot `agy --print` invocation. Binary inspection (`entrypoints.resolveProjectForNewSession`, `entrypoints.resolveContinuedConversationID`, `entrypoints.onboardProject`) and live two-directory tests confirmed that without `-c`/`--continue`/`--conversation`, `agy --print` always creates a fresh `conversation_id` under `default-cli-project` (`CLI Project`) with `cwd` as its workspace. Passing `--new-project` creates a permanent `<uuid>.json` in `~/.gemini/config/projects/` on every run, which floods the Antigravity desktop app sidebar with thousands of empty projects because the desktop app shares `~/.gemini/config/projects/` while CLI conversations live separately in `~/.gemini/antigravity-cli/`.
- Extended the single-root router and Claude focused skill to support live session discovery, peer inbox delivery, SDK-hosted Remote Control, and normal workspace tools in auto mode. Added `skills/references/claude_sessions.md` as an on-demand internal reference without creating extra global entry points or sub-skill overlays.
- Rechecked Claude CLI help on version 2.1.299. Live experiments on macOS (CLI 2.1.299, SDK 0.3.299) verified local registry and inbox targeting, original-session Remote continuity, controller HTTP endpoints (list, get, send, history, SSE streaming, and interrupt), iOS round trips, and workspace tool execution (Bash, Write, Read) under effective auto mode without manual confirmations. Maintained strict boundaries regarding persistent-server workers, unsupported runtime methods, and incomplete SSE streams.
- Established the distinction between one-shot exit/artifact verification and live identity-and-event acceptance. SDK hosts must maintain open transports; restoring a transcript or creating a background copy is not general live append (running-background TTY behavior is a separate case). Symlinked roots resolve relative paths from their canonical directory.

### 2026-09-23

- Re-verified Codex against the live binary **0.156.1**: `codex exec` now rejects `--full-auto` and `--ask-for-approval` in addition to `-a` (all `unexpected argument`, exit 2); `-o/--output-last-message`, `--json`, `--ephemeral`, and `-c` overrides are unchanged.
- Documented two 0.156.1 pitfalls in `skills/codex_cli.md`: (1) multiple global npm install roots make `codex update` silently miss the binary actually on `PATH`, producing an endless "upgrade available" loop — repaired by upgrading the stale root with `npm install -g @openai/codex --prefix <root>`; (2) the CLI declares a `web_search` tool by default, which 400s on OpenAI-compatible backends without it — disabled via bare top-level `web_search = "disabled"` in the profile config (the key is a string unit variant; `false` is rejected on 0.156.1).
- Replaced the removed approval flags in the documented command shape with `--sandbox` + `-c approval_policy="never"`.

### 2026-09-21

- Re-verified Antigravity against the live binary: CLI is now **1.2.0**. `agy models` list is unchanged (gemini-3.8/3.7/3.6 flash, gemini-3.1-pro, claude-sonnet-4-6, claude-opus-4-6-thinking, gpt-oss-120b-medium). `--help` confirms no `login` / `run` subcommands; `--print-timeout` default changed from 5m to `0` (wait until the turn completes); new flags `--agent`, `--disable-slash-commands`, `-i/--prompt-interactive`, `--input-format` (NDJSON stdin), `--remote-control`, `--prompt` alias, and the `mic-serve` subcommand.
- Ran a live one-shot `agy --print` with `--new-project --output-format json` on `gemini-3.8-flash-high`: exit 0, clean stderr, artifact materialized in the intended scratch directory. `--output-format json` stdout on 1.2.0 is a single object with `conversation_id`, `status: "SUCCESS"`, `response`, `duration_seconds`, `num_turns`, and `usage`; documented the shape and kept result-file verification as the acceptance gate.
- Updated `skills/antigravity_cli.md`: verified version 1.2.0, `--print-timeout` default change, JSON schema note, 1.2.0 flag additions, and trap-table wording.

### 2026-09-10

- Re-verified Cursor launcher 3.19.7 and agent 2026.09.08-6caf4ff, including help, model availability and a successful Gemini 3.8 Flash High JSON turn. Kept the explicit model default and added root routing, file-result read-back, separate log capture, independent-session flags and parent-owned timeout guidance.
- Removed the unsupported implication that API-key authentication alone establishes separate billing. Kept task-specific writing policy in callers and left all Antigravity documentation unchanged.

### 2026-09-05

- Re-verified Antigravity against the live binary: CLI is now **1.1.27**. `agy models` list is unchanged from 1.1.26; `--help` confirms no `login` / `run` subcommands, `--print-timeout` default still 5m0s, and new `--new-project` / `--project` flags.
- Documented a session-scoping trap found in live use: a bare `agy --print` (no resume flags) does not start a clean session — the run resumes the project's most recent conversation, and project scope walks up from cwd, so a fresh scratch directory under the same workspace inherits the previous task's context. Observed failure: AGY re-executed the old task and wrote the artifact into the old scratch tree, exit code 0. Added `--new-project` / `--project` to the flag table, removed the incorrect "fresh session" claim on `--conversation`, added the trap to Known Traps, and tightened the artifact-materialization acceptance criterion to require the intended path.

### 2026-09-04

- Re-verified Antigravity against the live binary: CLI is now **1.1.26**. `agy models` lists `gemini-3.8-flash-high/medium/low` (3.5 Flash IDs no longer listed); `--print-timeout` default is still 5m; still no `login` subcommand. Changed the skill default model from `gemini-3.7-flash-high` to `gemini-3.8-flash-high` (command shape, `--model` row, available-models list) and bumped the verified version.
- Re-verified Cursor: launcher is now **3.17.19** (agent CLI still **2026.08.11-e8db854**). `--list-models` confirms `gemini-3.8-flash-high/medium/low` available. Updated `skills/cursor_cli.md` default model to `gemini-3.8-flash-high`, added 3.8 to the models list, and bumped the verified version.

### 2026-08-20

- Re-verified Cursor against the live binaries: launcher still **3.16.17**, agent CLI is now **2026.08.11-e8db854**. Updated `skills/cursor_cli.md`.
- Documented headless resume: `create-chat` returns a UUID; `--resume <id> -p` plus a new prompt is the next turn. There is no `append` subcommand. `ls` / bare `resume` are interactive TUI, not a scriptable listing.
- Documented `--model` bracket overrides (`'claude-opus-4-8[context=1m,effort=high,fast=false]'`) alongside the existing `-fast` suffix IDs. Gemini 3.7 Flash still has no `-fast` variant.
- Added headless-relevant flags that help now lists: `--approve-mcps`, `--auto-review`, `--add-dir`, `--skip-worktree-setup`. Noted `plugin` / `worker` / `bedrock` as out of scope for a normal `-p` turn.
- Dropped stale `composer-1` as CLI default. `--list-models` lists `auto` as default; `cursor agent about` on this machine showed Gemini 3.7 Flash High as the current model.
- Aligned the JSON success shape with current docs (`session_id`, `duration_ms`); do not require a `usage` block.

### 2026-08-18

- Added `skills/cursor_cli.md` and routed it from the root skill. Verified against local binaries: Cursor IDE launcher 3.16.17 ships agent CLI 2026.05.01; headless entry is `cursor agent -p` with `--output-format text|json|stream-json`, `--mode plan|ask`, `--trust`, `--sandbox`, `--workspace`, `-w` worktree, and `--resume/--continue`.
- Verified `gemini-3.7-flash-high` end-to-end on Cursor (file-task creation, text reply, JSON result envelope with usage). `gemini-3.7-flash-low` also works.
- Recorded the "fast" finding: fast is a model-ID `-fast` suffix, not a flag; Gemini 3.7 Flash has no `-fast` variant; and on 2026-08-18 all `-fast` routes tested (`composer-2.5-fast`, `cursor-grok-4.6-medium-fast`) failed with relay connection retries while base models worked.
- Recorded the login trap: CLI tokens live in macOS Keychain (`cursor-access-token`/`cursor-refresh-token`) and are separate from IDE login; the browser challenge needs the waiting `cursor agent login` process alive to receive the callback.
- Privacy review on the Cursor addition: `python3 tests/test_public_hygiene.py` passed; manual scan found no real emails, home paths, or credentials in tracked files.

## Lessons Learned

- Concurrent `claude -p` wall time is not a model-speed measurement. At 6-way concurrency, identical items took about 17 s in one run and about 280 s in another (API time about 15 s vs about 150 s). Use per-item timeouts of at least 10 minutes.
- Grok can exit 0 with a structured error, or cancel after generating a clip but before a permission-gated copy. Recover only the output correlated to that exact run, and distinguish failed invocation status from independently accepted recovered media. A model menu alone does not establish login or video entitlement.
- Equal pinned start/end images are a generation constraint, not a measured seamless-loop guarantee. Generated MP4s have included audio and an attached cover; select the inspected main stream and verify the delivered file rather than assuming a stream copy removed every unwanted stream.
- Archiving `stream-json` does not supervise a turn. In a verified anonymized case, an 18-minute outer deadline expired with 126 completed tool calls recorded, and a 10-minute follow-up made 39 calls including 8 checks of the same old UI dependency. Its child process outlived the original CLI deadline. Existing capture was adequate; progress evaluation and stop/recovery decisions failed. Promote bounded supervision to the pre-dispatch contract rather than repeat the same broad retry or trust a stale `in_progress` manifest.
- `stream-json` with `--stream-partial-output` showed recoverable progress when a final-only JSON capture was empty after an outer timeout of about 600–1200 seconds. Keep the init `session_id` even without a `result`. `--resume` of that id continued the same UUID, including after an interrupted turn. Resume that CLI id. `--continue` names no id, and an IDE thread id is a different pool.
- Structured-output success is exit 0, a last object with `type` `result`, `subtype` `success`, and boolean `is_error` false, plus readback of the required artifact. Text output instead requires inspecting the response for errors. `jq`'s `//` treats `false` as absent. Empty redirected shell output does not mean a build or test passed; read the report or log. A started manifest, a candidate path list, or a checkpoint is not source validity.
- In the recorded runs, the outer timeout exited 124 and `RetriableError: WritableIterable is closed` exited 1; these are not Cursor-wide exit-code guarantees. Both can leave complete or partial files. The invocation stays failed; recovered files can be accepted separately after inspecting paths, diffs, owned processes, and required build/test evidence. An unknown exit from assigning zsh's readonly `status` is not 124; record `ec=$?`.
- Package-sized turns timed out where a later small, compiler- or test-backed fix or a one-file task finished. Split implementation, tests, and review. Write files, checkpoints, and the handoff early. Avoid a full rewrite and a repeat of the same broad retry. That is a recovery heuristic, not a latency bound.
- Async remains a host wrapper waiting on foreground `cursor agent -p`. The wrapper captures logs and `ec=$?`, validates actual outputs, and sends completion. It does not redo the work or busy-poll. A `timeout` label is the host utility, not a Cursor flag. Do not assume it killed every child; inspect owned processes before another writer. A connection retry can reconnect the same invocation. An outer retry keeps the requested model and Fast route and starts only when no colliding writer remains.
- On 2026-10-16, `grok-4.7-high-fast` printed one connection-lost/retry sequence and then finished on that same model (exit 0, JSON success, artifact read back). That stderr is recoverable. A Fast retry is not a reason to replace the caller-requested model.
- `cursor agent -p` is foreground. Host asynchrony is a wrapper around that process: wait, capture stdout and stderr, validate JSON and the artifact, then notify completion. `cursor agent persist` is not that wrapper. Its help only covers surviving a terminal or SSH disconnect; detached lifecycle and completion callbacks are unverified.
- Grok 4.7 model IDs rechecked on 2026-10-16 omit the old `cursor-` prefix. Pass the ID from `--list-models`. `cursor-grok-4.7-*` is not a current ID.
- The 2026-10-16 Cursor refresh was the initial probe checkpoint, written while Android and iOS implementation rounds and final review were not yet done. That statement is historical and is superseded by the 2026-10-17 lessons.
- Remote Control requires eligible native claude.ai credentials and enabled feature evaluation. An experimental run disabled feature evaluation (`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`) while injecting credentials into `CLAUDE_CODE_OAUTH_TOKEN`, causing a generic initialization error. Using native credentials and restoring feature evaluation succeeded; do not misinterpret confounded test failures as feature absence or expose credentials to debug them.
- A functional SDK working session requires the standard `claude_code` preset, explicit `settingSources` (`user,project,local`), the caller workspace root, and default tools. A stripped no-tools fixture is not a working agent setup. Effective auto mode and verified tool results, rather than an always-allow callback, confirm permission behavior.
- Live session identity spans multiple distinct attributes: local UUID, live PID, socket address, cloud ID, working directory, and transcript storage scope. A resumed session working in a new root can retain its original storage key; transient registry read contention or empty root-scoped history queries do not warrant session forks. Transport receipts alone do not confirm execution, and controller events are distinct from worker ingress.
- Do not pass `--new-project` on routine one-shot `agy --print` tasks. Antigravity CLI and the Antigravity desktop app share `~/.gemini/config/projects/*.json` while keeping separate conversation databases (`~/.gemini/antigravity-cli/` vs `~/.gemini/antigravity/`), so every `--new-project` invocation leaves behind an empty project in the desktop sidebar. Without `-c`/`--continue`/`--conversation`, `agy --print` always starts a new conversation under `default-cli-project` (`CLI Project`); isolating `cwd` to a scratch directory and passing absolute paths for both `prompt.md` and the output artifact prevents cross-directory writes without creating disposable projects.
- Cursor's auth split bites quietly: the IDE can be logged in (SQLite state) while the CLI holds months-old Keychain tokens. `cursor agent about` is the check; a fresh `cursor agent login` rewrites both entries.
- Cursor model errors and auth errors can exit 0 when piped. Wrappers must inspect stdout for the error line or the JSON `is_error` field, not just the exit code.
- "Fast" on Cursor is still not a `--fast` flag. Prefer a `-fast` suffix ID from `--list-models`, or a quoted `[fast=false]` / `[fast=true]` bracket override on `--model`. Those `-fast` routes can be down independently of base models.
- Headless follow-ups are `--resume <session_id> -p "next prompt"`, not `ls`. `create-chat` is the scriptable way to mint an ID; JSON `session_id` is the durable handle. Do not treat IDE Composer threads as CLI chats.

### 2026-08-16

- Rewrote all six skill files to the meta-skill shape (goal, acceptance, resources, enabling guidance, real traps) without changing CLI facts. Restored two AGY drift items: Codex resume stays `codex exec resume <session_id>` or `--last` (not `codex exec --last`); Antigravity stderr check stays “no unhandled error,” not “fatal errors only.”
- Documented Grok headless wait model: `-p` blocks until the turn ends, but a prompt that is only `/deep-research` returns immediately, kills the background workflow on exit, and cannot resume. Use the built-in `workflow` tool in-turn. `XAI_API_KEY` overrides stored subscription login. Exit 0 is not enough if the parent skipped the result file; recover from `~/.grok/sessions/.../workflows/.../scratch/report.md`.
- Scaffolded the public skill pack: docs, root router, five focused CLI skills, hygiene tests, CI.
- Verified local binaries: Claude Code 2.1.220, Codex 0.144.6, Antigravity 1.1.13, Grok Build 1.0.4.
- Confirmed official Grok stable channel reports 1.0.4; installed that version to `~/.grok/bin/grok`.
- Documented OpenCode from official CLI docs dated 2026-08-16 because `opencode` was not on PATH in the authoring shell.
- Recorded Codex `exec` rejecting `-a/--ask-for-approval`.
- Recorded Antigravity 1.1.13 adding `--output-format json|stream-json` and `--json-schema`; default `--print-timeout` is 5m.
- Privacy review on `privacy-review`: `python3 tests/test_public_hygiene.py` passed. Manual `rg` for home paths, vault refs, internal hosts, and token prefixes only hit the scanner's own patterns plus the documented Codex `-a` rejection. No live credentials or machine paths in tracked files.

## Lessons Learned

- A Cursor `stream-json` turn can emit a complete-looking event stream and leave the requested artifact, yet still fail without a final `result` event (observed 2026-10-18: exit 1, `RetriableError: WritableIterable is closed`, 226 events). Keep the init `session_id`, treat the invocation as failed, and do not report success from the artifact or log growth alone.
- Codex removed `--full-auto` between 0.14x and 0.15x. Automation that hardcoded it fails with `unexpected argument` on the first turn of every run; the approval knob is now a config override, `-c approval_policy="never"`.
- `codex update` upgrades the npm prefix that owns `npm`, not the binary that owns `PATH`. With two global roots, the stale one wins on `PATH` and the upgrade prompt loops forever even though each update reports success. `which -a codex` plus comparing each root's `package.json` version is the diagnostic; `npm install -g @openai/codex --prefix <stale-root>` is the repair.
- A newer Codex CLI can break non-OpenAI providers with no local error: the default `web_search` tool declaration is rejected (HTTP 400) by the provider. The fix is bare top-level `web_search = "disabled"` in the config the run actually loads (profile files layer over the base config). The key is a string unit variant — `codex doctor -c web_search=<value>` is the cheap way to probe which strings parse without an API call.
- `codex exec` and interactive `codex` no longer share the same approval flag. Testing `codex exec -a never --help` is the check; reading top-level `codex --help` is not enough.
- Antigravity help can gain JSON flags without adding an `agy run` subcommand. Keep treating `--print` as the headless entry.
- xAI's installer also links `~/.local/bin/agent` to Grok. That name collides with other tools; automation should call `grok`, not `agent`.
- The community project `superagent-ai/grok-cli` also installs a `grok` binary under `~/.grok/bin`. Version output plus `grok models` is the identity check.
- Grok `/deep-research` is a background workflow, not a long foreground turn. Headless `-p` with that slash command as the whole prompt exits in seconds; session shutdown then marks the run interrupted and unrestorable. Invoking the same built-in via the `workflow` tool keeps the parent turn open until Plan → Research → Verify → Report finish.
- On 1.0.4, a set `XAI_API_KEY` wins over `~/.grok/auth.json`. `grok models` is the check. Remote login is `--device-auth`, not `--oauth`.
- A completed Grok workflow can still leave the caller-requested result file unwritten. The durable report lives under the session workflow scratch directory.
- A form-only rewrite still needs a fact audit. AGY expanded `codex exec resume … or --last` into `codex exec --last`, and narrowed Antigravity’s stderr check to “fatal” errors. Both looked like cleanup. Compare command tokens, not just section titles.
