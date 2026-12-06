---
produced: 2026-12-06
title: Freehand Implementation Analysis and Architectural Approaches for Runvil
---

# Freehand Implementation Analysis and Architectural Approaches for Runvil

## Context and Core Contrast

Freehand (`freehand/src/freehand/`) and Runvil (`runvil-harness/`, `runvil-plugin-*`) both strip away bloated agent scaffolding, and Runvil supports **two distinct execution modes** on the same Engine (`runvil-harness/decisions/prompt-language.md`):

- **Pure LLM-orchestrated agent mode (Freehand's direct counterpart):** A single-section prompt (such as Workshop's `chat.md`) delegates all planning, execution, and horizon control straight to the model inside `models.loop()`. Freehand's mechanisms - self-timed `bash`, model-managed working memory, and a per-turn resource meter - map directly to this mode.
- **Lua-orchestrated pipeline mode:** Multi-section prompts use Lua (`jump`, `call`, `execute`, `tasks.spawn`, `tasks.fanout`, `models.use`, `models.infer`, and short `models.loop` steps) to drive orchestration explicitly, clearing `messages` at every section boundary and passing durable state through `var` and `store`. Because Lua owns the macro-horizon and budget in pipeline mode, agent-horizon mechanisms like a per-turn resource meter or model-side transcript editing add noise rather than value and belong **off by default**.

Meanwhile, adopting Freehand's mechanisms for Runvil's LLM-orchestrated agent mode still operates within three Runvil Engine invariants (`runvil-harness/AGENTS.md`):

1. **Deterministic replay via `Run::step`:** Engine crates exclude clocks, random sources, and direct I/O; every external observation enters through `EffectAnswer` (`runvil-harness/decisions/engine.md`).
2. **Prefix-cache stability:** `MessageList` enforces leading-only `Role::System` records (`runvil-harness/crates/runvil-internal/lua/src/messages.rs`), freezes the `Static Set` tool list on the first `models.loop` round (`runvil-harness/decisions/tools-and-packs.md`), and uses one `RunSeed`-derived `GuardNonce` per run.
3. **`store` vs `RunSetup.vfs` isolation:** Prompt Lua reads/writes the Engine-managed, FastTrack-checked `store`; Pack tools (`std`, `bash`) operate solely on the Host-supplied `RunSetup.vfs` (`runvil-harness/decisions/files-and-the-vfs.md`).

Below is a mechanism-by-mechanism breakdown of how Freehand actually implements its loop in code and concrete implementation approaches for Runvil.

---

## 1. Execution Interface, Timeouts, and Output Handling

### How Freehand Implements It

- **Single `bash` schema (`freehand/src/freehand/runtime/agent.py`, lines 273-321):** Exposes `bash(command, description, timeout_s?)` (`command` required in validator, `additionalProperties: False`). `timeout_s` defaults to `120` s (`bash_timeout_s` in `config.json`) and accepts `1..86400` s (up to 24 hours).
- **Real OS subprocess with process-group isolation (`agent.py`, lines 1490-1548):** Launches `bash -lc <cmd>` with `start_new_session=True`, `stdin=DEVNULL`, and combined `stdout`/`stderr` redirected directly to `log/outputs/t{turn:03d}_c{k}.txt`. On timeout or `Agent.cancel()`, `os.killpg(p.pid, signal.SIGKILL)` terminates the entire process tree. Background jobs (`nohup CMD > LOG 2>&1 &`) remain supported when detached.
- **Spill-file + middle truncation (`agent.py`, lines 540-548, 1555-1570):** Reads at most 4 MB from the output file (2 MB head + 2 MB tail), then middle-truncates to `tool_output_max_chars` (default `40000`), embedding the spill file path (`log/outputs/tNNN_cK.txt`) so the model can inspect omitted lines on demand.
- **Environment filtering (`freehand/src/freehand/runtime/shellenv.py`):** Supports `inherit` (`"all"`, `"core"`, `"none"`), `exclude` / `include_only` glob filters, default secret masking (`*KEY*`, `*SECRET*`, `*TOKEN*` when `ignore_default_excludes=False`), and explicit `set` overrides, always injecting `FREEHAND_SESSION`.
- **Host-side UI tailing (`freehand/src/freehand/control.py`, lines 470-509):** A background thread tails `log/outputs/` every 200 ms (up to 20,000 chars) to stream `tool_output` events to the UI without changing what the model receives.

### Current Runvil State

- `runvil-plugin-bashkit` (`runvil-plugin-bashkit/crates/plugin-bashkit/src/shell.rs`, lines 15-66) runs an in-process `bashkit` interpreter capped at `TIMEOUT_MS = 30_000` ms (`block_until_ms` clamps downward via `limit.min(TIMEOUT_MS)`), truncates output in the middle at `OUTPUT_CAP = 20_000` chars with a byte-count notice, creates a fresh stateless shell per call, routes all file reads/writes through `Effect::Vfs`, and runs without OS processes or network access.
- `runvil-plugin-std` exposes Cursor-matched file tools (`Read`, `StrReplace`, `Write`, `Delete`, `ListDir`) alongside `Shell`.

### Implementation Approaches in Runvil

| Approach | Scope & Crates | Trade-offs & Determinism |
|---|---|---|
| **1A. Lift `bashkit` timeout ceiling + spill truncated outputs to VFS** | `runvil-plugin-bashkit` (`shell.rs`, `pack.rs`) + optional `HostResources` config | **Zero Engine changes.** Replace `block_until_ms` clamping at `30_000` ms with `timeout_s` (default `120`, ceiling `86400` or Host-configured `max_timeout_s`). When output exceeds `20_000`-`40_000` chars, write the full output to `/@/outputs/tNNN_cK.txt` (or `/tmp/...`) via `ToolCall` VFS write and return the middle-truncated excerpt plus the VFS path. Preserves full replay determinism (`Effect::Vfs`). |
| **1B. Add `runvil-plugin-exec` for real OS / container execution** | New `runvil-plugin-exec` crate against `runvil-plugin-sdk` | **Required for real compilers, Python, `pdftotext`, GUI scripting, and `nohup` background jobs.** Runs `bash -lc` in a container or scoped directory, kills process groups on Unix (`setsid` + `killpg`) and Job Objects on Windows, filters env vars via `shellenv`-style policy, and registers `changes_files = true` + `survives_stop = false`. Trade-off: OS processes bypass `RunSetup.vfs` file-level effects unless wrapped in a FUSE/overlay mount, so replay relies on recorded `ToolCall` answers rather than `Vfs` receipts. |
| **1C. Dynamic tool offloading (`Dynamic Set`) with minimal prompt** | Prompt + `tools.offer_dynamic` (`runvil-harness/decisions/tools-and-packs.md`) | Expose only `bash/shell` (or `exec/bash`) in the `Static Set` (~350 prefix tokens) and move `std`, `web`, and `mcp` into `tools.offer_dynamic(...)` (`GetDynamicTools` + `CallDynamicTool`). Keeps prefix cost near Freehand's floor while preserving structured tools when the model explicitly chooses them. |

**Recommendation:** Pursue **1A** immediately for `bashkit`-based sandboxed runs (**high confidence** - removes the exact 30 s polling bottleneck identified in Freehand Section 5.4 with minimal code change), pair it with **1C** in benchmark/agent prompts (**high confidence** - already supported by `tools.offer_dynamic`), and introduce **1B** (`runvil-plugin-exec`) when targeting real-container tasks like Terminal-Bench or OSWorld (**medium-high confidence** - necessary because in-process `bashkit` cannot invoke OS binaries or background processes).

---

## 2. Model-Editable Working Memory (`transcript.json` vs `MessageList` + `/@/`)

### How Freehand Implements It

- **Native editable transcript (`agent.py`, lines 995-1065):** After every turn, `Agent.save_transcript()` atomically writes `transcript.json` (`{"items": [...]}`) in the active provider's native schema (`openai-responses`, `anthropic`, or `openai-chat`).
- **SHA-256 edit detection with tail preservation (`agent.py`, lines 1006-1048):** Checks `sha(transcript.json)` at turn start (`"before the call"`), right after tool execution (`"mid-turn"`), and inside compaction. On a mid-turn edit, Freehand computes `tail = self.items[self.saved_len:]` (the current turn's assistant tool calls and fresh tool results) and merges `self.items = edited_items + tail`, preventing the model's `transcript.json` edit from accidentally erasing the current turn's tool output.
- **Two-stage recovery (`agent.py`, lines 1003, 1017-1025, 1728-1763):**
  1. *Parse/type errors on disk:* Invalid JSON or non-dict items are ignored, `self.transcript_sha` updates to suppress repeated warnings, and a `[harness]` note informs the model.
  2. *API rejection protection:* `self.edited_pending` stays `True` until `call_model()` succeeds; while `True`, `save_transcript()` skips overwriting `.state/transcript.last_good.json`. If the provider rejects the edited transcript (HTTP 400, 422 content schema errors, or unpaired tool calls), Freehand restores `transcript.last_good.json`, logs `"transcript_revert"`, notifies the model, and retries. Separate recovery paths strip rejected images (`IMAGE_REMOVED`) or rejected reasoning blocks (`strip_reasoning`).
- **Opt-in auto-compaction (`freehand/src/freehand/runtime/compaction.py`):** Disabled by default (`enabled: False`). When enabled, triggers proactively above `min(threshold_tokens, window - 16384)` or reactively once on overflow (`HTTP 413` / `context_length_exceeded`), preserving the last `20,000` tokens across safe tool-call group boundaries and archiving the original transcript to `log/outputs/compaction-XXXX.json`.

### Current Runvil State

- `MessageList` (`runvil-harness/crates/runvil-internal/lua/src/messages.rs`) stores provider-agnostic `MessageRecord` entries in Rust, exposing `replace`, `prune`, and `clear` to Lua (blocked while `models.loop` is active).
- `compactors.rs` runs a deterministic pruning ladder (`meta.compact = "discard"`, completed tool-arg elision, old tool-output clipping) before falling back to an `infer` summary, triggering at `NEAR_LIMIT_PERCENT = 85` or overflow.
- `runvil-design/research/2026-12-04-design-vfs-agent-state.md` already proposes projecting append-only agent logs into `VFS` under `/@/agents/<ulid>/history.jsonl` and `/@/agents/<ulid>/archived/<id>`.

### Implementation Approaches in Runvil

| Approach | Mechanism | Replay, Cache & Complexity |
|---|---|---|
| **2A. Dedicated memory-editing tools (`context_prune` / `context_replace`) over `MessageList`** | Expose 1-2 Engine-mediated `dynamic` or built-in tools (or `tools.adhoc`-style internal handlers inside `models_loop::Machine`) that inspect `/@/history.jsonl` via `Read`/`Grep`/`Shell` and rewrite `MessageList` via `replace`/`prune` between rounds (at the same safe yield point as `Arrivals`). | **High replay safety, lowest parser risk.** Edits pass structural validation immediately (leading `Role::System` invariant, unique `tool_call_id` pairing, `Role::Assistant` + `Role::Tool` atomic units) and return inline validation errors to the model before dispatching `Effect::Chat`. Preserves `Effect::Chat.after`/`keep` delta logging cleanly. |
| **2B. Writable virtual `/@/transcript.json` overlay in `VFS`** | Project `MessageList` (in canonical Runvil JSON schema, omitting hidden internal fields or keeping them in a sidecar) to `/@/transcript.json` on `RunSetup.vfs` before each `ToolCall` batch and read it back via `MessageList` after the batch (merging trailing current-turn records like Freehand's `tail`, and keeping a `last_good` `Snapshot` until `Effect::Chat` succeeds). | **Closest UX to Freehand's single-tool thesis.** Requires resolving how VFS claims/effects represent an Engine-owned virtual file inside `RunSetup.vfs` (synthetic overlay mount in `VfsRef` that records `Vfs` writes in the run log) and converting `MessageRecord` <-> JSON cleanly. Needs Freehand's exact `edited_pending` + `last_good` guard so a bad edit rolls back on provider 400/422 errors. |
| **2C. Lua-orchestrated pipeline resets + tunable/opt-out 85% compaction gate** | In pipeline mode, keep `MessageList` model-immutable during `models.loop` and rely on section boundaries (`jump`/`call` + `store` checkpoints) for sawtooth context resets; in agent mode, expose `compaction` threshold/enable policy in `RunLimits` or `models.loop({ compact = "overflow_only" | "off" })`. | **Zero new tool surface.** Fits Lua-orchestrated pipelines directly, while single-section LLM-orchestrated agent prompts still gain mid-loop self-pruning from 2A or 2B. |

**Recommendation:** Keep **2C** as the baseline for Lua-orchestrated pipelines (where section boundaries already reset history), and for **LLM-orchestrated agent mode** combine configurable compaction opt-out with **2A** (or **2B** if you commit to a pure `Shell`-only surface). Specifically, **2A** fits Runvil's typed `Machine` and `Effect::Chat.after` logging much more cleanly than raw JSON file diffing (**high confidence** - avoids ambiguous JSON edits breaking tool-call pairing and keeps Engine replay deterministic), while **2B** can layer over `VfsRef` later using the `/@/` overlay design from `2026-12-04-design-vfs-agent-state.md` (**medium confidence** - requires careful tail-merging and rollback semantics matching `agent.py`).

---

## 3. Resource Metering (`status_line` Footer) - Agent Mode Only

### How Freehand Implements It

- **Exact format (`freehand/src/freehand/runtime/agent.py`, lines 1590-1596):** When `status_line` is enabled (default `True`), every loop iteration appends a trailing harness note:
  ```text
  [harness] turn {turn} | context {last_context_tokens:,}{ / window} tokens | total in {input_tokens:,} (cached {cached_tokens:,}) out {output_tokens:,}{ | $cost} | {elapsed_min:.1f} min elapsed
  ```
- **Token & cost accounting (`agent.py`, lines 1348-1387):** Normalizes provider usage (`input_tokens` inclusive of cached tokens, `cached_tokens`, `cache_write_tokens`, `output_tokens`), computes dollar cost via `pricing_per_token` config override -> built-in `PRICING` table -> synced `$FREEHAND_HOME/models.json` -> gateway-reported `usage.cost`, and omits `$cost` when `cost_known` is `False` (as well as `/ window` when `context_window` is unset).
- **Prompt-cache discipline (`freehand/src/freehand/runtime/providers.py`, lines 1170-1184):** Notes are appended at the end of the conversation (`developer`, trailing `system`, or `user` text) rather than mutating earlier system prompts or earlier messages, leaving prior prefix-cache breakpoints intact.

### When It Helps (and When It Does Not)

- **LLM-orchestrated agent mode (`chat.md` / single-section `models.loop`):** The model owns the full horizon, decides whether to keep running or wrap up, and decides when to prune context. Here the meter gives the model essential feedback.
- **Lua-orchestrated pipeline mode:** Lua owns the horizon, budgets, and section transitions, while each model turn solves a scoped step. Injecting turn/cost/elapsed lines into pipeline model turns adds prompt noise with zero benefit, so the meter must remain **off by default** and strictly opt-in.

### Current Runvil State

- `runvil-harness` already captures `CallMetrics` (`Usage` with `prompt_tokens`, `completion_tokens`, `total_tokens`, `cached_tokens`, `reasoning_tokens`, plus `ClientTiming.e2e_ms`) on `Completion` and `Event::AssistantReply` (`runvil-harness/crates/runvil-internal/types/src/metrics.rs`).
- `scheduler/chain.rs` already maintains `Chain::measured` (`UsageAnchor`) per model, and `Run::step` strictly forbids reading the wall clock (`Timestamp` enters only via `RunParams`).

### Implementation Approaches in Runvil

1. **Approach 3A - Opt-In Deterministic Loop Meter inside `models_loop::Machine` (Recommended for Agent Mode):**
   - Keep the default **off** (`meter = false`) so Lua-orchestrated pipelines are untouched.
   - When a single-section agent prompt opts in (`models.loop({ meter = true })` or prompt frontmatter `meter: true`), accumulate `total_prompt_tokens`, `total_cached_tokens`, `total_completion_tokens`, `cumulative_e2e_ms` (summed deterministically from `Completion.metrics.client.e2e_ms`, avoiding any wall-clock read inside the Engine), and optional `cumulative_cost_usd` (if `RunParams` or `ModelBinding` supplies per-token pricing rates, or `Usage` carries provider cost).
   - Before each `Effect::Chat` after turn 1, append the one-line meter footer to the trailing `Role::User` / `Role::Tool` content (or project it transiently on the wire without polluting `MessageList` history with accumulating status lines across turns).
   - **Why transient projection or replacing the prior footer matters:** Appending a fresh `[harness] turn N ...` user record on *every* turn leaves `N` stale status lines in history; projecting the meter line onto the final message at wire time (or replacing the previous meter note) keeps history clean while only invalidating the tail cache token.
   - **Confidence:** **High** - preserves pure deterministic replay from `Completion` and keeps pipeline prompts completely clean.

2. **Approach 3B - Lua-Driven Meter via `models.loop` / `messages` Metadata:**
   - Attach each round's `CallMetrics` to `assistant` records' `meta` field (`RecordView.meta`) and expose `sys.usage` in Lua. An agent prompt like `chat.md` that wants a meter drives rounds in Lua (`models.loop({ max_rounds = 1 })`) or reads `messages[#messages].meta` between turns.
   - **Trade-off:** Zero changes to `models_loop::Machine` wire formatting, though single-call multi-turn `models.loop()` cannot update the footer per tool round unless `max_rounds = 1` is used.
   - **Confidence:** **Medium** - natural if `chat.md` already loops in Lua, less ergonomic for autonomous multi-tool turns inside one `models.loop()` call.

---

## 4. Provider Format, Prompt Caching, and Multimodal Inspection

### How Freehand Implements It

- **Provider-native `transcript.json` (`freehand/src/freehand/runtime/providers.py`):** Stores `transcript.json` directly in OpenAI Responses, Anthropic Messages, or Chat Completions JSON shapes, switching between them via `convert()` on `/model` change (stripping reasoning/thinking blocks and remapping tool IDs).
- **Sliding Anthropic cache breakpoints (`providers.py`, lines 1205-1234):** Places `cache_control: {"type": "ephemeral"}` at the top level and at up to 3 previous turn ends (`agent.request_ends`), while keeping `transcript.json` clean of `cache_control` markers (`calltrace.py` strips/tracks breakpoints separately). When the model edits or drops recent turns/images, earlier breakpoints stay valid.
- **Zero-tool vision (`prompt.md`, `providers.py`, lines 1336-1380):** Models inspect screenshots by inserting native image blocks (`input_image`, `image_url`, or Anthropic `image`) into `transcript.json`. On Anthropic, `materialize_images()` even resolves `{"type": "image", "path": "..."}` lazily at wire send time, sniffing MIME type and substituting an error text note if the path is invalid or missing.

### Implementation Approaches in Runvil

1. **Keep Runvil's provider-agnostic `MessageRecord` IR instead of Freehand's multi-provider `transcript.json`:**
   - Freehand's native format forces `providers.py` to maintain three divergent schemas plus lossy `convert()` bridges (`to_responses`, `chat_to_responses`, `to_anthropic`, `responses_to_chat`) and complex repair passes (`normalize_images`, `sendable`).
   - Runvil already delegates wire translation to `runvil-gateway` / `gateway-client` (`runvil-harness/decisions/models-and-conversations.md`), which keeps `MessageRecord`, `Run::step`, and deterministic replay uniform across all providers (**high confidence** - avoids duplicating provider-quirk translation inside the Engine).
2. **Adopt Freehand's sliding cache-breakpoint pattern in `gateway-client`:**
   - For Anthropic/Claude routes on the Gateway, inject `cache_control: {"type": "ephemeral"}` on the wire at the system block plus up to 3 prior turn boundaries (tracked on the request side without mutating `MessageRecord`), mirroring `Anthropic.cache_points()` (**high confidence** - directly improves cache hit rates after mid-horizon pruning/compaction).
3. **Add `ContentPart::Image` with VFS-path materialization (`materialize_images`):**
   - Extend `MessageRecord` content from plain string to structured parts (`Text` | `Image { vfs_path | base64_data, media_type }`) as planned in `runvil-harness/decisions/tasks-and-fanout.md`.
   - Materialize VFS image paths (`/@/...` or `/...` on `RunSetup.vfs`) via `Effect::Vfs` right before `Effect::Chat` dispatch (or inside an `inspect_image(path)` / virtual `transcript.json` mechanism), so the model can attach and later prune cropped screenshots without stuffing megabytes of base64 into `MessageList` permanently (**medium-high confidence** - fits `Effect::Vfs` + `VfsReceipt` cleanly and prevents base64 blobs from bloating replay logs).

---

## 5. Prompt Assembly, `<context>` Block, and Host Extensions

### How Freehand Separates Core vs Host

- **System prompt vs first-turn `<context>` (`freehand/src/freehand/prompt.md`, `session.py`, lines 1052-1075):**
  - The system prompt stays fixed at ~200 words (adding `DISPLAY_NOTE` in web/desktop and `INTERACTIVE_NOTE` in interactive mode, plus optional `progress.PROMPT` when `progress_updates=True`).
  - Dynamic environment metadata (`cwd`, `os`, `shell`, `date`, `git repository`), trusted `AGENTS.md`/`CLAUDE.md` files, `<skills>`, and `<mcp_servers>` are prepended to the **first user message**, not the system prompt.
- **MCP via CLI vs wire tools (`freehand/src/freehand/mcp.py`):** Freehand keeps MCP schemas out of the model's `tools` array, exposing `freehand mcp tools` and `freehand mcp call` through `bash` (backed by a per-server AF_UNIX daemon for stateful stdio MCP servers).
- **Host-side safety, snapshots, and hooks (`hooks.py`, `snapshots.py`, `control.py`):**
  - `hooks.py` runs user-only (`~/.freehand/config.json`) `on_session_start`, `pre_bash`, `post_bash`, and `post_turn` hooks via temporary files (avoiding pipe hangs from background children).
  - `snapshots.py` runs async git checkpoints in `~/.freehand/snapshots/` using `objects/info/alternates` and blocks `tool_bash` via `agent.tools_gate` until the checkpoint finishes.
  - `control.py` implements `steer` vs `queue` message delivery and `Agent.cancel()` via socket shutdown + `SIGKILL`.

### Mapping to Runvil

- **Prompt + `<context>` separation:** Runvil already supports this naturally: keep the prompt file's system block minimal and static (for prefix caching) and render environment/instruction context into the first `messages:user(...)` call via Lua (`args`, `sys`, `store`, or Host-provided `args`).
- **MCP:** Runvil's `tools.offer_dynamic` (`GetDynamicTools` + `CallDynamicTool`) plus `plugin-mcp`'s `mcp/get_dynamic_tools` and `mcp/call_dynamic_tool` already achieve Freehand's zero-prefix-bloat goal inside the sandbox without needing a local CLI binary (**high confidence** - works identically in memory-only VFS and remote hosts).
- **Hooks, Snapshots, and Steering:**
  - `RunControl::send` + `MAIN_ARRIVAL` round withdrawal (`runvil-harness/decisions/models-and-conversations.md`) already implement Freehand's live `steer` model without requiring WebSocket-specific provider endpoints.
  - `VfsRefBuilder::on_op` + `Policy` (`ModePolicy`) already provide Host-level pre/post interception for file operations; adding a Host-level `pre_tool_call` / `post_tool_call` hook seam in `Harness` (`harness-runner`) covers the remaining `bash` hook use cases cleanly without touching `runvil-engine`.
- **Optional `progress_updates` parity:** Freehand explicitly turns `progress_updates` **off** in headless/benchmark runs (`session.py:554-557`) and **on** in interactive UI sessions (`SILENT_RESPONSES = 5` or `SILENT_SECONDS = 60`, max 3 reminders per turn). Runvil should follow the same rule: keep autonomous runs completely free of progress nudges, and let interactive Hosts (`Workshop`) inject progress notes via `RunControl::send` only if configured by the UI (**high confidence** - avoids the Claude Code reminder-loop bloat documented in Freehand Section 5.3).

---

## 6. Recommended Implementation Roadmap for Runvil

1. **Phase 1 - Low-Risk Prompt & `bashkit` Fixes (Both Modes, Immediate):**
   - Author a canonical single-section agent prompt (or update `chat.md` / `prompts/freehand.md`) using `max_tool_iterations: 1000`, minimal descriptive prose, and `tools.offer('bash')` (optionally with `tools.offer_dynamic({'std', 'web', 'mcp'})`).
   - Lift `runvil-plugin-bashkit`'s hardcoded `30_000` ms `TIMEOUT_MS` ceiling to support model-specified `timeout_s` (`1..86400` s, default `120` s) and spill > 20-40K char outputs into `RunSetup.vfs` files instead of discarding the middle.
   - Make the `85%` `NEAR_LIMIT_PERCENT` auto-compaction trigger in `compactors.rs` configurable per `models.loop` call or `RunLimits` (`compact = "auto" | "overflow" | "off"`).

2. **Phase 2 - Opt-In Agent-Mode Meter & Image Parts (Short-Term):**
   - Add an **opt-in** per-turn meter footer in `models_loop::Machine` (`meter = true`, **off by default** so Lua pipelines stay unaffected) computed strictly from `Completion.metrics` (`Usage` + `ClientTiming.e2e_ms`) and optional `RunParams` pricing rates so replay determinism holds.
   - Add `ContentPart::Image` with VFS-path materialization (`Effect::Vfs`) before `Effect::Chat`, enabling visual inspection of cropped screenshots without permanent base64 transcript bloat.
   - Add sliding `cache_control` breakpoints in `gateway-client` for Anthropic routes.

3. **Phase 3 - Agent-Mode Self-Managed Memory & OS Execution Pack (Medium-Term):**
   - For single-section agent prompts, pair the `/@/` VFS projection design (`runvil-design/research/2026-12-04-design-vfs-agent-state.md`) with either a structured `context_prune` / `context_replace` tool or a writable `/@/transcript.json` overlay backed by `MessageList` snapshot/rollback on API 400/422 errors (mirroring Freehand's `edited_pending` + `last_good` + `tail` merge logic).
   - Build `runvil-plugin-exec` (process-group / Job-Object OS subprocess runner with `shellenv`-style env filtering) for real-container workloads where `bashkit`'s in-process interpreter is insufficient.

---

## 7. Critical Edge Cases from Freehand's Codebase to Guard Against

Every implementation in Runvil should explicitly carry over these hard-won edge-case guards visible in `freehand/src/freehand/runtime/agent.py`:

- **Protect recovery checkpoints across failed edits (`agent.py:1003, 1728-1737`):** Never overwrite the `last_good` `MessageList` snapshot until the next `Effect::Chat` succeeds; if the provider rejects the edited history with 400/422, auto-restore `last_good`, notify the model, and retry once.
- **Preserve the current turn's tail on mid-turn edits (`agent.py:1016, 1029`):** If a tool call mutates context mid-turn (when multiple tool calls or an assistant batch are in flight), append the in-flight assistant/tool records after the edited prefix rather than letting the edit erase the active turn.
- **Separate tool failures from run-ending errors (`agent.py:1508-1570`, `runvil-plugin-bashkit/src/pack.rs:67-70`):** Return timeouts, invalid arguments, and blocked-command notices to the model as tool output text so the model can adjust `timeout_s` or rewrite the command rather than crashing the loop.
- **Cap output bytes before encoding/truncation (`agent.py:1555-1568`):** Read only head+tail bounds from huge spill files (Freehand caps at 4 MB before 40K-char middle truncation) so a runaway `cat` or compiler dump never OOMs the Harness or Lua VM.
- **Avoid prefix-cache thrashing (`agent.py:1590`, `providers.py:1206-1234`):** Never insert meter lines or harness notes mid-prefix; either project the meter line transiently on the trailing turn or replace only the prior tail note.
