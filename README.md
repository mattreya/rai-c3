<p align="center">
  <img src="raiolabsllc.png" alt="Raiolabs LLC Logo" width="220" />
</p>

<h1 align="center">RAI-C3 Protocol (<code>rai-c3/0.1</code>)</h1>

<p align="center">
  <strong>From Raiolabs... the makers of RAI-OS and the first autonomous swarm operating system.</strong>
</p>

<p align="center">
  <a href="https://mattreya.github.io/rai-c3/visualizer/"><strong>▶ Launch Live 2D Control Stack Visualizer</strong></a>
  &nbsp;·&nbsp;
  <a href="SPEC.md"><strong>Read the RAI-C3 Spec</strong></a>
</p>

---

A visual-first, 2D grid-encoded **Command, Control, and Communications (C3)** protocol designed to prevent instruction drift, enforce strict stage ordering, and enable deterministic Master/Worker handoffs across autonomous **RAI-OS** agent swarms.

## What Does **RAI-C3** Stand For?

- **RAI** — Built by **Raiolabs** natively for **RAI-OS**, the autonomous swarm operating system.
- **C3** — **Command, Control, and Communications**, the three pillars of reliable multi-agent execution:

| Pillar | Meaning in RAI-C3 | Protocol Mechanism |
| :--- | :--- | :--- |
| **Command** | *What* the swarm must achieve—unambiguous and tamper-proof | Immutable, SHA-256 content-hashed **Master Blueprint** (`rai-c3/0.1`) owned by the Master Bot |
| **Control** | *Exact order, scope, and synchronization*—zero task drift | 2D merged-cell grid with **Left-Edge Projection** barrier derivation, preconditions, and gates |
| **Communications** | *How agents exchange state*—replacing multi-page prose chatter | Isolated mutable **Worker Execution Ledgers** (`rai-c3-ledger/0.1`) & cryptographically linked **Dual-Blueprint** handoffs |

## Core Idea

Instead of passing multi-page natural language instructions between agents, a **RAI-C3** blueprint flattens a topologically ordered Directed Acyclic Graph (DAG) into a compact merged-cell grid (originally inspired by tabular engineering recipe layouts):

- **Top full-width rows (`preconditions`)** — Global environment setup, invariants, and scope boundaries.
- **Left column (`rows`)** — Discrete inputs, files, fixtures, or workstream lanes.
- **Columns left → right (`cols`)** — Strict execution stages and synchronization barriers.
- **Vertical spans (`rowspan`)** — Explicit scope and fan-in; non-overlapping cells in the same column run in parallel.
- **Bottom full-width rows (`postconditions`)** — Final assertions and optional child-blueprint emission (e.g., a `verification` blueprint emitting a cryptographically linked `remediation` blueprint).
- **Immutable Master vs. Worker Copy** — A Master Bot holds the content-hashed Master Blueprint (`rai-c3/0.1`), while each autonomous worker runs on its own mutable Execution Ledger (`rai-c3-ledger/0.1`).

## Interactive 2D Control Stack Visualizer

**[▶ Launch the Live Visualizer](https://mattreya.github.io/rai-c3/visualizer/)** directly in your browser (or open [`visualizer/index.html`](visualizer/index.html) locally—zero build step or server required) to watch **RAI-C3** blueprints execute live:

- **Green Completion:** Each box in the 2D merged-cell control stack lights up emerald green as preconditions, parallel stage cells, and postconditions pass.
- **Flashing Red Error & Adaptive Recovery:** When a step hits an error (auto-demonstrated or manually triggered with **⚡ Inject Error** on any box), the cell **flashes red**, **locks all downstream Left-Edge Projection barriers**, and forces the agent to discard the failed approach and try new strategies (`strategies_tried[]`) until the box turns back **green**.
- **Live Worker Ledger & Dual-Blueprint Handoff:** Inspect exact Left-Edge Projection dependencies, watch the live `rai-c3-ledger/0.1` JSON update in real time, download the ledger, or load your own `.rai-c3.json` files.

## Repository Contents

- [`visualizer/index.html`](visualizer/index.html) — Self-contained interactive 2D Control Stack Visualizer with green completion, flashing-red error recovery loops, fault injection, and live Worker Ledger export.
- [`SPEC.md`](SPEC.md) — Formal **RAI-C3 Protocol v0.1** specification (C3 architecture, grid grammar, Left-Edge Projection DAG derivation, immutability/hashing, ledger lifecycle, and dual-blueprint verification → remediation loop).
- [`SUMMARY_2026-12-04.md`](SUMMARY_2026-12-04.md) — Dated summary of initial protocol design and validation work (`2026-12-04`).
- [`schemas/rai-c3-template.schema.json`](schemas/rai-c3-template.schema.json) — JSON Schema (Draft 2020-12) for immutable Master Blueprints (`rai-c3/0.1`).
- [`schemas/rai-c3-ledger.schema.json`](schemas/rai-c3-ledger.schema.json) — JSON Schema (Draft 2020-12) for per-agent Worker Ledgers (`rai-c3-ledger/0.1`).
- [`examples/espresso-brownies.rai-c3.json`](examples/espresso-brownies.rai-c3.json) — Canonical 1:1 encoding of the visual reference grid ([`Screenshot_2026-12-04_16-04-34.png`](Screenshot_2026-12-04_16-04-34.png)).
- [`examples/verify-cors-policy.rai-c3.json`](examples/verify-cors-policy.rai-c3.json) — Swarm verification blueprint demonstrating parallel stages, join barriers, and remediation emission.
- [`examples/remediate-cors-policy.rai-c3.json`](examples/remediate-cors-policy.rai-c3.json) — Linked remediation blueprint referencing the verification blueprint's canonical SHA-256 `template_hash`.
- [`examples/ledger-verify-cors-policy.json`](examples/ledger-verify-cors-policy.json) — Completed Worker Execution Ledger embedding the emitted remediation blueprint.
