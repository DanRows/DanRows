### Dan Rows — Principal Systems Architect · Rust · Distributed Systems · Solana VM · WebAssembly

Architecting deterministic, compliance-enforced financial infrastructure and zero-JS reactive web runtimes in **Rust**.

Currently leading architecture and core systems engineering for **Fission Engine** (institutional Real-World Asset tokenization & settlement infrastructure) and **Titan V3** (a type-safe Rust/WASM reactive UI framework).

[![Medium](https://img.shields.io/badge/Technical_Writing-@dan.rsnr-12100E?style=flat-square&logo=medium&logoColor=white)](https://medium.com/@dan.rsnr)
[![Rust](https://img.shields.io/badge/Core_Stack-Rust_%7C_WASM_%7C_SVM-93450a?style=flat-square&logo=rust&logoColor=white)]()

---

### Architectural Scope

My work focuses on eliminating entire classes of runtime, concurrency, and settlement failures through static typing, deterministic state machines, and defense-in-depth boundaries across three execution layers:

```mermaid
flowchart LR
    subgraph Client["Edge / Browser Runtime (Rust → WASM)"]
        UI["Titan V3 Reactive Engine\nZero-JS-Framework · Strict CSP\nTyped Layout & A11y Primitives"]
    end

    subgraph Control["Distributed Control Plane (Rust Async)"]
        SEC["Guardian Security Layer\nFail-Closed · Multiplexed Redis\nBounded Rate-Limiting"]
        GEO["−OH Oxydryl Spatial Engine\nHexagonal H3 Index · Lock-Free Cache\nGeometric Conflict Guard"]
        LEDGER["Deterministic Ledger\nFixed-Point Decimal · FOR UPDATE\nAnti-Replay Invariants"]
    end

    subgraph Chain["On-Chain Settlement Layer (Solana VM)"]
        HOOK["SPL Token-2022 Transfer Hooks\nSynchronous Kinetic Compliance\nExtraAccountMetaList Resolution"]
        DVP["Atomic DvP & Yield Escrow\nRemaining-Accounts Forwarding\nRecord-Date & Merkle Pull-Claim"]
    end

    UI <-->|"Typed API · Strict CSP\nNo unsafe-eval"| SEC
    SEC --> LEDGER
    SEC --> GEO
    LEDGER <-->|"Redundant RPC Failover\nDeterministic Error Classification"| DVP
    DVP -->|"CPI Enforcement"| HOOK
```

---

### Engineering Problems I Solve

- **Synchronous On-Chain Compliance & Atomic Settlement (Solana VM / SPL Token-2022):**
  Designing transfer-level compliance hooks that enforce identity tiers, jurisdictional policies, lockup windows, and transfer caps directly inside the token execution path—paired with atomic Delivery-vs-Payment (DvP) escrow flows and record-date guards against dividend double-claiming.
- **Pure-Rust WebAssembly UI Runtimes (`Titan V3`):**
  Building high-density institutional interfaces compiled to WASM without JavaScript frameworks or utility-class string soup. Focus on strict Content Security Policy (zero `unsafe-eval`), panic-free overlay/accessibility primitives (WCAG 2.1 AA), logical-CSS RTL localization across 9 languages, and aggressive WASM binary optimization.
- **High-Concurrency Geospatial Indexing (`−OH Oxydryl`):**
  Applying Hexagonal Architecture (*Ports & Adapters*) over Uber's **H3** hierarchical grid (parcel-scale resolution) backed by lock-free in-memory indexes (`DashMap`) hydrated from relational storage to enforce geometric exclusivity and real-time geofence anomaly detection.
- **Financial-Grade Backend Determinism & Resilience:**
  Zero floating-point (`f64`) arithmetic in financial paths (strict fixed-point `Decimal`), pessimistic row locking with partial unique anti-replay indexes, fail-closed authentication/RBAC boundaries, direct binary decoding of on-chain pull oracles, and resilient RPC routing.

---

### Public Architecture Artifacts & Writing

Because core production repositories are proprietary, I publish clean-room **Architecture Decision Records (ADRs)**, **formal threat models**, and **synthetic performance benchmarks** derived from real production constraints:

- **[`svm-kinetic-compliance-adr`](https://github.com/DanRows/svm-kinetic-compliance-adr)** — Formal ADRs, state machines, and Compute Unit (CU) budget models for SPL Token-2022 Transfer Hooks, Atomic DvP, and anti-double-claim dividend guards on Solana.
- **[`rust-wasm-ui-systems-bench`](https://github.com/DanRows/rust-wasm-ui-systems-bench)** — Reproducible synthetic benchmarks and architectural playbooks for Rust/WASM bundle dieting, strict CSP without `unsafe-eval`, and zero-panic reactive UI design.
- **[`h3-hexagonal-geofence-bench`](https://github.com/DanRows/h3-hexagonal-geofence-bench)** — Clean-room Rust crate applying Hexagonal Architecture over Uber H3 (Resolution 9) + lock-free `DashMap` for 2D/vertical-envelope conflict detection and sub-microsecond point lookups.
- **Technical Deep Dives on Medium ([`@dan.rsnr`](https://medium.com/@dan.rsnr))** — Long-form engineering essays on Rust systems architecture, Solana Token-2022 mechanics, and WASM frontend engineering.

---

> *All public repositories under this profile contain clean-room specifications, ADRs, and synthetic benchmarks. Production source code for Fission Engine and Titan V3 remains private.*
