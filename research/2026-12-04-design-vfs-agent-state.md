<!-- sources: 2026-12-03 Kirill-Vinnie Huddle (04:50-06:36 PT); 2026-12-03 Huddle Shared Code Board; cppalliance/runvil-harness#101 ("Incorporate self-modifying harness study results") -->

# Unified Design Report: VFS-Projected Agent State, Context Offloading, and Replay

## 1. Bottom Line Up Front (Executive Synthesis)

**Status posture:** Every path, schema, and API signature below captures the current working exploration from the 2026-12-03 Kirill-Vinnie design huddle and shared code board, reconciled against the live `runvil-harness`, `gateway-client`, `runvil-plugin-api`, `runvil-plugin-std`, `runvil-plugin-bashkit`, `runvil-workshop`, and `runvil-design` repositories. Treat each choice as the current working answer, open to revision as benchmark prototypes report back.

### The Unifying Answer ("What Is the Elegant Underlying Abstraction?")

**Run state is an append-only per-agent SQLite log projected back into the run's Virtual File System (`VFS`) under a reserved synthetic root (`/@/`).**

Six problems that look separate at first - **Store**, **Virtual File System**, **Replay**, **Sub-Agent History**, **Compaction**, and **Tool Result Offloading** - collapse into one mechanism when durable run data is stored once by the **Host** and exposed to the **Engine**, the model, and the Workshop UI as ordinary virtual paths:

1. **One durable backing store per agent session:** Each agent tab in Workshop (or run in a CLI **Host**) writes append-only records to its own SQLite/Turso file (`~/.runvil/<workspace-name>/agents/<ulid>.agent.sq`), keyed by chronological ULID and hierarchical `task_id` (`"0"`, `"0.2"`, `"1.2.3"`).
2. **One reserved synthetic VFS namespace (`/@/`):** A `runvil_vfs::Vfs` overlay projects those SQLite databases and built-in documentation into synthetic directories (`/@/agents/<ulid>/...` in Workshop, flattened `/@/subagents/` and `/@/archive/` in a single-agent CLI **Host**, plus `/@/docs/runvil/...`). Directory entries attach human/model-readable descriptions (`Entry.description`) so listing `/@/` teaches the model what each directory holds.
3. **Existing file and shell tools do all retrieval:** Rather than spending model attention on dedicated history, memory, or transcript-search tools, the model inspects compacted turns, spilled tool outputs, sibling chat transcripts, and Runvil docs through the **Pack** tools it already has (`std/read`, `std/dir`, `std/glob`, `std/grep`, and `bash/shell` with `jq`/scripts).
4. **Pointers replace silent truncation:** When arrival-time tool-result offloading (`cppalliance/runvil-harness#101`) or built-in **Engine** compaction (`runvil-lua/src/compactors.rs`) cuts oversized data out of active `messages`, it leaves behind a bounded preview plus a concrete `/@/...` VFS path pointer resolved against a **Host**-supplied agent home prefix (`RunSetup`).
5. **Opt-in system-prompt composition aligns model behavior:** Because models prioritize `System Prompt > User Message > Tool Result`, tool-specific reading contracts (such as `std/read` printing line numbers on every 10th line, caution when reading large `.jsonl` files, `/@/agents/` discovery, and `[Title](<ulid>)` citation syntax) attach as optional snippets on `gateway_types::ToolInfo` and **Host** configuration, assembled explicitly by prompts that opt in.
6. **Two projections from one log serve both humans and models:** Full-fidelity records (retaining thinking blocks, tool call IDs/arguments, and token metrics) power deterministic **Host** and UI replay (main tabs and clickable inline sub-agent cards), while the synthetic `.jsonl` VFS projection emits lean user prompts, assistant text, and tool exchanges tailored for model reading.

```mermaid
flowchart TD
    UnifiedConcept["VFS Run State"]
    HostContract["Host Storage"]
    EngineContract["Engine Context"]
    UiContract["UI & Replay"]
    TursoDb["ULID SQLite DB"]
    VfsOverlay["/@ VFS Overlay"]
    Compactor["Cut & Spill"]
    SysPrompt["Tool SysPrompt"]
    StdTools["Read Grep Bash"]
    UiLinks["Links & Cards"]

    UnifiedConcept --> HostContract
    UnifiedConcept --> EngineContract
    UnifiedConcept --> UiContract
    HostContract --> TursoDb
    HostContract --> VfsOverlay
    EngineContract --> Compactor
    EngineContract --> SysPrompt
    EngineContract --> StdTools
    UiContract --> TursoDb
    UiContract --> UiLinks
    VfsOverlay --> StdTools
    Compactor -->|"VFS pointer"| VfsOverlay
```

---

## 2. Shared Code Board & Interlocking Parts Fact Sheet

During the huddle, Vinnie and Kirill mapped out the following concrete artifacts on the shared board to test how the pieces lock together:

| Interlocking Part | Shared Board Sketch | Role in the Unified Architecture | Current Repo Baseline |
|---|---|---|---|
| **1. Store & Real FS** | `~/.runvil/<workspace-name>/agents/1098351385.agent.sq` (`wg21-work`, `beast-project`); ad-hoc `~/Desktop/12345.agent.sq` | Append-only Turso/SQLite file per agent tab; ULID filename sorts chronologically and moves cleanly across workspace `agents/` directories | `workshop-run-log` writes all runs into one shared `<state_dir>/harness/runs.db`; `.rvwork` stores workspace grants and UI layout in Turso (`workshop-workspace`) |
| **2. Virtual File System (`/@/`)** | `/@/agents/`, `/@/agents/<ulid>/subagent/1.jsonl`, `/@/agents/<ulid>/archived/1.jsonl`, `/@/docs/runvil/{language,workshop}/*.md`; CLI flattened `/@/subagents/`, `/@/archive/` | Reserved synthetic VFS root backed by Rust `Vfs` overlays with `Entry.description` directory comments surfaced in `Glob`, `ListDir`, and `bashkit`'s `ls` | `runvil-vfs` supports longest-prefix `Router` mounts and `Entry.description`; `STORE_MOUNT` uses `/_runvil/store` and Workshop's demo flag uses `/_runvil/language-guide` |
| **3. Replay** | Restore main agent tabs on workspace reopen + miniature replay popup when clicking a sub-agent card | Rebuilds UI chat state (including thinking blocks and token metrics) from the agent's `.agent.sq` database | `Conversation` replays live sessions from RAM (`workshop-agents`); disk replay from `RunLog` into Engine/UI is still unbuilt |
| **4. Sub-Agent History** | `/@/agents/<ulid>/subagent/1.jsonl` + `SELECT * FROM HISTORY WHERE SUBAGENT_ID="1.2.3"` + live scrolling UI card | Lets parent/future runs inspect condensed child transcripts via VFS and lets users click sub-agent cards in Workshop UI | `workshop-run-log` already records `records.task_id` (`"0"`, `"0.2"`, `"0.2.1"`); `/agents/ws` currently streams child content flat into the main session stream |
| **5. Tool Result Offloading** | `"Here are the first 4,000 characters of the tool results, get the rest from the file /@/agents/1098351385/archived/1.jsonl"` | Spills oversized incoming tool outputs to VFS when context headroom tightens (`runvil-harness#101`) and substitutes a preview + VFS pointer | `scheduler/tool_call.rs` currently appends full `ToolOutput.text` directly into `messages` (`plugin-std` `Read` caps single reads at `100 KB` and `bash/shell` caps at `20,000` chars) |
| **6. Compaction Cuts** | Cut older `messages` units and leave a VFS pointer to the archived transcript/segment | Connects the built-in Rust compactor (`runvil-lua/src/compactors.rs`) to durable VFS history so compacted detail stays recoverable | `compactors.rs` runs a 3-step deterministic prune ladder + window-tiered `infer` summary in memory, leaving inline `[elided]`/`[truncated]` markers |
| **7. System Prompt Composition** | `ToolInfo` system-prompt snippet + Lua `messages:system(tools.system_prompt)` / `tools.get("std/read").system_prompt` + `<system-prompt>Agent transcripts are located in the directory /@/agents/</system-prompt>` | Delivers high-priority tool and VFS usage rules (`Read` every-10th-line numbers, large-JSONL care, citation links) only to prompts that offer those tools | `gateway_types::ToolInfo` is unified across all repos (`description`, `input_schema`, hints); `chat.md` has a single commented-out `messages:system(...)` line |
| **8. Workspace Roots** | Workspace bookkeeping (`~/.runvil/<workspace-name>/`) vs source directories (`WG21`, `Beast`); initial full-permission posture | Separates Workshop metadata/databases from user source trees; defers sandboxing so file access and VFS design are solved one step at a time | `workshop-workspace` stores canonical `grants` in `.rvwork`, while `server/src/agents.rs` launches runs with an empty `MemoryBackend` (`VfsRef::default()`) |
| **9. UI Citations & Links** | `[<=6-word title](<ulid>)` rendered with a chat icon; workspace file path links; external browser links | Intercepts clicks in Workshop's TypeScript chat renderer to open transcripts, workspace files, or external URLs | `markdown-render.ts` emits raw `<a href="...">`; Tauri `navigation.rs` opens external `http(s)` in the OS browser and allows loopback paths |

---

## 3. Working Hypotheses vs Open Questions & Prototype Gates

### 3.1 Current Working Hypotheses (Aligned Direction, Open to Change)

- **File-first memory model:** Agent history, sub-agent logs, offloaded tool outputs, and built-in Runvil docs appear as files and directories under `/@/`, queried with `std` and `bash` tools rather than dedicated history or search tools.
- **Reserved `/@/` synthetic root:** Leading `/@/` marks synthetic **Host** and **Harness** mounts that stay disjoint from real OS paths on Windows, macOS, and Linux.
- **Per-tab ULID SQLite databases:** Each Workshop agent tab owns one append-only SQLite/Turso database named `<ulid>.agent.sq` inside `<workspace-bookkeeping-dir>/agents/`. ULID prefixes sort ascending by creation date for backup/cleanup and remain globally unique when a user copies or merges `.agent.sq` files from two workspaces into a third workspace's `agents/` folder.
- **Host-supplied VFS agent prefix:** The **Host** configures each **Harness** run with its VFS home path - e.g. `/@/agents/<ulid>/` in Workshop (where many sibling agents coexist) versus `/@/` in a single-agent CLI **Host** - and both the **Engine** (for offload/compaction pointers) and Lua prompts (for system-prompt wiring) can read that path.
- **Bookkeeping directory vs granted source roots:** A workspace's bookkeeping directory (`~/.runvil/<workspace-name>/`) holds `agents/*.agent.sq` and workspace state, kept distinct from the user's source directories. Initial implementation mounts real directories with full permissions first, isolating sandboxing as a separate follow-on layer.
- **Explicit system-prompt assembly:** Tool-level behavioral instructions live on `ToolInfo` and enter `messages:system(...)` only when a prompt opts in via Lua, preserving clean unpolluted prompts for narrow non-interactive workflows (such as batch analysis prompts).
- **Dual fidelity split (Replay vs VFS Transcript):** The SQLite database records complete execution fidelity (including `Thinking` blocks and `gateway-types` token usage/metrics) so **Host** UI replay restores the exact session, while the VFS `.jsonl` view projects user prompts, assistant prose, and tool calls/results for lean context consumption.

### 3.2 Open Tensions & Prototype Gates

1. **SQLite-to-`.jsonl` VFS backing representation (Kirill's immediate prototype):** How to serve random-access `Read` slices, `Grep` scans, and `bashkit` shell scripts (`jq`/Python) over append-only SQLite history at scale:
   - *Option A (Indexed structured rows):* Append-only table with precomputed `(offset, size)` columns for each rendered JSONL line (`SELECT * FROM history WHERE subagent_id = ? AND offset ...`).
   - *Option B (Append-only JSONL blob + structured index table):* Store both structured columns (for replay/queries) and an appended `.jsonl` blob (or byte-indexed table) for fast VFS byte/line reads.
   - *Option C (Line-aware VFS/tool interface or materialized cache):* Align synthetic file serving with `plugin-std` `Read`'s actual line-based `offset`/`limit` behavior and `16 MiB` full-scan cap (detailed in Section 6.1).
2. **Engine <-> Harness offload & compaction protocol:** Because `runvil-lua` and `runvil-engine` are pure sans-IO crates, what effect or VFS write convention lets arrival-time tool spilling and `compactors.rs` persist offloaded slices and mint `/@/.../archived/<id>` pointers deterministically across replay?
3. **Directory description propagation across the C Plugin ABI:** Extending `RvDirEntry` (`runvil-plugin-sys`) and `DirEntry` (`runvil-plugin-sdk`) plus `ListDir`, `Glob`, and `bashkit` `ls` formatting so `Entry.description` reaches model-visible tool outputs.
4. **Lua API ergonomics for `ToolInfo` system prompts:** Choosing between an offered-set aggregator (`tools.system_prompt()`), per-tool lookup (`tools.get("std/read").system_prompt`), or offering both.
5. **Batch scripting runtime over `/@/agents/`:** Whether `plugin-bashkit`'s built-in `jq` + `grep`/`awk` suffices for ranking large `.jsonl` transcripts outside context, or whether Workshop/bashkit should expose an embedded Python interpreter (such as `bashkit`'s optional `monty` Python mode or a sandboxed host runner).
6. **Multi-root real filesystem mounting in VFS:** Choosing between mounting all OS drives/volumes read-only with workspace grant directories read-write versus mounting only workspace grant directories under explicit VFS prefixes.
7. **Ad-hoc single-file sessions (`~/Desktop/12345.agent.sq`):** Deferred for initial directory-backed workspace delivery; if Workshop later opens standalone `.agent.sq` files outside a workspace, Workshop tracks those external paths in a **Host**-side table and mounts them into `/@/agents/<ulid>/` through the same VFS overlay trait.

---

## 4. Top-Down Analysis: From Unified Generalization to Leaf Primitives

Reading the architecture from the top down starts with a single generalization about what an agent harness does with state over time, then splits that generalization along repository boundaries into subsystems and concrete data structures.

### Level 0: The Generalization - Context Virtualization via VFS Projection

An LLM's active context window (`messages`) is small, expensive, and latency-sensitive, roughly analogous to CPU L1 cache. A real software session produces megabytes of durable history: main conversation turns, sub-agent explorations, 40,000-token tool outputs, and reference documentation.

Instead of inventing a custom database query language for the model, Runvil treats **active `messages` as bounded working memory** and **the run's `VFS` (`/@/`) as virtualized backing memory**:

- **Write path:** Every turn, tool result, sub-agent event, and spilled/compacted block appends once to the **Host**'s SQLite log (`<ulid>.agent.sq`).
- **Eviction path:** When a tool output arrives oversized or `messages` crosses the 85% `usable_input` compaction threshold, the **Engine** retains a compact summary or 4,000-character preview in `messages` together with the exact `/@/...` path of the full payload.
- **Fault-in / read path:** Whenever the model (or the user in a later chat) asks for omitted detail, a sub-agent's steps, or an older conversation, the model reads `/@/...` on demand with `std/read`, `std/grep`, `std/dir`, `std/glob`, or `bash/shell`, guided by directory descriptions (`Entry.description`) and tool-contributed system-prompt instructions.

```mermaid
flowchart TB
    L0["L0: VFS State"]
    C1["L1: Host-Harness"]
    C2["L1: Engine-Model"]
    C3["L1: Server-UI"]
    S1["S1: Workspace DB"]
    S2["S2: /@ Mounts"]
    S3["S3: Cut & Spill"]
    S4["S4: SysPrompt"]
    S5["S5: File Tools"]
    S6["S6: UI & Replay"]

    L0 --> C1
    L0 --> C2
    L0 --> C3
    C1 --> S1
    C1 --> S2
    C2 --> S3
    C2 --> S4
    C2 --> S5
    C3 --> S1
    C3 --> S6
```

### Level 1: Three Cross-Repository Architectural Contracts

Because Runvil enforces strict crate and repository boundaries (**Host** in `runvil-workshop`, **Harness** and **Engine** in `runvil-harness`, wire/model types in `gateway-client`, C contract in `runvil-plugin-api`, and **Plugin** tools in `runvil-plugin-*`), Level 0 decomposes into three clean contracts:

1. **Contract A (`Host <-> Harness` Storage & Namespace Contract):**
   - **Owner split:** The **Host** decides *where* agent databases and real directories live on disk (`~/.runvil/<workspace-name>/agents/<ulid>.agent.sq` vs a CLI single file) and *which* VFS mounts exist on `RunSetup.vfs`. The **Harness** and **Engine** stay agnostic to OS layout and receive only:
     - `recorder: Arc<dyn RunRecorder>` writing into that run's SQLite database.
     - `vfs: VfsRef` with the `/@/` synthetic overlays and real workspace directories already mounted.
     - An agent VFS base prefix on `RunSetup` (e.g. `"/@/agents/01J.../ "` in Workshop or `"/@/"` in a CLI **Host**), exposed both to the **Engine**'s compaction/spilling logic and to the prompt's Lua environment.
2. **Contract B (`Engine <-> Model` Context Budget, Pointer, and System-Prompt Contract):**
   - **Owner split:** The **Engine** owns `messages`, token accounting (`UsageAnchor`), arrival-time tool output spilling, and stepped compaction (`runvil-lua/src/compactors.rs`). Whenever the **Engine** withholds bytes from `messages`, it emits a deterministic pointer relative to the run's VFS base prefix (`/@/agents/<ulid>/archived/...` or `/@/archive/...`). Meanwhile, `gateway_types::ToolInfo` holds optional `system_prompt` guidance per tool so prompts can assemble high-priority system instructions (`messages:system(...)`) matching their **Static Set** and **Dynamic Set**.
3. **Contract C (`Server <-> UI` Replay & Artifact Navigation Contract):**
   - **Owner split:** `workshop-server` reads `<ulid>.agent.sq` to restore closed/reopened tabs and sub-agent transcripts over `/agents/ws` or `/_runvil/{*path}`, preserving `Thinking` blocks, tool arguments/outputs, and `CallMetrics`. `workshop-ui` renders live and replayed events, groups child task events (`task_id = "0.2"`) into expandable/clickable sub-agent cards, and intercepts markdown links (`[Title](<ulid>)` and workspace file paths) to open panels inside Workshop.

### Level 2 & Level 3: Six Subsystems Decomposed to Concrete Leaf Elements

#### Subsystem 1: Workspace Layout & Physical SQLite Store (`runvil-workshop`)
- **Workspace bookkeeping directory:** `~/.runvil/<workspace-name>/` (or user-saved workspace folder) containing workspace metadata/layout and `agents/`.
- **Per-agent database file:** `~/.runvil/<workspace-name>/agents/<ulid>.agent.sq` (Turso `=0.7.2`, append-only WAL database).
  - **Leaf identifier:** 26-character Crockford Base32 ULID (48-bit millisecond timestamp + 80-bit randomness), sorting lexicographically by creation time and merging across workspaces cleanly.
  - **Leaf tables (building on `workshop-run-log/src/log.rs`):**
    - `runs(run_id, agent, seed, flags, started_at, ended_at, status, final_text, error_code, error_message)`
    - `records(run_id, seq, task_id, task_seq, kind, effect_id, payload, at)` - where `task_id` (`"0"`, `"0.1"`, `"0.1.2"`) directly encodes main-agent versus nested sub-agent provenance, plus optional byte/line index columns or companion `archived` / `transcript` tables depending on Kirill's prototype.
- **Granted real-filesystem roots:** Canonical OS directories stored in `.rvwork`'s `grants` table (`workshop-workspace/src/workspace_file.rs`), mounted into `RunSetup.vfs` independently from the `~/.runvil/<workspace-name>/` bookkeeping tree.

#### Subsystem 2: Synthetic `/@/` VFS Namespace & Self-Describing Overlays (`runvil-vfs` + `Host`)
- **Reserved root:** `/@/` routed via `runvil_vfs::Router` (`VfsRef::builder().mount(...)` / `VfsRef::overlay(...)`).
- **Multi-agent Workshop VFS layout:**
  - `/@/agents/` (`description`: `"Agent conversation transcripts and offloaded tool outputs"`)
  - `/@/agents/<ulid>/` (`description`: session title or start timestamp + agent name)
  - `/@/agents/<ulid>/history.jsonl` (synthetic main-chain `task_id = "0"` model-facing transcript)
  - `/@/agents/<ulid>/subagent/<subagent-id>.jsonl` (synthetic child-task transcript for `task_id != "0"`)
  - `/@/agents/<ulid>/archived/<item-id>.jsonl` (or `.txt` - spilled tool outputs and pre-compaction segments)
  - `/@/docs/runvil/language/*.md` (`description`: `"Documentation for the Runvil prompting language"`)
  - `/@/docs/runvil/workshop/*.md` (`description`: `"Documentation for Runvil Workshop"`)
- **Single-agent CLI Host VFS layout:**
  - Flattened under `/@/`: `/@/history.jsonl`, `/@/subagents/<id>.jsonl`, `/@/archive/<id>.jsonl`, `/@/docs/runvil/...`.
- **Leaf trait surface:** `runvil_vfs::Vfs` and `runvil_vfs::VfsAccess` (`list`, `stat`, `read`, `read_range`, `exists`, `glob`) returning `runvil_vfs::Entry { name, stat, description: Option<String> }`.

#### Subsystem 3: Context Pressure Valve - Arrival Spilling & Compaction Cuts (`runvil-harness`)
- **Arrival-time tool-result offloading (`runvil-runtime/src/execute/scheduler/tool_call.rs`):**
  - Checks `ToolOutput.text.len()` against remaining context budget (`usable_input - current_estimated_tokens`) on arrival.
  - Writes oversized full payloads to `<agent_vfs_prefix>/archived/<seq_or_id>` and inserts a bounded preview (e.g. 4,000 chars) plus pointer text into `Role::Tool`:
    `"Here are the first 4,000 characters of the tool results; read the rest from /@/agents/<ulid>/archived/<id> using Read or Grep."`
- **Stepped compaction with pointers (`runvil-lua/src/compactors.rs`, `prune.rs`, `prompt.rs`):**
  - Stage 1 deterministic ladder (`prune_discard` -> `elide_completed_tool_args` -> `clip_old_tool_outputs`) at `85%` `usable_input` soft gate (`NEAR_LIMIT_PERCENT`).
  - Stage 2 `select_cut_point` + window-tiered `infer` summary (`Small <= 32k` vs `Large > 32k`), embedding `<agent_vfs_prefix>/history.jsonl` (or archived segment path) inside the summary block so every cut preserves a breadcrumb back to raw lines.

#### Subsystem 4: Modular System-Prompt Composition (`gateway-types`, `runvil-plugin-api`, `runvil-lua`)
- **Leaf metadata field:** `pub system_prompt: Option<String>` added to `gateway_types::ToolInfo` (`gateway-client/crates/gateway-types/src/tool.rs`), mirrored in `RvToolInfo` (`runvil-plugin-sys`) and `runvil_plugin_sdk::ToolInfo`.
- **Leaf Lua prompt API (`runvil-lua/src/tools.rs`):**
  - Per-tool handle property: `tools.get("std/read").system_prompt` -> `string | nil`.
  - Offered-set collector: `tools.system_prompt()` -> concatenates `system_prompt` snippets in deterministic tool order across the section's offered tools.
  - Agent VFS path accessor (e.g. `sys.agent_dir` or `var` / prelude helper) returning `"/@/agents/<ulid>/"` or `"/@/"`, plus **Host**-level guidance for `/@/agents/` transcript lookup and `[<=6-word title](<ulid>)` citations in `chat.md`.

#### Subsystem 5: Model Retrieval & Inspection Tools (`runvil-plugin-std`, `runvil-plugin-bashkit`)
- **`std/dir` (`ListDir`) & `std/glob` (`Glob`):** Walk `/@/` and render `Entry.description` comments inline beside directory names so a single `ListDir("/@")` or `ListDir("/@/agents")` reveals directory structure and purpose.
- **`std/grep` (`Grep`):** Regex search across `/@/agents/*/history.jsonl` or `/@/agents/<ulid>/archived/*` returning matching line numbers and snippets.
- **`std/read` (`Read`):** Line-windowed inspection (`offset`, `limit`) with `{number:>6}|` prefixes every 10th line.
- **`bash/shell` (`Shell`):** In-process `bashkit` scripts (`jq`, `grep`, `awk`, `sort`, `head`, `tail`, plus optional Python if enabled) scanning large `.jsonl` files inside the VFS and returning only a tiny ranked table into model context.

#### Subsystem 6: Workshop UI Replay, Sub-Agent Cards, and Link Routing (`workshop-server`, `workshop-ui`)
- **Tab persistence & session restore:** Dockview `AgentPanel` params (`ui/src/parts/agent/agent-panel.ts`) store `{ agentUlid }` in `.rvwork`'s `"layout"` key; reopening the workspace replays `<ulid>.agent.sq` (including `Thinking` and `CallMetrics`) into `AgentSessionService`.
- **Sub-agent inline widget:** `wire.rs` forwards `provenance.task` (`task_id`) and joins `Event::TaskStarted.tool_call_id` to the parent spawn tool call; `ui/src/parts/agent/` renders a dedicated sub-agent row (title, model badge, live 1-line scrolling status) whose click opens a miniature replayed transcript view for that `task_id`.
- **Delegated link router (`markdown-render.ts` + `ArtifactPath`):** Rewrites `<a href>` to `<a data-href>`, adds a chat-transcript icon on `<ulid>` links, opens internal transcripts and workspace source files directly in Dockview tabs, and routes `http(s)` links to the OS browser.

---

## 5. Bottom-Up Analysis: How Atomic Details Coalesce into One Concept

Analyzing the transcript from the bottom up starts with the raw implementation realities Vinnie and Kirill hit during coding and live experiments, then traces how those low-level constraints combine layer by layer until they converge back onto the same single abstraction.

```mermaid
flowchart BT
    D1["10th-Line Read"] --> M1["M1: SysPrompt"]
    D2["Sys Priority"] --> M1
    D3["ToolInfo Unify"] --> M1
    D4["ULID .agent.sq"] --> M2["M2: Dual Store"]
    D5["Think vs JSONL"] --> M2
    D6["Entry Comments"] --> M3["M3: /@ Overlay"]
    D7["/@ Host Prefix"] --> M3
    D8["Spill & Cut"] --> M4["M4: Pointers/UI"]
    D9["jq/Script Rank"] --> M3
    D10["UI Links/Cards"] --> M4

    M1 --> P1["P1: VFS Memory"]
    M2 --> P1
    M3 --> P1
    M2 --> P2["P2: One RunLog"]
    M4 --> P2

    P1 --> Apex["VFS Run State"]
    P2 --> Apex
```

### Layer 1: Twelve Concrete Atomic Implementation Details

1. **Every-10th-line `Read` output (`D1`):** To save prompt tokens, `plugin-std`'s `Read` (`runvil-plugin-std/crates/plugin-std/src/read/render.rs`) formats `{number:>6}|` on line 1 (when `offset > 1`) and every 10th line (`10|`, `20|`, `30|`). Models cannot reliably count unnumbered lines or distinguish prefixes from file text unless explicitly instructed.
2. **Trained instruction priority (`D2`):** Frontier and open-weight models enforce a strict training hierarchy: `System Prompt > User Message > Tool Result`. Behavioral invariants (how to interpret `Read` line numbers, avoiding `Read` context floods on huge `.jsonl` files, never naming raw tool IDs in prose, and formatting citation links) belong in `Role::System` to be obeyed reliably.
3. **Decoupled prompts + unified `ToolInfo` (`D3`):** Editing `chat.md` whenever a **Plugin** changes its output format couples prompts to specific tools, while non-coding prompts in `tools-public` offer completely different tool sets. Meanwhile, the new `gateway-types` crate now gives the entire stack a single `ToolInfo` struct (`gateway-client/crates/gateway-types/src/tool.rs`).
4. **ULID-named append-only `.agent.sq` files (`D4`):** Interactive users accumulate hundreds of agent tabs across projects (`wg21-work`, `beast-project`), archive or prune old sessions by date, and occasionally move session files from two workspaces into a combined workspace's `agents/` folder. Using a 26-char ULID stem (`<ulid>.agent.sq`) sorts files chronologically with `ls` and keeps IDs collision-free on merge, while append-only SQLite inserts avoid read-modify-write contention.
5. **Thinking-block & token-metric split (`D5`):** `gateway-types` now surfaces `Usage` / `CallMetrics` and reasoning deltas (`Thinking`). Reopening an agent tab or clicking a sub-agent card in Workshop requires restoring `Thinking` blocks and token counts, whereas feeding `Thinking` blocks into a parent or future model reading `/@/agents/<ulid>/subagent/1.jsonl` wastes tens of thousands of context tokens.
6. **VFS directory `Entry.description` metadata (`D6`):** Adding dedicated tools (`search_sessions`, `read_subagent`, `get_offloaded_output`) taxes the model's tool-selection attention on every round. `runvil_vfs::Entry` (`runvil-harness/crates/runvil-internal/vfs/src/stat.rs`) already includes `description: Option<String>`, allowing synthetic directories (`/@/agents/`, `/@/docs/runvil/language/`) to explain their own contents the moment a model lists them.
7. **Multi-agent Workshop vs single-agent CLI paths (`D7`):** Workshop hosts many concurrent and historical tabs (`/@/agents/<ulid>/...`), whereas a CLI **Host** runs a single prompt where an `agents/<ulid>/` wrapper adds noise (`/@/subagents/`, `/@/archive/`). Both **Host** shapes share the same **Harness** and **Engine**.
8. **Arrival-time tool spilling + compaction cuts (`D8`):** Two independent events evict text from `messages`: an incoming 40,000-token tool output arriving when context space is tight (`runvil-harness#101`), and `compactors.rs` pruning or summarizing older turns (`units[..cut_unit]`) at 85% `usable_input`. Empirical results from the `ext` self-modifying harness study show a measurable jump on long-horizon tasks when evicted text stays addressable via a VFS path pointer.
9. **Out-of-context `.jsonl` ranking via shell scripts (`D9`):** Live observation of transcript search showed the model running `Grep` first and then executing a short script to score `.jsonl` files and print only a 10-line summary table - keeping megabytes of raw `.jsonl` bytes inside tool execution memory and out of `messages`.
10. **Byte/line windowing over SQLite rows (`D10a`):** When the model inspects a match inside `/@/agents/<ulid>/history.jsonl` or `archived/1.jsonl`, it calls `Read` with `offset` and `limit` (such as `offset = -10` near the tail). The VFS overlay must satisfy both windowed reads and full-stream `Grep`/script reads in fast indexed or single-pass streaming time.
11. **Clickable UI citations & sub-agent cards (`D10b`):** When an agent answers "which chat discussed X?", raw UUID strings or unlinked repo paths frustrate the user. Formatted `[<=6-word title](<ulid>)` links with a chat icon, clickable workspace file links, and live sub-agent rows (title, model, 1-line activity ticker, click-to-open mini-replay) turn model references into direct Workshop navigation.
12. **Workspace bookkeeping vs granted source trees (`D10c`):** Mixing `.agent.sq` bookkeeping into user git repos pollutes source trees and breaks when two single-folder workspaces later share roots with a third multi-root workspace. Keeping workspace bookkeeping in `~/.runvil/<workspace-name>/agents/` cleanly isolates session state per workspace while real source folders mount separately.

### Layer 2: Coalescence into Four First-Order Mechanisms

When paired together, those twelve low-level constraints fuse into four self-contained mechanisms:

- **Mechanism 1 - Opt-In Tool & Host System-Prompt Composition (`D1 + D2 + D3`):**
  Attaching `system_prompt: Option<String>` to `gateway_types::ToolInfo` lets `plugin-std` ship its own `Read` line-number explanation and VFS reading discipline right beside `Read`'s schema, while prompts explicitly pull `tools.system_prompt()` (or `tools.get("...").system_prompt`) into `messages:system(...)` alongside **Host**-supplied `/@/agents/` and citation instructions. Tool rules stay coupled to the tool, prompt authors keep explicit control, and system-prompt priority is preserved.
- **Mechanism 2 - Dual-Projection Append-Only ULID Store (`D4 + D5 + D10a + D12`):**
  Storing one append-only `<ulid>.agent.sq` per tab inside `~/.runvil/<workspace-name>/agents/` gives each workspace isolated, chronologically sortable, movable session files. Inside each database, one append-only record log serves two projections: a **full replay projection** (including `Thinking` blocks, tool args, and `CallMetrics`) for **Host**/UI restoration, and a **lean `.jsonl` projection** (user, assistant prose, tool calls/results, indexed for windowed reads and stream scans) for model consumption.
- **Mechanism 3 - Self-Describing `/@/` VFS Overlays with Host-Relative Prefix (`D6 + D7 + D9`):**
  Mounting synthetic overlays under the reserved `/@/` root, propagating `Entry.description` through `ListDir`/`Glob`/`ls`, and passing the run's VFS base prefix (`/@/agents/<ulid>/` vs `/@/`) into `RunSetup` lets both Workshop and CLI **Host**s expose histories, sub-agents, archived outputs, and `/@/docs/runvil/` through the exact same `std` and `bash` tools (`Read`, `Grep`, `jq`/scripts).
- **Mechanism 4 - Pointer-Backed Context Pressure Valve & UI Deep-Linking (`D8 + D11`):**
  Both arrival-time tool output spilling and **Engine** compaction cuts write/reference `<agent_vfs_prefix>/archived/...` or `history.jsonl` and leave a preview + VFS path pointer in `messages`. On the human side, the exact same `<ulid>` and hierarchical `task_id` (`"0.2"`) drive clickable `[Title](<ulid>)` markdown links and expandable sub-agent mini-replay cards in `workshop-ui`.

### Layer 3 -> Layer 4: Two Pillars Converging into One Concept

Those four mechanisms merge into two architectural pillars:

1. **Pillar I - File-Native Context Virtualization (`Mechanism 1 + Mechanism 2 + Mechanism 3`):** Unbounded run, sub-agent, and workspace history accessed exclusively via self-describing `/@/` VFS files, existing `std`/`bash` tools, and opt-in system-prompt guidance.
2. **Pillar II - Single Run-Log Source of Truth Across Model and UI (`Mechanism 2 + Mechanism 4`):** One `<ulid>.agent.sq` log per agent powering Engine context pointers, cross-session model search, main-tab replay, sub-agent mini-replay cards, and clickable UI citations.

Together, Pillar I and Pillar II coalesce into the exact Level 0 thesis from Section 1: **Run state is an append-only per-agent SQLite log projected into the run's `/@/` Virtual File System.**

---

## 6. Codebase Ground-Truth Reconciliations (Critical for Fresh-Context Design)

Cross-checking the huddle and shared board against the live Rust and TypeScript repositories surfaces eight concrete code seams that directly govern how each piece gets built:

### 6.1 Line Offsets vs Byte Offsets in `plugin-std` `Read` (Shapes Kirill's Prototype)

- **Shared board assumption:** `read_file(offset="-1", chars="1000")` was sketched as a byte/character seek from EOF (`(LAST_OFFSET - 1000, LAST_OFFSET)`), making SQLite byte-offset math look awkward unless every row precomputes `(offset, size)`.
- **Live codebase reality (`runvil-plugin-std/crates/plugin-std/src/read.rs`, `read/window.rs`, `source.rs`):**
  1. `Read`'s schema (`schemas/read.json`) takes `path: string`, 1-based **line** `offset: integer`, and line `limit: integer`. `offset = -1` selects the **last line** (`total.saturating_sub(back) + 1`), and `offset = -10` selects the last 10 lines.
  2. Under the hood, `source.read_prefix(path, MAX_FILE_BYTES + 1)` calls `ToolCall::read_range(self, path, 0, 16_777_217)` - reading up to **16 MiB from byte 0** on every `Read` call, refusing files larger than `16,777,216` bytes, and splitting lines in memory.
  3. `Read` enforces `BYTE_CAP = 100_000` bytes per call. When a single JSONL line exceeds `100,000` bytes (for instance, a 40,000-token tool output serialized onto one JSONL line), `cut_first_line` truncates that line at `100 KB` and tells the model `Use offset={next} to continue` - which advances to the next line rather than reading bytes `100,001..` of the oversized line.
  4. `std/grep` (`plugin-std/src/grep.rs`) and `bash/shell` (`plugin-bashkit/src/files.rs`) likewise read synthetic files from byte `0` via `read_range(path, 0, 16_777_217)`.
- **Design reconciliation:**
  - **For offloaded tool outputs (`/@/.../archived/`):** Write each spilled tool output as its own plain-text / multi-line file (`archived/1.txt` or `archived/0001-<tool>.log`) rather than packing a 40,000-token multiline string onto a single `.jsonl` line. Multi-line archived files let `Read(offset, limit)` and `Grep` slice cleanly inside the `100 KB` cap (confidence: high - avoids `cut_first_line` unreachability on single-line 160 KB JSONL records).
  - **For `history.jsonl` / `subagent/<id>.jsonl` in Kirill's benchmark:** Measure both full-stream scans (`read_range(0, 16 MiB)` used by `Read`, `Grep`, and `jq`) and byte-range seeks (`read_range(offset, len)`). Precomputing `(byte_offset, byte_len)` per append-only SQLite row (or maintaining an appended `.jsonl` blob/table) serves arbitrary `read_range(offset, len)` slices in `O(log N)` SQL index lookups while also streaming byte `0..N` sequentially for `Grep` and `jq` (confidence: high - satisfies both byte-range VFS callers and full-stream scanners).

### 6.2 Propagating `Entry.description` Across the C `Plugin` ABI (`Glob`, `ListDir`, `ls`)

- **Shared board assumption:** VFS directory entries attach descriptions (`/@/agents/ ; holds agent transcripts...`) that automatically appear in `Glob`, `ListDir`, and `bashkit`'s `ls`.
- **Live codebase reality:**
  1. `runvil_vfs::Entry` (`runvil-harness/crates/runvil-internal/vfs/src/stat.rs`) already defines `pub description: Option<String>`.
  2. At the C **Plugin** boundary (`runvil-plugin-api/crates/runvil-plugin-sys/src/lib.rs`, `RvDirEntry`, 32 bytes) and safe wrapper (`runvil_plugin_sdk::DirEntry`), `harness-plugin-loader/src/file.rs` converts `VfsOutcome::Entries` by copying only `name` and `stat` into `RvDirEntry`.
  3. In `runvil-vfs/src/router.rs` (`RoutingAccess::list`), intermediate mount directories synthesized solely from child mount prefixes (such as `"@"` at `"/"`) construct `Entry` with `description: None`; mounting a root synthetic backend directly at `"/@"` lets `"/@"` supply descriptions for its children.
  4. `plugin-std`'s `ListDir` (`dir/render.rs`) formats `- {name}/`, `Glob` (`glob.rs`) outputs newline-separated file paths, and `bashkit`'s built-in POSIX `ls` reads standard `bashkit::DirEntry { name, metadata }`.
- **Design reconciliation:** Add `description: RvStr` to `RvDirEntry` in `runvil-plugin-sys` and `description: Option<String>` to `runvil_plugin_sdk::DirEntry`, render `# {description}` (or `; {description}`) beside directories in `plugin-std`'s `ListDir` (the primary directory discovery tool), and mount a root synthetic backend at `"/@"` whose `list("/")` supplies descriptions for `"agents"`, `"docs"`, `"subagents"`, and `"archive"` (confidence: high - `ListDir` owns tree browsing, whereas `Glob` returns clean path lists and POSIX `ls` outputs bare filenames for shell pipelines).

### 6.3 Batch `.jsonl` Ranking Scripts: `bashkit` `jq` Today vs Python

- **Huddle observation:** In live transcript search, the model used `Grep` followed by a quick Python script to score `.jsonl` transcripts and print the top 10 matches, keeping raw `.jsonl` contents out of context.
- **Live codebase reality (`runvil-plugin-bashkit/crates/plugin-bashkit/Cargo.toml`, `src/lib.rs`):** `plugin-bashkit` runs in-process `bashkit = "0.21"` over the run's `VfsRef` with `features = ["jq"]` enabled (`jq`, `grep`, `awk`, `sed`, `sort`, `uniq`, `head`, `tail`, `wc`), restricting execution to pure in-process `bashkit` builtins by crate invariant.
- **Design reconciliation:** In the system-prompt guidance for `/@/agents/`, explicitly note that `jq`, `grep`, and `awk` are available inside `Shell` over `/@/` right now for out-of-context `.jsonl` filtering and scoring; evaluate enabling `bashkit`'s embedded Python (`monty`) or a sandboxed Python **Pack** separately if `jq` proves limiting (confidence: high - `jq` + `Grep` works immediately on the existing VFS bridge using pure in-process Rust builtins).

### 6.4 Unifying Synthetic Prefixes (`/@/` vs `/_runvil/`)

- **Shared board sketch:** Reserved `/@/` holds `/@/agents/...`, `/@/subagents/`, `/@/archive/`, and `/@/docs/runvil/{language,workshop}/*.md`.
- **Live codebase reality:** `runvil-vfs` currently mounts per-run scratch memory at `STORE_MOUNT = "/_runvil/store"` (`runvil-harness/crates/runvil-internal/vfs/src/lib.rs`), and `workshop-server/src/agents.rs` mounts its compile-time doc experiment at `LANGUAGE_GUIDE_MOUNT = "/_runvil/language-guide"`. `VfsPath::canonicalize` (`runvil-vfs/src/path.rs`) already accepts `"/@"` segments cleanly.
- **Design reconciliation:** Consolidate model-facing synthetic mounts (`agents`, `subagents`, `archive`, `docs`) under `/@/` (retiring `/_runvil/language-guide` in favor of `/@/docs/runvil/language`), while deciding whether Lua's internal `store.*` mount (`/_runvil/store`) stays internal or moves under `/@/store` so `/@/` is the single synthetic prefix everywhere (confidence: medium - unifying under `/@/` removes a second magic prefix, pending check of prompts referencing `/_runvil/store`).

### 6.5 Transitioning `.rvwork` and `runs.db` to `~/.runvil/<workspace-name>/agents/<ulid>.agent.sq`

- **Live codebase reality (`runvil-workshop`):**
  1. `workshop-run-log` writes every run across all tabs into one `<state_dir>/harness/runs.db` keyed by integer `run_id`, and already records `records.task_id` (`"0"`, `"0.2"`, `"0.2.1"`) - matching the board's `SUBAGENT_ID = "1.2.3"` hierarchy.
  2. `workshop-workspace` stores workspace state in a `.rvwork` Turso file (`grants`, `meta`, `kv`), while `AgentPanel` (`ui/src/parts/agent/agent-panel.ts`) persists `{ instance?: string }` in Dockview `"layout"` and launches a fresh `"chat"` session on every reload.
- **Design reconciliation:** Move from one shared `runs.db` to one `RunLog` Turso file per agent tab at `<workspace-dir>/agents/<ulid>.agent.sq`, persist `agentUlid` in Dockview `AgentPanel` params inside `.rvwork`'s `"layout"`, and mount `<workspace-dir>/agents/` into `/@/agents/` for every run in that workspace (confidence: high - directly reuses `workshop-run-log`'s existing Turso schema and `task_id` column per tab).

### 6.6 Recording Full Fidelity for Replay vs Projecting Lean `.jsonl` for Models

- **Live codebase reality (`runvil-harness/crates/runvil-internal/runtime/src/execute/run.rs`):**
  - `RecordKind::Event` rows already capture `Event::Thinking` (reasoning text), `Event::AssistantReply`, `Event::AssistantToolCalls` (full `id`, `name`, `arguments`), and `Event::ToolResult`, while `EffectAnswer::Chat` currently serializes only `"model"`, `"finish_reason"`, `"reply"`, and tool call name strings.
- **Design reconciliation:** Record full `Completion` fields (including `reasoning_content`, tool call IDs/args, and `gateway_types::CallMetrics` / `Usage`) into `.agent.sq` so **Host** UI replay and deterministic **Engine** replay have complete data, and build the VFS `.jsonl` projector over the conversational turn events (`InboxMessage`, `AssistantReply`, `AssistantToolCalls`, `ToolResult`) (confidence: high - keeps one source of truth while giving both consumers their exact required shape).

### 6.7 Crossing the Sans-IO Boundary for Engine Compaction & Arrival Tool Spilling

- **Live codebase reality:** `runvil-lua` (`compactors.rs`) and `runvil-engine` are pure sans-IO state machines that step by yielding `Effect`s (`Effect::Store`, `Effect::Vfs`, `Effect::Chat`, `Effect::ToolCall`) to `harness-runner` (`effect_loop.rs`).
- **Design reconciliation:** Pass `agent_vfs_dir: Option<VfsPathBuf>` on `RunSetup` (defaulting to `None` for ephemeral embedded runs, `"/@/agents/<ulid>"` in Workshop, `"/@"` in CLI **Host**s).
  - **Arrival tool spilling** can execute right in the runtime/harness boundary (`scheduler/tool_call.rs` + `effect_loop.rs`) when `agent_vfs_dir` is present: before pushing an oversized `ToolOutput` into `messages`, write the full text to `<agent_vfs_dir>/archived/<call_seq>.txt` (via a journaled VFS write so replay reproduces the exact pointer) and deliver the 4,000-char preview + VFS path pointer into `messages`.
  - **Compaction pointers** in `compactors.rs` read `agent_vfs_dir` from **Engine** config: because `history.jsonl` is already recorded continuously ("record as we go", confirmed in the huddle at `[1:40:26]`), `SummaryPlan` and `clip_old_tool_outputs` can reference `<agent_vfs_dir>/history.jsonl` (or archived item paths) directly in deterministic pointer strings (confidence: high - recording continuously avoids dumping massive blobs mid-compaction).

### 6.8 Workshop UI Hyperlinks, Chat Icons, and Sub-Agent Mini-Replay Cards

- **Live codebase reality:**
  1. `markdown-render.ts` (`crates/workshop/ui/src/parts/agent/markdown-render.ts`) renders plain `<a href="...">`, which causes loopback-relative links to trigger webview navigation in `desktop/src/navigation.rs` rather than opening Dockview panels.
  2. `wire.rs` (`crates/workshop/server/src/agents/wire.rs`) filters `InboxMessage`/`RunSucceeded` to `task_id == "0"` and forwards child `Thinking`/`AssistantReply`/`AssistantToolCalls`/`ToolResult` stamped only with `section` and `turn`, folding sub-agent steps flat into the parent UI stream.
  3. `runvil-design/research/2026-09/2026-09-16-custom-url-links.md` already specifies `ArtifactPath`, `<a data-href="...">` delegated click handling, icon/label providers, and `GET /_runvil/{*path}`, while `runvil-harness` `Event::TaskStarted` includes `tool_call_id` to join a parent's spawn tool call to its child `task_id`.
- **Design reconciliation:** Include `task_id` on `AgentEvent` / `AgentDeltaFrame` over `/agents/ws` so `AgentSessionService` groups child events under the spawning `tool_call_id` as a live sub-agent card (title, model, 1-line ticker) backed by `task_id`-filtered replay from `<ulid>.agent.sq`, and wire `markdown-render.ts` `<a data-href>` interception to open `<ulid>` transcript citations (with chat icon) and workspace file paths directly in Dockview (confidence: high - builds directly on existing `Event::TaskStarted.tool_call_id` and the `ArtifactPath` spec).

---

## 7. Recommended Engineering Sequence (One Problem at a Time)

Following Vinnie's huddle rule to isolate variables and validate foundational assumptions first:

1. **Step 1 - Kirill's SQLite-to-VFS `.jsonl` Benchmark Prototype:** Build a standalone Rust prototype over Turso testing synthetic `.jsonl` + `archived/` serving (`read_range(0, 16 MiB)` full scans for `Grep`/`jq` and windowed line/byte reads for `Read`) across indexed rows vs blob+index vs real files, using realistic 50 MB multi-agent histories and 160 KB tool outputs (confidence: high - de-risks the single foundational performance unknown before touching public APIs).
2. **Step 2 - `Entry.description` Plumbing + `/@/` VFS Overlay & `RunSetup` Prefix:** Extend `RvDirEntry` / `DirEntry` with `description`, format directory descriptions in `plugin-std`'s `ListDir`, mount `/@/docs/runvil/...` and the prototype `/@/` agent overlay, and add the agent VFS home prefix to `RunSetup` + Lua prompt visibility (confidence: high - small, self-contained **Harness** and **Plugin** pass).
3. **Step 3 - `ToolInfo.system_prompt` & Opt-In Prompt Composition:** Add `system_prompt: Option<String>` to `gateway_types::ToolInfo` and `runvil-plugin-sdk`, populate `plugin-std` `Read`'s every-10th-line contract, expose `tools.system_prompt()` / `tools.get(...).system_prompt` in `runvil-lua`, and wire `chat.md` with `/@/agents/` and citation rules (confidence: high - `gateway-types` already unified `ToolInfo` across all crates).
4. **Step 4 - Arrival Tool Spilling & Compaction VFS Pointers (`runvil-harness#101`):** Wire arrival-time oversized `ToolOutput` spilling to `<agent_vfs_dir>/archived/` and append `<agent_vfs_dir>/history.jsonl` pointers into `compactors.rs` cuts (confidence: high - delivers immediate long-horizon accuracy gains for both CLI and Workshop **Host**s).
5. **Step 5 - Per-Tab `<ulid>.agent.sq`, Workspace Root Mounts, and UI Replay/Links in Workshop:** Switch `workshop-server` to `<workspace-dir>/agents/<ulid>.agent.sq`, mount workspace `grants` into `RunSetup.vfs`, persist `agentUlid` in Dockview tabs for full replay, add `task_id` sub-agent cards + mini-replay, and enable `data-href` link opening in `markdown-render.ts` (confidence: high - completes the end-to-end interactive Workshop loop).

*2026-12-03 07:49 - gemini-4-carbon*



