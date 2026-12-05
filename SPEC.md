# The RAI-C3 Protocol Specification (`rai-c3/0.1`)

**Status:** Draft v0.1  
**Origin:** Raiolabs — makers of **RAI-OS**, the autonomous swarm operating system  
**Acronym Meaning:** **RAI-C3** = **RAI** (RAI-OS / Raiolabs) + **C3** (**Command, Control, and Communications**)  
**Purpose:** A visual-first, grid-encoded execution and inter-agent communication protocol designed to eliminate instruction drift, enforce strict execution ordering, and enable deterministic handoffs across autonomous agent swarms (e.g., RAI-OS / Hermes).

---

## 1. The Meaning Behind RAI-C3 & Core Concept

Traditional multi-agent prompts rely on multi-page natural language instructions. As agents summarize and pass prose to one another, intent degrades ("telephone game"), steps execute out of order, and agents drift outside their assigned scope.

**RAI-C3** adapts the classic **C3 (Command, Control, and Communications)** framework to autonomous AI swarms by flattening a topologically ordered Directed Acyclic Graph (DAG) into a 2D merged-cell grid—visually inspired by tabular engineering recipe layouts (`rowspan` and `colspan`):

- **Command:** Every mission starts from an immutable, SHA-256 content-hashed **Master Blueprint** (`rai-c3/0.1`) owned by the Master Bot—defining *what* must be done with zero ambiguity.
- **Control:** Grid geometry (**Left-Edge Projection**), column barriers, preconditions, and gates deterministically enforce *exact execution order and scope*—preventing drift or premature actions.
- **Communications:** Agents never play prose "telephone." They execute on isolated mutable **Worker Execution Ledgers** (`rai-c3-ledger/0.1`), emitting typed cell artifacts and cryptographically linked child blueprints.

```text
+-------------------------------------------------------------------------+
| [P1] Global Precondition / Environment Setup (spans all columns)        |
+-------------------------------------------------------------------------+
| [P2] Global Invariant / Safety Boundary (spans all columns)             |
+---------------------------+--------+-------+-------+---------+----------+
| [R1] Input / Resource 1   | C1     |       |       |         |          |
+---------------------------+--------+  C2   |       |         |          |
| [R2] Input / Resource 2   |        |       |  C3   |         |          |
+---------------------------+ (wait) |       |       |   C4    |    C5    |
| [R3] Input / Resource 3   |        |       |       |         |          |
+---------------------------+--------+-------+       |         |          |
| [R4] Input / Resource 4   |    (wait)      |       |         |          |
+---------------------------+----------------+-------+---------+----------+
| [V1] Global Postcondition / Verification Gate (spans all columns)       |
+-------------------------------------------------------------------------+
       Inputs (Col 0)        Stage 1  Stage 2 Stage 3  Stage 4   Stage 5
                             (Left → Right = Strict Execution Order)
```

### Why the Grid Geometry Matters
1. **Top full-width rows (`preconditions`)** — Environment setup, invariants, and scope rules that MUST pass before Stage 1 begins and remain pinned for every agent.
2. **Column 0 (`rows`)** — Discrete inputs, context artifacts, files, or target lanes.
3. **Columns `1..M` (`cols`)** — Logical execution stages flowing strictly left-to-right.
4. **Vertical span (`rowspan`)** — Explicit scope and fan-in. An action cell consumes *only* the inputs/upstream outputs covered by its row span.
5. **Empty space (implicit)** — Wait / pass-through. Uncovered `(row, col)` coordinates mean "do not touch this lane yet."
6. **Non-overlapping cells in the same column** — Explicit parallelism. Agents may execute them concurrently without coordination chatter.
7. **Bottom full-width rows (`postconditions`)** — Final assertions, verification gates, and output handoff checks.

---

## 2. Two-Document Architecture: Master vs. Working Copy

To prevent state corruption and task drift across autonomous agents, **RAI-C3** strictly separates **Command** (the immutable blueprint) from **Communications/Execution** (the per-agent ledger):

| Document Type | Protocol Identifier | Owner | Mutability | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Master Blueprint** (`RaiC3Template`) | `rai-c3/0.1` | Master Bot / Orchestrator | **Immutable** (content-hashed) | Canonical source of truth defining inputs, order, spans, and gates. |
| **Worker Copy** (`RaiC3Ledger`) | `rai-c3-ledger/0.1` | Individual Worker Agent | **Append/State-Mutable** | Per-agent execution ledger tracking cell statuses, artifacts, evidence, and emitted child blueprints. |

### Immutability & Content Addressing
Every Master Blueprint is uniquely identified by its **`template_hash`**:
1. Serialize the Master Blueprint JSON in canonical form (UTF-8, object keys sorted lexicographically, no insignificant whitespace, per RFC 8785 / JCS).
2. Compute `SHA-256` over the canonical UTF-8 byte sequence.
3. Format as `sha256:<64-lowercase-hex-chars>`.

**Anti-Drift Invariant:** A worker agent MUST verify `sha256(canonical(template_snapshot)) == template_hash` before executing any cell and MUST NEVER alter `template_snapshot`.

---

## 3. Master Blueprint Structure (`rai-c3/0.1`)

### 3.1 Top-Level Fields
- `protocol` *(string, required)*: `"rai-c3/0.1"`
- `meta` *(object, required)*:
  - `id` *(string, required)*: Slug identifier (`^[a-z0-9][a-z0-9._-]{1,63}$`).
  - `title` *(string, required)*: Human-readable title.
  - `kind` *(enum, required)*: `"workflow"` | `"verification"` | `"remediation"`.
  - `version` *(string, required)*: SemVer string (e.g. `"1.0.0"`).
  - `description` *(string, optional)*: Brief summary (recommended <= 240 chars).
  - `tags` *(string[], optional)*: Classification labels.
  - `links` *(object, optional)*: Cryptographic linkage to paired blueprints (see Section 6):
    - `remediates_template_hash` *(string)*
    - `verifies_template_hash` *(string)*
    - `parent_run_id` *(string)*
- `preconditions` *(array, optional, default `[]`)*: Top spanning rows.
  - Each item: `{ id, directive, role?, gate?, required? }`
- `rows` *(array, required, minItems: 1)*: Ordered inputs (1-indexed by array position: `rows[0]` is Grid Row `1`).
  - Each item: `{ id, label, type?, source?, value?, metadata? }`
- `stages` *(integer or array, optional)*: Total column count or named column headers (`1..M`). If omitted, inferred from `max(cell.cols[1])`.
- `cells` *(array, required, minItems: 1)*: Action cells positioned on the 1-based grid.
  - Each item:
    - `id` *(string, required)*: Unique cell ID (e.g. `"C1"`).
    - `rows` *(`[int, int]`, required)*: Inclusive 1-based row range `[row_start, row_end]` where `1 <= row_start <= row_end <= len(rows)`.
    - `cols` *(`[int, int]`, required)*: Inclusive 1-based column range `[col_start, col_end]` where `1 <= col_start <= col_end`.
    - `action` *(string, required)*: Concise imperative verb/directive.
    - `role` *(string, optional)*: Agent capability/role assigned to execute this cell.
    - `params` *(object, optional)*: Structured execution parameters.
    - `output` *(object, optional)*: `{ name, type?, schema_ref? }` defining the artifact emitted to the cell's right edge.
    - `gate` *(object, optional)*: `{ assert?, max_retries?, timeout_sec?, on_fail? }` where `on_fail` is `"abort"` | `"retry"` | `"escalate"` | `"skip"`.
    - `refs` *(string[], optional)*: Explicit non-adjacent `cell.id` or `row.id` references (non-planar DAG escape hatch).
    - `notes` *(string, optional)*: Tight constraint note (max 280 chars to prevent prose creep).
- `postconditions` *(array, optional, default `[]`)*: Bottom spanning rows.
  - Each item: `{ id, directive, role?, assert?, emits_blueprint_kind?, required? }`

---

## 4. Geometric Dependency Derivation (Left-Edge Projection)

The protocol does **not** store a separate `edges` list that could fall out of sync with the visual box. Dependencies are derived deterministically from the grid geometry:

### 4.1 Grid Validity Rules (Must Hold Before Execution)
1. **Unique IDs:** All `preconditions[].id`, `rows[].id`, `cells[].id`, and `postconditions[].id` MUST be globally unique within the document.
2. **Bounds:** Every cell's `rows` MUST satisfy `1 <= row_start <= row_end <= len(rows)`, and `cols` MUST satisfy `1 <= col_start <= col_end`.
3. **No Overlaps:** No two distinct cells `A` and `B` may share any grid coordinate `(r, c)`.
4. **Valid Refs:** Every ID listed in `cell.refs` MUST exist, and if it refers to another cell `U`, `U.cols[1] < cell.cols[0]` (strictly earlier column, guaranteeing acyclicity).

### 4.2 Left-Edge Projection Algorithm
For any action cell `X` spanning `rows: [r_start, r_end]` and starting at column `c_start`:

1. Initialize `upstream_cells = set()`, `direct_rows = set()`.
2. For each integer row `r` from `r_start` to `r_end`:
   - Scan leftwards for `c` from `c_start - 1` down to `1`:
     - If there exists a cell `Y` occupying `(r, c)`:
       - Add `Y.id` to `upstream_cells`.
       - Stop scanning row `r` (only the nearest upstream cell on row `r` directly feeds `X`).
   - If no cell was found on row `r` to the left of `c_start`:
     - Add `rows[r - 1].id` to `direct_rows`.
3. For each explicit `ref` in `X.refs` (if present):
   - Add `ref` to `upstream_cells` (if a cell ID) or `direct_rows` (if a row ID).

**Result:**
- `X` is **ready** iff:
  1. All required `preconditions` have status `"passed"`, AND
  2. Every cell in `upstream_cells` has status `"done"`.
- The **input payload** provided to the agent executing `X` is *strictly* the set of artifacts emitted by `upstream_cells` plus the raw `direct_rows` (plus pinned `preconditions`).

### 4.3 Terminal Cells & Postconditions
A cell `T` is **terminal** if no other cell lists `T` in its derived `upstream_cells`.
`postconditions` become **ready** iff all terminal cells have status `"done"`.

---

## 5. Worker Execution Ledger (`rai-c3-ledger/0.1`)

When the Master Bot assigns a Master Blueprint to a worker agent (e.g., a Hermes agent in RAI-OS), it mints a **Worker Copy**:

### 5.1 Lifecycle States
- **Ledger status:** `initialized` → `running` → `completed` | `failed` | `aborted`
- **Precondition / Postcondition status:** `pending` → `running` → `passed` | `failed` | `skipped`
- **Cell status:** `pending` → `ready` → `running` → (`retrying` on error until green) → `done` | `failed` | `blocked` | `skipped`

### 5.2 Deterministic State Transition Rules
1. Only cells whose Left-Edge Projection dependencies are all `done` may transition `pending → ready → running`.
2. When a cell finishes, the worker writes:
   - `status: "done"`
   - `completed_at` (RFC 3339 UTC timestamp)
   - `output` (the artifact matching `cell.output`, or a content-addressed URI/hash)
   - `evidence` (concise proof/digest of execution)
3. If a cell encounters an error:
   - The barrier **locks**—downstream cells MUST NOT advance.
   - If `attempt < gate.max_retries` and `gate.on_fail == "retry"` (or adaptive recovery is enabled), the cell enters **`retrying`** (visualized as a **flashing red alert**), appends the failed approach to `strategies_tried[]`, increments `attempt`, and forces the agent to formulate and execute a **new strategy** until the cell passes and turns **`done` (green)**.
   - If retries are exhausted and `gate.on_fail == "escalate"`, mark cell `blocked` and notify the Master Bot without mutating downstream cells.
   - Otherwise (`"abort"`, default), mark cell `failed`, mark all downstream dependents `blocked`, and set ledger status to `failed`.
4. **Auditability:** When returning the ledger to the Master Bot, the Master verifies:
   - `template_hash` matches the immutable Master Blueprint.
   - Every executed cell's `started_at >= max(upstream.completed_at)`.
   - All required preconditions and postconditions are `passed`.

---

## 6. Dual-Blueprint Loop (Verification → Remediation)

**RAI-C3** natively supports a closed-loop workflow where one blueprint produces a second blueprint as its verified deliverable:

1. **Blueprint A (`kind: "verification"`)**:
   - Master Bot dispatches immutable Blueprint A to Worker 1.
   - Worker 1 executes its own Working Copy (`Ledger A`), step-by-step across columns, confirming preconditions and reproducing/verifying the exact target behavior in the grid.
   - The final postcondition (`emits_blueprint_kind: "remediation"`) requires Worker 1 to emit **Blueprint B (`kind: "remediation"`)** in `ledger.emitted_blueprints[]`, stamped with:
     ```json
     "links": {
       "remediates_template_hash": "<template_hash of Blueprint A>",
       "parent_run_id": "<run_id of Ledger A>"
     }
     ```
2. **Blueprint B (`kind: "remediation"`)**:
   - Uses the exact same RAI-C3 grid grammar to specify ordered mitigation, patching, configuration hardening, or removal steps.
   - Its bottom `postcondition` specifies a regression check: re-running Blueprint A against the remediated target and asserting that the condition no longer reproduces.
3. **Closed-Loop Verification**:
   - Master Bot freezes Blueprint B as an immutable blueprint (computing its own `template_hash`) and can dispatch a fresh Worker 2 to execute Blueprint B + re-run Blueprint A—closing the loop with zero free-form prose ambiguity.

---

## 7. Multi-View Representation

The canonical JSON wire format is designed for lossless bidirectional projection:

1. **Spreadsheet View (`.xlsx` / Google Sheets)**
   - **Sheet 1 (`Grid`):** Visual table identical to the box diagram (`preconditions` merged across `A..last_col`, `rows` in Column `A`, `cells` merged across their `rows`/`cols` coordinates, `postconditions` merged across the bottom). Color-coded fill reflects live ledger state (`#e5e7eb` pending, `#fef08a` running, `#bbf7d0` done, `#fecaca` failed).
   - **Sheet 2 (`_rai_c3_meta`):** Hidden metadata sheet holding `meta`, `template_hash`, cell `params`/`gate`/`output`/`refs`, ensuring 100% lossless round-tripping.
2. **HTML Table View (`<table>`)**
   - Uses native `colspan` and `rowspan` attributes + `data-cell-id` and `data-status` attributes. Renders cleanly in any browser, terminal viewer, or dashboard, and is natively parseable by LLMs.
3. **Agent Context Slice (Token-Minimal Prompt Packet)**
   - Instead of sending full conversation histories, an orchestrator passes a single worker only:
     - `template_hash` + pinned `preconditions`
     - Compact grid overview (cell IDs, coordinates, actions, statuses)
     - The active cell's exact directive, `params`, `gate`, `output` contract, and resolved upstream input artifacts.
