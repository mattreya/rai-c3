<p align="center">
  <img src="raiolabsllc.png" alt="Raiolabs LLC Logo" width="220" />
</p>

<h1 align="center">Raicipe Protocol (<code>raicipe/0.1</code>)</h1>

<p align="center">
  <strong>From Raiolabs... the makers of RAI-OS and the first autonomous swarm operating system.</strong>
</p>

---

A visual-first, 2D grid-encoded execution and inter-agent communication protocol designed to prevent instruction drift, enforce strict stage ordering, and enable deterministic Master/Worker handoffs across autonomous agent swarms.

## Core Idea

Instead of passing multi-page natural language instructions between agents, a **Raicipe** flattens a topologically ordered Directed Acyclic Graph (DAG) into a compact merged-cell grid (inspired by tabular recipe layouts):

- **Top full-width rows (`preconditions`)** — Global environment setup, invariants, and scope boundaries.
- **Left column (`rows`)** — Discrete inputs, files, fixtures, or workstream lanes.
- **Columns left → right (`cols`)** — Strict execution stages and synchronization barriers.
- **Vertical spans (`rowspan`)** — Explicit scope and fan-in; non-overlapping cells in the same column run in parallel.
- **Bottom full-width rows (`postconditions`)** — Final assertions and optional child-recipe emission (e.g., a `verification` recipe emitting a cryptographically linked `remediation` recipe).
- **Immutable Master vs. Worker Copy** — A Master Bot holds the content-hashed Master Template (`raicipe/0.1`), while each autonomous worker runs on its own mutable Execution Ledger (`raicipe-ledger/0.1`).

## Repository Contents

- [`SPEC.md`](SPEC.md) — Formal Raicipe Protocol v0.1 specification (grid grammar, Left-Edge Projection DAG derivation, immutability/hashing, ledger lifecycle, and dual-recipe verification → remediation loop).
- [`SUMMARY_2026-12-04.md`](SUMMARY_2026-12-04.md) — Dated summary of initial protocol design and validation work (`2026-12-04`).
- [`schemas/raicipe-template.schema.json`](schemas/raicipe-template.schema.json) — JSON Schema (Draft 2020-12) for immutable Master Recipes (`raicipe/0.1`).
- [`schemas/raicipe-ledger.schema.json`](schemas/raicipe-ledger.schema.json) — JSON Schema (Draft 2020-12) for per-agent Worker Ledgers (`raicipe-ledger/0.1`).
- [`examples/espresso-brownies.raicipe.json`](examples/espresso-brownies.raicipe.json) — Canonical 1:1 encoding of the visual reference grid ([`Screenshot_2026-12-04_16-04-34.png`](Screenshot_2026-12-04_16-04-34.png)).
- [`examples/verify-cors-policy.raicipe.json`](examples/verify-cors-policy.raicipe.json) — Swarm verification recipe demonstrating parallel stages, join barriers, and remediation emission.
- [`examples/remediate-cors-policy.raicipe.json`](examples/remediate-cors-policy.raicipe.json) — Linked remediation recipe referencing the verification recipe's canonical SHA-256 `template_hash`.
- [`examples/ledger-verify-cors-policy.json`](examples/ledger-verify-cors-policy.json) — Completed Worker Execution Ledger embedding the emitted remediation recipe.
