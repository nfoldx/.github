# nFold Labs (`nfoldx`)

**Multiply what matters.**

nFold Labs builds **verifiable software infrastructure and evidence-first engineering tooling** around a single architectural thesis:

> **Constrain the machine. Automate the toil. Free the human.**

Machines excel at deterministic enforcement and repetitive verification—and fail when entrusted with human moral judgment, opaque discretion, or unverified promises. We put hard mathematical invariants in deterministic code, automate mechanical compliance and verification toil, and keep consequential decisions legible and in human hands.

---

## Two Loops, One Thesis

Every repository in `nfoldx` belongs to one of two complementary loops:

```mermaid
flowchart TB
    subgraph BuildLoop ["1. Build & Agent Loop (Evidence-First Engineering)"]
        Usul["usul-harness — Evidence-first agent harness\nPauses consequential actions · Exposes mock-masked tests · Traces claims to source"]
    end

    subgraph Core ["2. Verifiable Core (Hermetic · Float-Free · Provable)"]
        VPack["VeriPack\nCanonical float-free codec\nSHA-256 hash_tree_root & field proofs"]
        VVm["VeriVM\nStock wasmtime + wasmi oracle\nDeterministic fuel & ExitCritical lane"]
        VTrie["VeriTrie\nCOW-ART + DWAL storage\nState, range & diff Merkle proofs"]
        VPack --> VVm
        VPack --> VTrie
    end

    subgraph Runtime ["3. Product & Outer Trust Tiers (muabase)"]
        Node["muanode\nSingle-binary Wasm-in-DB runtime · 15 canonical services · Live SQL · IntentPreview"]
        Outer["Outer Tiers (mua-*)\nmua-watch (Falsifiable) · mua-attest (Attested) · mua-replica (Auditable) · mua-edge (Async/Opaque)"]
        Node --> Outer
    end

    Usul -. "Constrains probabilistic agents building & verifying" .-> Core
    Usul -. "Constrains probabilistic agents building & verifying" .-> Runtime
    VVm --> Node
    VTrie --> Node
```

---

## Core Mental Models

### 1. Epistemic Hygiene Across a Concentric Boundary

We separate what a system **proves**, what accredited peers **attest**, and what stays **private**:

| Ring | Role | What Lives Here |
| :--- | :--- | :--- |
| **Verifiable Core** | Deterministic mathematical truth | `VeriPack`, `VeriVM`, `VeriTrie`, and `muanode` Wasm state transitions (exact integer math, solvency, splits, commitments, offline Merkle proofs). |
| **Witness Layer** | Accredited, recallable testimony | Dual-witness attestations (`witnessQuorum >= 2`), Circle-governed domain badges (never numeric people-scores), and live independent observers (`mua-watch`, `mua-attest`). |
| **Private Edge** | Off-chain identity, media & ops | PII/KYC envelopes, raw blobs (S3/R2), webhooks/cron/email (`mua-edge`), and BI/OLAP replicas (`mua-replica`). Zero plaintext PII ever enters consensus state. |

### 2. Explicit Trust Tiers & Naming Contract

We never blur provable primitives with best-effort or attested outer layers:

- **`Veri-` prefix** is reserved strictly for **Verifiable Core** hermetic primitives (`VeriPack`, `VeriVM`, `VeriTrie`).
- **`mua-` prefix** is used for the node runtime (`muanode`) and outer trust tiers (`mua-watch`, `mua-attest`, `mua-replica`, `mua-edge`).

Every consequential action (`muabase.intent.v1`) declares its explicit `TrustTier` on a 7-level ladder:

| Tier | Meaning | Stack Surface |
| :--- | :--- | :--- |
| `VERIFIABLE` | Cryptographically provable offline | `VeriPack`, `VeriVM`, `VeriTrie`, `muanode` |
| `FALSIFIABLE` | Independently monitored for equivocation / fraud | `mua-watch`, `wasmi` oracle |
| `ATTESTED` | Backed by accredited, recallable witness quorums | `mua-attest`, `creds` domain badges, `staged-tx` |
| `ACCOUNTABLE` | Governed by explicit custody, solvency & recourse rules | `custody`, `escrow`, `waqf`, `claims` |
| `AUDITABLE` | Reproducible off-chain replicas & diff logs | `mua-replica`, `veritrie.diff_proof.v1` |
| `PROBABILISTIC` | AI / heuristic output bounded by hard checks | AI coding agents constrained by `usul-harness` & Wasm |
| `OPAQUE` | Unverified ephemeral transport or external I/O | `mua-edge` WebSocket presence, external webhooks |

### 3. Continuous Verifiability from Prototype to Federation

Applications on `muabase` scale trust orthogonal to hosting (`self-hosted` | `managed` | `hybrid`) while preserving unbroken cryptographic history—same `VeriPack` bytes, same `VeriTrie` roots, same offline proofs, and same Wasm invariants from day one:

`dev` *(local sandbox)* → `anchored` *(default prod: periodic Merkle checkpoints)* → `witnessed` *(live independent `mua-watch`/`mua-attest`/`mua-replica`)* → `federated` *(multi-org `3f + 1` BFT with anti-theater peer diversity)*.

### 4. Preserved Human Agency

Consequential actions never hide behind silent defaults or opaque prompts:
- **In runtime (`muabase`):** Every consequential state transition renders a deterministic pre-flight `IntentPreview` (`muabase.intent.v1`) separating *What the System Guarantees* from *What You Are Choosing*, committed via `intent_hash`.
- **In engineering (`usul-harness`):** Consequential tool calls (pushes, publishes, deletes, external messages) pause with explicit scope, consequence, alternative, and reversibility; refusal is always free.

---

## Repositories

| Repository | Layer | What It Is |
| :--- | :--- | :--- |
| [**`muabase`**](https://github.com/nfoldx/muabase) | Runtime & Platform | Verifiable, real-time backend — server, DB & consensus in one (`muanode`, 15 canonical Wasm services, `mua-*` outer tiers, SDK/CLI/MCP). |
| [**`VeriTrie`**](https://github.com/nfoldx/VeriTrie) | Verifiable Core | Hermetic, ordered COW-ART + DWAL storage engine with offline SHA-256 state, range, and diff Merkle proofs and `ExitCritical` isolation. |
| [**`VeriVM`**](https://github.com/nfoldx/VeriVM) | Verifiable Core | Deterministic, float-free metered Wasm runtime wrapping stock `wasmtime` + `wasmi` fraud-proof oracle with `Standard`/`ExitCritical` lanes. |
| [**`VeriPack`**](https://github.com/nfoldx/VeriPack) | Verifiable Core | Hermetic (`no_std + alloc`), float-free canonical codec with 32-byte chunked SHA-256 `hash_tree_root` and `valueRedacted` field proofs. |
| [**`usul-harness`**](https://github.com/nfoldx/usul-harness) | Build & Agent Loop | Local-first, evidence-first engineering harness for AI coding agents — pauses consequential actions, exposes mock-masked tests, and traces claims to source. |

---

## Quick Install (`v0.1.0`)

```bash
# Scaffold a zero-middleware Muabase app in one command
npm create muabase my-app -- --template rental

# Or install the CLI, SDK, and MCP server directly
npm install -g @muabase/cli
npm install @muabase/sdk
npx -y @muabase/mcp

# Or use the hermetic Verifiable Core crates directly in Rust / TypeScript
cargo add veripack veritrie verivm
npm install @nfoldx/veripack
```

---

## Deep Dives

- **Architectural convictions & trade-offs:** [`muabase/OPINIONS.md`](https://github.com/nfoldx/muabase/blob/main/OPINIONS.md)
- **Software-as-Free-Speech & Continuous Prudential Proof:** [`muabase/doc/REGULATORY_THESIS.md`](https://github.com/nfoldx/muabase/blob/main/doc/REGULATORY_THESIS.md)
- **Engineering commitments & lineage:** [`usul-harness/docs/lineage.md`](https://github.com/nfoldx/usul-harness/blob/main/docs/lineage.md)
