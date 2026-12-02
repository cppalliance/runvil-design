---
produced: 2026-12-02
title: "Modular Compaction Drivers, Stepped Deterministic Pruning, and Window-Tiered Summarization Across Agent Harnesses"
---

# Modular Compaction Drivers, Stepped Deterministic Pruning, and Window-Tiered Summarization

## Bottom Line

Context compaction in agent harnesses works best when structured as a stepped pipeline where cheap, deterministic in-memory passes run first and an LLM `infer` summary runs only as the last resort:

1. **Avoid LLM inference whenever deterministic pruning suffices - on both small and frontier models.** On SWE-bench Verified (`n = 500` per cell), deterministic observation masking beat or tied LLM summarization on `Qwen3-Coder 480B` (`54.8%` vs `53.8%` solve rate at `$0.61` vs `$0.64`) and beat LLM summarization by `5.0` percentage points on `Gemini 2.5 Flash (thinking)` (`36.4%` vs `31.4%`), while a hybrid pipeline (deterministic masking first, LLM summary only when masking cannot fit the budget) beat raw context by `+2.6` points at `7-11%` lower cost than either method alone. On small open-weight models (`Qwen3.5-4B` and `Qwen3.6-35B-A3B` at `8k-32k` windows), Unsloth Studio's benchmarks found that LLM summarization actively degrades recall compared to deterministic argument elision and tool-output clipping.
2. **Use a soft proactive threshold (~85% of usable input) alongside a hard pre-dispatch wall (`100%` of usable input).** Relying solely on a fixed `8,192`-token reserve means a `200,000`-token window waits until `96%` fullness before compacting. Checking a soft `85%` threshold before dispatch - anchored on provider-reported token usage (`UsageAnchor`) plus the model's catalog `max_output` reservation - triggers compaction early enough to leave headroom for multi-tool turns, while falling through cleanly when a single uncompactable prompt sits between `85%` and `100%`.
3. **Require a minimum step size (`>= 15%` freed and `<= 75%` post-compaction usage) on deterministic rewrites.** Editing old messages by a few hundred tokens on every turn invalidates the provider's prefix cache on every turn. Requiring a deterministic rewrite to drop usage below `75%` of usable input and free at least `15%` amortizes prefix changes into infrequent steps, matching Claude Code's `clear_at_least` policy.
4. **Tier the last-resort summary driver by window size (`<= 32,768` vs `> 32,768` tokens).** When deterministic pruning cannot fit the conversation, small-window models (`<= 32k`) need a smaller kept tail (`20%` of usable input), a prompt byte budget scaled to the model's own context window, standing-instruction carry-forward, and a compact 5-heading handover rubric. Large-window models (`> 32k`) benefit from a larger kept tail (`min(25% of usable input, 20,000 tokens)`), incremental `<previous_summary>` merging, and cumulative `<file_activity>` tracking (`read` and `modified` paths).

```mermaid
flowchart TD
    Round[Loop round] --> Check{"Over 85% or max?"}
    Check -->|No| Send[Send to Gateway]
    Check -->|Yes| Step1[Prune discard]
    Step1 --> Step2[Elide old args]
    Step2 --> Step3[Clip tool output]
    Step3 --> Fits{"Under 75% goal?"}
    Fits -->|Yes| Rewrite[Rewrite list]
    Rewrite --> Send
    Fits -->|No| Tier{"Window <= 32k?"}
    Tier -->|Yes| Small[Small driver]
    Tier -->|No| Large[Large driver]
    Small --> Infer[Infer summary]
    Large --> Infer
    Infer --> Strip[Strip think]
    Strip --> Rewrite
```

---

## 1. Comparative Survey of Six Agent Harnesses

We inspected the compaction, token-budgeting, cut-point, and tool-truncation implementations across six harnesses and agent runtimes as of December 2026:

| Dimension | Claude Code (`2.1.329`) | Unsloth Studio (`unslothai/unsloth`) | Zed (`zed-industries/zed`) | Pi (`earendil-works/pi` `v1.7.0`) | OpenCode (`anomalyco/opencode`) | Continue (`continuedev/continue`) |
|---|---|---|---|---|---|---|
| **Token Accounting** | Last API usage + `chars / 4` delta | Conservative byte/char estimator (`1` tok/char non-ASCII, `2` chars/tok dense runs `>= 64`) | `input + cache_creation + cache_read + output` from last turn | `estimateProjectedContextTokens`: last valid `AssistantMessage.usage` + `ceil(chars / 4)`, invalidated by `context_edit` or `compaction` | Last measured prompt usage + `chars / 4` delta (`1,500` tok/image, `2,000` tok/PDF) | Model-aware tokenizer (`llamaTokenizer` / `gpt-tokenizer`) + `getAdjustedTokenCountFromModel` |
| **Output Reserve** | `min(max_output, 20_000)` | Explicit `reserve_tokens` per model | `compaction_input_capacity`: subtracts `max_output_tokens` from shared window | `reserveTokens = 16_384` (overridable via `compaction.modelOverrides`) | `max(0.15 * window, window >= 32k ? 16_000 : 0)` | `maxTokens` (default `35%` of window, capped at `64_000`) |
| **Auto-Compact Trigger** | `window - min(max_output, 20_000) - 13_000` (`167k` on `200k`, `83.5%`) | Per-request budget check before generation | `90%` of input capacity (`AutoCompactThreshold::Percentage(0.9)`), disabled when `< 80,000` | `contextTokens > contextWindow - reserveTokens` | `total >= ceiling` (`85%` of window or `window - 16k`) + background precompute | `contextLimit - maxTokens - min(max(maxTokens, 0.2 * (limit - maxTokens)), 15_000)` (`~80%`) |
| **Deterministic Pre-Passes** | Per-tool offload (`50k` -> `2k` preview); keep-recent tool clear (`clear_at_least: 20_000`, keeps last `5-12`) | `compact_completed_tool_arguments` (elides string args `>= 1024` chars, keeps `path`); `_clip_long_contents` (`1500` head + `400` tail chars); standing-instruction pin | `AUTO_OUTLINE_SIZE = 16 KB` tree-sitter outline fallback; `16 KB` terminal cap; `2,000`-char line cap | `ContextEditEntry` (`type: "context_edit"`) omission/masking; `50 KB` / `2,000`-line live `OutputAccumulator` | `recent-text.ts` clips tool outputs in kept tail to `1,250` chars | `compileChatMessages` drops oldest turn pairs while preserving final `toolSequence` |
| **Kept Verbatim Tail** | Preserved segment + up to 5 restored files (`5k` tokens each) | Opening instruction pair + recent turns within token budget | Up to `80,000` bytes (`~20k` tokens) of prior `Role::User` messages + pending prompt | `keepRecentTokens = 20_000` cut at non-`toolResult` boundaries; splits single long turns (`isSplitTurn`) | `keep = 15_000` tokens (`oldestToDrop`) | None in CLI full summary; last `toolSequence` in sliding window |
| **Summary Prompt Input Shrinking** | Head/tail truncation + deeper reactive pass dropping oldest groups | Bounded handover slice | `PreserveRequestPrefix` (cache-preserving) or `RebuildPrompt` | `serializeConversation` omits `thinking` and head-truncates tool results to `2,000` chars | 5-level progressive oldest-first shrink (`Full`, `OutputsClipped`, `OutputsRemoved`, `UserOnly`, `Omitted`) + `SHRINK_STEPS` (`0.85..0.35`) | `pruneLastMessage` loop drops messages from end until input fits `availableForInput` |
| **Summary Structure** | `<analysis>` scratchpad (stripped) + 9 sections with verbatim quotes in section 9 | 5 headings (`Goal`, `Instructions`, `Key facts`, `Work so far`, `Open items`) + `<carried_forward>` | 5 bullets (`Goal`, `State`, `Context`, `Next`, `Pitfalls`) | 6 sections (`Goal`, `Constraints & Preferences`, `Progress [Done/In Progress/Blocked]`, `Key Decisions`, `Next Steps`, `Critical Context`) + `<previous-summary>` + `<read-files>` / `<modified-files>` | 7 sections (`Objective`, `Requirements`, `Decisions`, `Work State`, `Next Move`, `Relevant Files`, `Important Context`) | 6 sections (`Conversation Overview`, `Active Development`, `Technical Stack`, `File Operations`, `Solutions & Troubleshooting`, `Outstanding Work`) |
| **Post-Summary Sanitization** | Strips `<analysis>` scratchpad; futility check (`< 20k` room above fixed prefix); failure & rapid-refill breakers | Strips `<think>...</think>` blocks; prompt-injection data-framing guard | Rejects empty trimmed summary; resets `context_usage = None` until next turn | `getSummarizationFailure` rejects `stopReason === "length"` and any response with `toolCall` blocks | Checks for `##` template headings and sends one `NUDGE` retry if missing | Injects `"Tool cancelled"` placeholders for incomplete tool calls |

---

## 2. Why Avoiding Inference Matters on Both Small and Frontier Models

Two independent bodies of empirical evidence point to the same design rule: **LLM summarization is the expensive last resort, and deterministic pruning should run first on every model tier.**

### 2.1 Frontier Models: Observation Masking vs LLM Summarization (SWE-bench Verified)

In [The Complexity Trap: Simple Observation Masking Is as Efficient as LLM Summarization for Agent Context Management](https://arxiv.org/abs/2508.21433) (`n = 500` SWE-bench Verified instances per cell), JetBrains Research compared raw context, deterministic observation masking (keeping tool calls and assistant reasoning intact while replacing old tool results beyond the most recent `K` turns with a short placeholder), and structured LLM summarization:

| Model | Raw Context | Deterministic Masking | LLM Summarization |
|---|---|---|---|
| `Qwen3-Coder 480B` | `53.4%`, `$1.29` | `54.8%`, `$0.61` | `53.8%`, `$0.64` |
| `Gemini 2.5 Flash` | `32.8%`, `$0.41` | `35.6%`, `$0.18` | `36.0%`, `$0.24` |
| `Gemini 2.5 Flash (thinking)` | `40.4%`, `$0.56` | `36.4%`, `$0.24` | `31.4%`, `$0.25` |
| `Qwen3-32B` | `17.0%`, `$1.12` | `15.0%`, `$0.55` | `16.0%`, `$0.50` |

Combining deterministic masking with last-resort LLM summarization (the hybrid configuration) improved solve rate by `+2.6` percentage points over raw context while lowering cost by `7-11%` compared to either strategy alone.

Three failure modes explain why premature LLM summarization hurts even frontier models:
1. **Smoothed-away failure signals (`13-15%` longer trajectories):** Summaries paraphrase failed tool attempts into neutral progress prose, causing the agent to repeat dead ends instead of pivoting.
2. **Unsourced summary claims:** In [Prune the Summary, Not the History](https://arxiv.org/abs/2610.20927) (Min and Chen), `83%` of post-compaction failures traced back to unsourced or over-generalized statements introduced by the summarizer.
3. **Prompt-cache invalidation and mid-turn latency:** Every summarization round pays an extra full-prefix model call (`5-25s` latency) and replaces the conversation prefix. When deterministic pruning frees a large chunk (`>= 15%` of usable input, bringing usage `<= 75%`), the agent avoids the summary call altogether and runs several more turns before the next compaction.

### 2.2 Small and Local Open-Weight Models (`8k-32k` Windows)

Unsloth Studio (`unslothai/unsloth` at `c4052051f488334b2a59d7488b69b70f02375163`, used strictly as a behavioral reference given its AGPLv3 license) benchmarked `Qwen3.5-4B` and `Qwen3.6-35B-A3B` across `8k`, `16k`, and `32k` context windows on multi-turn tool-use tasks:
- **Summarization loss on `4B-35B` models:** Small models acting as their own summarizer frequently drop exact file paths, CLI flags, or standing constraints when asked to fill out a heavy 9-section template, and sometimes try to answer the last user question inside the summary instead of producing a state checkpoint.
- **Deterministic savings dominate tool-heavy turns:** In coding and research loops, `70-85%` of context growth comes from two sources that do not need an LLM to compress:
  1. **Completed tool-call arguments:** Large string payloads inside `tool_calls[].arguments` (such as `store.write` or `store.str_replace` file contents) that have already executed.
  2. **Old tool-result outputs:** Large file reads, grep outputs, or page fetches from `3+` batches ago whose key facts the assistant already acted on in subsequent turns.

---

## 3. Source-Level Findings from Surveyed Harnesses

### 3.1 Pi (`earendil-works/pi`, `v1.7.0` at `cf563a48978ac0afc0b04b0873bd657d4d3fa0f2`)

Note: `badlogic/pi-mono` was transferred and renamed to [`earendil-works/pi`](https://github.com/earendil-works/pi) (`@earendil-works/*` packages).

- **Source files:**
  - [`packages/coding-agent/src/core/compaction/compaction.ts`](https://github.com/earendil-works/pi/blob/cf563a48978ac0afc0b04b0873bd657d4d3fa0f2/packages/coding-agent/src/core/compaction/compaction.ts)
  - [`packages/coding-agent/src/core/compaction/utils.ts`](https://github.com/earendil-works/pi/blob/cf563a48978ac0afc0b04b0873bd657d4d3fa0f2/packages/coding-agent/src/core/compaction/utils.ts)
  - [`packages/coding-agent/src/core/session-manager.ts`](https://github.com/earendil-works/pi/blob/cf563a48978ac0afc0b04b0873bd657d4d3fa0f2/packages/coding-agent/src/core/session-manager.ts)
  - [`packages/coding-agent/src/core/tools/truncate.ts`](https://github.com/earendil-works/pi/blob/cf563a48978ac0afc0b04b0873bd657d4d3fa0f2/packages/coding-agent/src/core/tools/truncate.ts)
  - [`packages/durable/src/harness/compaction.ts`](https://github.com/earendil-works/pi/blob/cf563a48978ac0afc0b04b0873bd657d4d3fa0f2/packages/durable/src/harness/compaction.ts)
- **Key mechanisms to adopt:**
  1. **Projection-aware usage anchoring (`estimateProjectedContextTokens` in `compaction.ts`, commit `466db0fecdc2`):** Uses the last valid `AssistantMessage.usage` plus `ceil(chars / 4)` for trailing messages, and invalidates the usage anchor whenever a `context_edit` or `compaction` entry appears after that assistant message. Runvil's `UsageAnchor` already enforces an even stricter version of this invariant by checking exact message prefix equality (`messages[..sent] == self.sent[..] && *reply == self.reply`).
  2. **Atomic tool-call cut points and oversized trailing tool-batch clamping (`findProjectedCutPoint`, commit `8bdcd4498a92`):** Never cuts on a `toolResult` message (`isCutPointMessage` is false for `toolResult`). When walking backward up to `keepRecentTokens`, if the trailing tool results alone exceed `keepRecentTokens`, `findProjectedCutPoint` clamps the cut to `cutPoints[cutPoints.length - 1]` (their preceding `assistant` tool-call message) rather than falling back to `cutPoints[0]`.
  3. **Mid-turn cutting (`isSplitTurn`):** When a single user prompt is followed by many tool rounds and overflows before a second user prompt arrives, cutting only at `Role::User` boundaries fails because there is only one user message. Allowing a cut at an atomic `ToolBatch` boundary inside a single user turn lets long multi-step tool loops compact mid-turn.
  4. **Cumulative file-operation tracking (`extractFileOpsFromMessage` in `utils.ts`):** Scans summarized tool calls for read and modified file paths and attaches `<read-files>` and `<modified-files>` lists so the model retains exact file paths across compactions.
  5. **Incremental `<previous-summary>` merging (`UPDATE_SUMMARIZATION_PROMPT`):** When a prior compaction summary falls into the new summarization window, passes it inside `<previous-summary>` and instructs the model to merge newly completed items rather than writing a fresh summary that forgets earlier turns.

### 3.2 OpenCode (`anomalyco/opencode` at `dev`)

- **Source files:**
  - [`packages/core/src/session/compaction.ts`](https://github.com/anomalyco/opencode/blob/dev/packages/core/src/session/compaction.ts)
  - [`packages/core/src/session/recent-text.ts`](https://github.com/anomalyco/opencode/blob/dev/packages/core/src/session/recent-text.ts)
- **Key mechanisms to adopt:**
  1. **Percentage ceiling vs fixed floor (`calculateCeiling`):** Reserves `15%` of the window (`RESERVE_SHARE = 0.15`), applying a `16,000`-token minimum reserve only when `window >= 32,000`.
  2. **Progressive 5-level oldest-first transcript shrinking (`flattenAndDropOldest`):** Instead of crudely dropping old turns as soon as the raw transcript exceeds the summary prompt budget, OpenCode degrades exchanges from oldest to newest across 5 levels until the serialized transcript fits:
     - Level `0` (`Full`): full record representation (capped per record).
     - Level `1` (`OutputsClipped`): tool results clipped to head + tail excerpts.
     - Level `2` (`OutputsRemoved`): tool results replaced with `"[tool output omitted]"`, tool-call arguments clipped.
     - Level `3` (`UserOnly`): only user messages and assistant text replies kept (tool batches omitted).
     - Level `4` (`Omitted`): oldest units dropped one by one (never dropping the newest unit in the window).

### 3.3 Zed (`zed-industries/zed` at `main`)

- **Source files:**
  - [`crates/agent/src/thread.rs`](https://github.com/zed-industries/zed/blob/main/crates/agent/src/thread.rs)
  - [`crates/agent_settings/src/agent_settings.rs`](https://github.com/zed-industries/zed/blob/main/crates/agent_settings/src/agent_settings.txt)
  - [`crates/agent_settings/src/prompts/compaction_prompt.txt`](https://github.com/zed-industries/zed/blob/main/crates/agent_settings/src/prompts/compaction_prompt.txt)
- **Key mechanisms to adopt:**
  1. **Output-limit-aware capacity (`compaction_input_capacity` in `thread.rs`):** Uses the model's catalog `max_output` metadata to reserve output capacity from the shared context window.
  2. **Concise 5-part handoff prompt (`COMPACTION_PROMPT`):** Requests `Goal`, `State`, `Context`, `Next`, and `Pitfalls` ("Write it so the next agent can act without re-asking the user. Be concise and well-structured").
  3. **Why Zed's `MIN_COMPACTION_CONTEXT_WINDOW = 80_000` is a cautionary lesson:** Zed disables automatic compaction below `80k` tokens because a heavy LLM summarization pass does not fit comfortably in small windows. By running deterministic pruning first and scaling the summary prompt budget and tail size to the window, Runvil can support automatic compaction cleanly down to `4k-32k` local models.

### 3.4 Claude Code (`2.1.329`) and Continue (`continuedev/continue`)

- **Source references:**
  - `runvil-design/research/2026-11-23-how-claude-code-compacts.md`
  - [`continuedev/continue` `core/llm/countTokens.ts`](https://github.com/continuedev/continue/blob/main/core/llm/countTokens.ts) and [`extensions/cli/src/compaction.ts`](https://github.com/continuedev/continue/blob/main/extensions/cli/src/compaction.ts)
- **Key mechanisms to adopt:**
  1. **Output reservation cap (`min(max_output, 20_000)`):** Claude Code subtracts `min(max_output, 20_000)` from the context window when `max_tokens` is not explicitly set, preventing models that advertise `max_output = 128,000` from reserving `64%` of a `200,000`-token window while still giving reasoning models `20,000` tokens of headroom instead of `8,192`.
  2. **Fixed-prefix / kept-tail futility guard:** If the non-summarizable records (`leading_system + pinned + tail`) already exceed the usable input window on a precheck overflow and deterministic pruning cannot shrink them, issuing an `infer` call is futile and should immediately return `Unchanged` so `models.loop` raises `context_exhausted`.
  3. **Reasoning / scratchpad tag stripping:** Strip `<think>...</think>` and `<analysis>...</analysis>` blocks from the summarizer's reply before storing the summary record, and reject a summary that is empty after stripping.

---

## 4. Full `GET /v1/models` Wire Metadata and Output Reservation Math

### 4.1 Propagating All `/v1/models` Fields Through `gateway-client`

`runvil-gateway` (`crates/gateway-api-types/src/metadata.rs`) already serializes the full model metadata onto every `GET /v1/models` entry, while `gateway-client` previously deserialized only `id`, `description`, `context`, `thinking`, and `provider`. Updating `gateway_types::ModelInfo` and `gateway-client`'s `ModelsListEntry` captures the complete wire contract at once:

- `id: ModelId`
- `kind: Option<ModelKind>` (`Chat`, `Embedding`, `Classifier`, `Speech`, `Transcription`, `Image`, `Video`)
- `description: String`
- `context: Option<NonZeroU32>`
- `thinking: Option<ThinkingMode>`
- `provider: Option<String>`
- `max_output: Option<NonZeroU32>`
- `default_temperature: Option<Temperature>`
- `images: bool`
- `parallel_tool_calls: bool`
- `effort_levels: Vec<String>`
- `default_effort: Option<String>`
- `adaptive_thinking: bool`
- `voices: Vec<String>`

On `ModelBinding` (which binds a chat-completion role), `max_output()` reads `self.catalog.as_ref().and_then(ModelInfo::max_output).or(self.max_output)` and forwards `max_output` in `render_info()`, matching `provider()`.

### 4.2 Output Reservation Formula (`binding_output_reserve`)

Given a model's `context: NonZeroU32`, the binding's explicit `max_tokens: Option<NonZeroU32>`, and the model's catalog `max_output: Option<NonZeroU32>`:

- Let `window = context.get()`.
- When `max_tokens` is `Some(cap)`:
  - If `max_output` is `Some(limit)`, `wanted = cap.get().min(limit.get())` (a completion cannot emit more tokens than the model's `max_output`).
  - Otherwise `wanted = cap.get()`.
- When `max_tokens` is `None`:
  - If `max_output` is `Some(limit)`, `wanted = limit.get().min((window / 4).max(8_192)).min(20_000)` (capping the default reservation at `20,000` tokens as Claude Code `2.1.329` does, so a `max_output = 4,096` model reserves `4,096`, a `max_output = 64,000` reasoning model on a `200k` window reserves `20,000` instead of `8,192`, and a `max_output = 128,000` model does not consume `64%` of a `200k` window).
  - If `max_output` is `None`, `wanted = (window / 8).min(8_192)` (preserving exact existing behavior when `max_output` is absent).
- Return `wanted.min(window / 2)`.

---

## 5. Runvil's Modular Compaction Architecture

### 5.1 Module Layout (`crates/runvil-internal/lua/src/compactors*`)

In accordance with `runvil-harness/AGENTS.md` (standard `foo.rs` + `foo/*.rs` layout with at least two child files when a child directory exists), `compactors` is organized into three files:

1. `crates/runvil-internal/lua/src/compactors.rs`:
   - `OverflowReason`, `UsageAnchor`, `output_reserve`, `binding_output_reserve`, `precheck`, `near_limit`, `estimate_tokens`.
   - `CompactionBudget` (`context: Option<NonZeroU32>`, `reserve: u32`), `WindowTier` (`Small` for `<= 32_768`, `Large` for `> 32_768` or `None`), `CompactionPlan` (`Unchanged`, `Rewrite(Vec<Arc<MessageRecord>>)`, `Summarize(SummaryPlan)`).
   - Top-level dispatcher `plan_compaction` and the two window-tiered drivers: `compact_small_window` and `compact_large_window`.
2. `crates/runvil-internal/lua/src/compactors/prune.rs`:
   - `RecordUnit` (`Single(Arc<MessageRecord>)` vs `ToolBatch(Vec<Arc<MessageRecord>>)`), `group_units`, `flatten_units`, `split_leading_system`.
   - `prune_discard`: removes `CompactHint::Discard` units while preserving any `ToolBatch` where at least one member has `CompactHint::Pin` (shared with `messages:prune()`).
   - `elide_completed_tool_args`: walks `ToolBatch` units outside the most recent `keep_recent_batches` (`2` on `Small`, `5` on `Large`) and replaces string JSON argument leaves `>= 1,024` bytes with `"[elided N bytes]"` while preserving path and identifier keys (`path`, `file_path`, `filepath`, `target_file`, `filename`, `id`, `name`).
   - `clip_old_tool_outputs`: clips `Role::Tool` text content in `ToolBatch` units outside the most recent `keep_recent_batches` when longer than `1,600` bytes to `800` head bytes + `"\n...[truncated N bytes]...\n"` + `400` tail bytes on valid UTF-8 character boundaries.
3. `crates/runvil-internal/lua/src/compactors/prompt.rs`:
   - `select_cut_point`: walks backward by `RecordUnit` up to `keep_recent_tokens` and at most `2` `Role::User` turns, clamping an oversized trailing unit to itself (Pi `8bdcd4498a92`) and falling back to mid-turn `ToolBatch` cutting when fewer than `3` user turns exist.
   - `partition_window`: separates `pinned` units, any prior `meta.summary == true` record (`previous_summary`), and `summarizable` units, and detects when the window holds only an already-compacted summary record with no new turns alongside it.
   - `extract_standing_instructions` (for `Small` windows) and `extract_file_activity` (for `Large` windows).
   - `summary_prompt_budget`: scales the `infer` prompt byte budget to `(usable_input * 2).clamp(2_400, 48_000)` when `context` is known and `48_000` when unbounded.
   - `serialize_for_summary`: applies OpenCode's 5-level progressive oldest-first shrinking (`Full` -> `OutputsClipped` -> `OutputsRemoved` -> `UserOnly` -> `Omitted`) so the transcript plus prompt prefix and trailing handover rubric never exceed `summary_prompt_budget`.
   - `build_handover_prompt`: places `SUMMARY_PROMPT_PREFIX` (`"Summarize this conversation:\n"`) and the `{role}: {excerpt}` lines first, followed by a concise trailing rubric (`SummaryProfile::Compact` vs `SummaryProfile::Detailed`, plus `<previous_summary>`, `<standing_instructions>`, or `<file_activity>` when present).
   - `sanitize_summary`: strips `<think>...</think>` and `<analysis>...</analysis>` blocks and rejects whitespace-only outputs.

### 5.2 Stepped Deterministic Ladder and Proactive `near_limit` Gate

Both `compact_small_window` and `compact_large_window` run the same stepped deterministic ladder before considering an `infer` call:

1. **Step 1 (`prune_discard`):** Drop `meta.compact = "discard"` units. If no summarizable records remain before the cut point, or if the projected token estimate shrank and now satisfies the post-compaction target (`<= 75%` of `usable_input`), return `CompactionPlan::Rewrite(records)`.
2. **Step 2 (`elide_completed_tool_args`):** Elide string leaves `>= 1,024` bytes on completed tool calls older than `keep_recent_batches`. If this reduces projected tokens by `>= 15%` of `usable_input` and brings projected tokens `<= 75%` of `usable_input` (or if no summarizable records remain after the cut), return `CompactionPlan::Rewrite(records)`.
3. **Step 3 (`clip_old_tool_outputs`):** Clip `Role::Tool` outputs `> 1,600` bytes older than `keep_recent_batches` to `800` head + `400` tail bytes. If the combined deterministic steps reduce projected tokens by `>= 15%` of `usable_input` and bring projected tokens `<= 75%` of `usable_input` (or if no summarizable records remain after the cut), return `CompactionPlan::Rewrite(records)`.
4. **Step 4 (`Summarize` via `infer`):** Run `select_cut_point`, check fixed-tail futility (`leading_system + pinned + tail <= usable_input`), build the tiered handover prompt (`SummaryProfile::Compact` for `Small`, `SummaryProfile::Detailed` for `Large`), and return `CompactionPlan::Summarize(plan)`.

In `prepare_chat` (`crates/runvil-internal/runtime/src/execute/scheduler/chat.rs`), after the hard `precheck` (`count + reserve > context`), `near_limit` checks whether `count > (context - reserve) * 85 / 100` and `has_compactable_work` is true (either a deterministic `Rewrite` shrinks `estimate_tokens`, or at least `512` tokens of summarizable history exist before the kept tail). When both hold, `prepare_chat` triggers compaction before sending the round to the Gateway; when `has_compactable_work` is false, the request goes out to the Gateway unchanged.

---

## 6. Verification and Test Matrix

| Layer | Test Coverage |
|---|---|
| `gateway-client` (`catalog.rs`, `request.rs`, `transport/tests/catalog.rs`) | Deserializes all `/v1/models` wire fields (`kind`, `max_output`, `default_temperature`, `images`, `parallel_tool_calls`, `effort_levels`, `default_effort`, `adaptive_thinking`, `voices`), rejects zero `max_output` and invalid `default_temperature`, and forwards `max_output` through `ModelBinding`. |
| `runvil-lua` (`compactors-tests-prune.rs`) | `group_units`, `prune_discard`, `elide_completed_tool_args` (preserving `path` keys, eliding `>= 1,024`-byte leaves), `clip_old_tool_outputs` (UTF-8 boundary safety, keeping recent `K` batches), and stepped `CompactionPlan::Rewrite` stopping at the earliest sufficient deterministic step on both `Small` and `Large` tiers. |
| `runvil-lua` (`compactors-tests-prompt.rs`) | `select_cut_point` (token-bounded user-turn cuts, oversized trailing batch clamping, mid-turn `ToolBatch` cuts on single-prompt tool loops, idempotence on lone `meta.summary` records, fixed-tail futility check), 5-level progressive `serialize_for_summary`, `SummaryProfile::Compact` vs `Detailed`, `<previous_summary>` / `<standing_instructions>` / `<file_activity>`, and `sanitize_summary` (`<think>` / `<analysis>` stripping). |
| `runvil-runtime` (`execute/tests/compaction.rs`, `precheck_anchor.rs`) | End-to-end deterministic skip-`infer` `Rewrite` in `models.loop`, proactive `85%` `near_limit` compaction on large windows, uncompactable `85%-100%` prompts passing through without `context_exhausted`, single-turn multi-tool-batch summarization, and `<think>` tag stripping on `infer` replies. |


