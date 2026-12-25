# HostProto Semantics Evolution Spec: Content-Addressed Causal Merkle DAG & Taint Wire Extension

Target Repo: `bayleafwalker/hostproto-semantics`  
Recommended Target Path: `docs/CAUSAL_DAG_AND_TAINT_EXTENSION.md`  
Status: **Draft PR Spec** · Builds on: `docs/RESPONSIBILITY_SPLIT.md`, `docs/THESIS.md`, `schemas/intent.schema.json`, `schemas/observation.schema.json`, `schemas/receipt.schema.json`, `schemas/evidence-ref.schema.json`, `schemas/precondition.schema.json`

---

## 1. Thesis & Responsibility Boundary

`docs/RESPONSIBILITY_SPLIT.md` defines HostProto as the **wire-neutral semantic layer** carried by MCP and A2A—never a third wire protocol, never a scheduler, and never a durable task store.

This extension adds **content-addressed causal provenance and cryptographic taint lineage** directly to HostProto's semantic schemas so that:
1. **Cross-harness handoffs replace mutable multi-topic MQ authority metadata** with a single content-addressed `CausalNode` CID (`causal_cid`).
2. **Untrusted host observations** (browser DOM reads, external page content, debugger memory, peer-agent artifacts) automatically carry immutable `TaintLabel` provenance across MCP and A2A boundaries.
3. **HostProto `intent` and `receipt` envelopes** bind directly to `UnsignedEffectProposal` and `DigestBoundTicket` without forcing MCP or A2A to invent separate authorization protocols.

---

## 2. New Canonical JSON Schemas (Draft 2020-12)

Add a `schemas/causal/` namespace mirroring `https://bayleafwalker.github.io/hostproto-semantics/schemas/v1/`:

| New Schema File | `schema_version` | Purpose |
|---|---|---|
| `schemas/causal/taint-label.schema.json` | `causal.taint/v1` | Immutable origin class (`human_signed_intent`, `repo_verified_canon`, `untrusted_external`, `peer_harness_output`), plane (`control_plane` vs. `data_plane`), `source_cid`, `tainted`, optional `declassification_cid`. |
| `schemas/causal/causal-node.schema.json` | `causal.node/v1` | Append-only Merkle DAG vertex: `cid`, `kind`, `parent_cids`, `principal` (`issuer:subject:epoch`), `created_at`, `payload_sha256`, `taint_summary`, `producer_sig`. |
| `schemas/causal/declassification-witness.schema.json` | `causal.declassify/v1` | Signed proof clearing a specific `control_plane` JSON Pointer (`field_path`) via either `deterministic_schema_confiner` (`rule_id`) or `human_diff_signature`. |
| `schemas/causal/effect-proposal.schema.json` | `causal.effect_proposal/v1` | `UnsignedEffectProposal` separating `control_plane_params` from `data_plane_params` with `exact_payload_sha256`, `causal_head_cid`, and `proposer_principal`. |
| `schemas/causal/digest-ticket.schema.json` | `causal.ticket/v1` | `DigestBoundTicket` + embedded `ThresholdWitnessQuorum` (`causal.quorum/v1`) with `ticket_id`, `exact_payload_sha256`, `min_epoch`, and `expires_at <= issued_at + 30s`. |

### Canonical Hashing Rule
All `cid` and `*_sha256` digests MUST follow the exact compact UTF-8, Unicode code-point sorted JSON canonicalization frozen in `auditctl/docs/contracts/canonical-digests.md`, ensuring byte-identical CIDs across Python, Go, Rust, and TypeScript adapters.

---

## 3. Additive Extensions to Existing HostProto v1 Schemas

All changes to existing `schemas/*.schema.json` are **strictly backward-compatible (optional properties)** until v2:

1. **`schemas/observation.schema.json`**:
   - Add optional `causal_cid` (string, `sha256:...`) and `taint` (`$ref: causal/taint-label.schema.json`).
   - *Rule*: Any observation produced from an untrusted host surface (e.g., Playwright browser DOM in `hostproto-mcp-playwright`, external HTTP fetch) MUST default to `origin_class: "untrusted_external", tainted: true`.
2. **`schemas/intent.schema.json`**:
   - Keep existing `action_id`, `surface`, `kind`, `target`, `params`, `preconditions`, `decision_token`.
   - Add optional `causal_head_cid`, `effect_proposal` (`$ref: causal/effect-proposal.schema.json`), and `digest_ticket` (`$ref: causal/digest-ticket.schema.json`).
   - *Migration Note*: `digest_ticket` supersedes opaque `decision_token` for protected writes; adapters verify `SHA-256(canonical_json(intent_payload)) == digest_ticket.exact_payload_sha256`.
3. **`schemas/receipt.schema.json`**:
   - Add optional `receipt_cid` (the resulting `effect_receipt` `CausalNode` CID), `proposal_cid`, `ticket_id`, and `witness_principals`.
4. **`schemas/evidence-ref.schema.json`**:
   - Allow `kind: "causal_dag_proof"` pointing to a `CausalNode` CID bundle verifiable offline by `auditctl`.

---

## 4. Wire Carriage Over MCP & A2A (Replacing Multi-Topic MQ Metadata)

- **Over MCP**:
  - Tool responses embed `causal_cid` and `taint` inside MCP `structuredContent` (never relying on free-text prompt instructions to preserve taint).
  - Tool invocations carry `causal_head_cid` and (for writes) `digest_ticket` inside `_meta["hostproto.causal"]`.
- **Over A2A (Cross-Harness Handoffs)**:
  - Delegated A2A Tasks pass **only the `causal_head_cid`** (plus content-addressed artifact bundle or fetchable CID mirror) in Task metadata—never ambient bearer tokens and never mutable role claims.
  - The receiving harness MUST tag all outputs ingested from an upstream A2A agent with `origin_class: "peer_harness_output", tainted: true` unless the upstream node is itself a verified `human_signed_intent` or `declassification` witness.

---

## 5. Immutable Taint Propagation & Declassification Laws

1. **Monotonicity**: If any parent `CausalNode` in `parent_cids` carries `tainted: true`, the child node's `taint_summary` MUST retain that taint entry; no harness can strip or overwrite parent taint labels without invalidating parent CIDs.
2. **Quarantine on Control Plane**: A `DeclassificationWitness` clears taint **only** for the exact `(tainted_source_cid, field_path, clean_value_sha256)` triple—never globally for a session or topic.
3. **Zero-Trust Conformance Vectors**: Add golden JSON fixtures under `examples/causal/` and schema + canonical-CID round-trip tests under `tests/test_causal_schemas.py`.
