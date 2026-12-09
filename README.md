# DSG Spacetime — Public Publication Surface

This repository is the public citation and archival surface for **DSG Spacetime**.

> **Let AI build the system. Not just the code.**

DSG Spacetime is a customer-hosted governed AI-agent system. It separates AI reasoning and workflow composition from execution authority, so agents can operate with high autonomy while exact actions remain bounded by explicit capabilities, approvals, policy and verifiable evidence.

## v1.3.0 publication update — 10 December 2026

**PUBLISHED_METADATA_VERIFIED:** [Zenodo version DOI 10.5281/zenodo.24988682](https://doi.org/10.5281/zenodo.24988682), published 2026-12-08 UTC. Archive bytes and exact Git tree match are pending fresh verification; see [publication status](PUBLICATION_STATUS.md). The CMR research record is separate from the proprietary production implementation and is not automatically included in a standalone technology sale.

**Formal verification correction:** [public reference-model erratum](docs/FORMAL_VERIFICATION_ERRATUM_20261210.md). The January 2026 model was inconsistent; the replacement was locally checked with Z3. No runtime certification is implied.

**Natural-language mathematical verification:** [capability and independent evaluation protocol](docs/NATURAL_LANGUAGE_FORMAL_VERIFICATION_20261210.md). Finite-encoding Z3 verification is source-inspected; semantic fidelity and the proposed 600-case benchmark remain unverified/not run.

## Historical v1.3.0 status and evidence update — 2 November 2026 (NOT A RELEASE)

**Public documentation candidate:** [status TH/EN](docs/STATUS_V1_3_0_20261102.md) · [machine-readable JSON](docs/evidence/STATUS_V1_3_0_20261102.json) · [repeatable public check](docs/VERIFY_STATUS_V1_3_0.md).

This dated status report was not itself a release, DOI, independent Production E2E proof or certification. **v1.2.0 remains the latest byte-verified immutable archive in this register.** Full Workroom completion and live user-facing browser/Native acceptance remain **NOT VERIFIED**.

## Verified website ship — 2 November 2026 (separate from the v1.3.0 release)

DSG ONE's existing production website ship workflow completed **SUCCESS** after OIDC remediation, pinned to source `ccee11e6220af294da39353192622d99844de1b5` and image digest `sha256:e375163cc279ce39f03acfbf1f5220354f21ee99e56f5dc1fad9b918f99a6320`. Authenticated deployment checks passed. No anonymous third-party replay of private CI is claimed.

**[Read the sanitized website proof (TH/EN)](docs/DSG_ONE_WEBSITE_SHIP_PROOF_20261102.md)** · **[Machine-readable manifest](docs/evidence/DSG_ONE_WEBSITE_SHIP_20261102.json)** · **[No-login Python 3 live-serving verifier](docs/verify_dsg_one_website_ship.py)**

The website release does **not** imply whole-system Workroom/Agent E2E passed, and did not publish v1.3.0 at that time.

**Independent public current-serving replay:** **PASS** on 2 November 2026: the published Python verifier was downloaded from a pinned public commit and run in a third-party environment without DSG credentials, confirming the exact website SHA/digest and all nine public documentation routes. The original private release log and whole-system E2E are **not** independently replayed. [Evidence and exact command](docs/DSG_ONE_WEBSITE_SHIP_PROOF_20261102.md).

## Publication boundary

This repository intentionally contains **public-safe material only**. It does **not** contain the proprietary production implementation, private algorithms, solver internals, policy/security internals, private tests, secrets, credentials, customer data, or sensitive deployment details.

The production runtime remains in a separate private repository and is not mirrored here.

## DSG AI Agent System

The v1.1.0 publication describes the **AI agent system as a whole**, not any single tool or browser capability.

```text
Goal / User Intent
        |
        v
AI Agent / Reasoning
        |
        v
Automation Spacetime
(workflow / handoff / retry / resume / checkpoint)
        |
        v
Core Spin
(stateful control loop)
        |
        v
Governance Spacetime
(exact-action authorization)
        |
        v
Nodes + Governed Routes
        |
        v
Execution Adapters / Customer Infrastructure
        |
        v
Evidence -> Verification -> Proof
        |
        +------ verified result/state ------> next Core Spin round
```

- **AI Agent / Reasoning** — proposes plans and next actions; proposal is not permission.
- **Automation Spacetime** — describes how work progresses across steps, agents, parallel work, handoffs, retry/resume and checkpoints at the orchestration level.
- **Governance Spacetime** — determines whether an exact requested action is authorized for the current identity, capability, Route, approval and policy context.
- **Core Spin** — the stateful control loop between reasoning, automation and governance. It carries job/session progress and verified results into the next round without gaining authority to bypass governance.
- **Node** — an approved capability boundary such as source control, cloud infrastructure, databases, models, browsers, payment systems or enterprise services.
- **Route** — a governed capability path between Nodes.
- **Execution** — an authorized action carried out through approved customer-owned/provider adapters.
- **Evidence / Proof** — durable records and verification material showing what actually executed.

The operating principle is **maximum autonomy inside provable boundaries**.

See [`docs/AI_AGENT_SYSTEM_OVERVIEW.md`](docs/AI_AGENT_SYSTEM_OVERVIEW.md) and [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## AI-first lifecycle

```text
discover -> compose -> bind -> authorize -> execute -> evidence -> verify -> continue/complete
```

The AI can reason, plan and select the next step. Automation can coordinate multi-step work. Neither layer self-authorizes side effects. Governance remains the execution boundary, while Core Spin uses verified results to continue, pause for approval, block, or complete the goal.

Individual capabilities — browser operation, source control, cloud, database, model, payment or enterprise integrations — are Nodes/tools inside this architecture. They are **not** the architecture itself.

## Public release version

The historical byte-verified public archival package is **DSG Spacetime 1.2.0 — Production Evidence and Reproduction Protocol** (2026-10-30).

**Archival state: PUBLISHED_VERIFIED.** Zenodo record [23796173](https://zenodo.org/records/23796173) confirms version 1.2.0; the downloaded archive checksum and all 24 file blobs match the exact release commit. See [publication state](PUBLICATION_STATUS.md) and [release notes](docs/RELEASE_V1_2_0.md).

Versioning identifies sanitized publication/citation packages. It does not publish or relicense the private production runtime. Earlier version archives remain immutable.

## CMR architecture research notes

**v1.3.0 — PUBLISHED_METADATA_VERIFIED.** The provider DOI is confirmed; independent archive-byte verification is pending. The v1.2.0 DOI below remains an exact historical archive citation.

- [Architecture baseline — 7 December 2026](docs/CMR_GPU_IMAGE_DYNAMIC_INFRASTRUCTURE_20261207.md)
- [Architecture progress — 9 December 2026 (R22.1)](docs/CMR_ARCHITECTURE_PROGRESS_20261209.md): goal-first materialization, tool lifecycle, continuous logical memory, reviewed incremental upgrades, and dated CI evidence. This is a public-safe research note, not a production release.

## DOI

**Historical status: VERIFIED — Zenodo publication for v1.1.0 completed.**

- Version 1.3.0 DOI (provider metadata verified): **[10.5281/zenodo.24988682](https://doi.org/10.5281/zenodo.24988682)**.
- Version 1.2.0 DOI: **[10.5281/zenodo.23796173](https://doi.org/10.5281/zenodo.23796173)**.
- Version 1.1.0 DOI: **10.5281/zenodo.22755320**.
- Previous v1.0.0 DOI: **10.5281/zenodo.22172533**.
- Concept DOI (all versions): **10.5281/zenodo.22172532**.

Use **10.5281/zenodo.23796173** to cite this exact evidence archive. The v1.1.0 DOI cites the earlier archive only. Use the concept DOI for the publication series. [Verify the release bytes](docs/VERIFY_RELEASE_V1_2_0.md).

[Open the public evidence page — ไทย / English](https://dsg-public-evidence.shipstatic.com). It links the immutable archive, evidence scope and reproduction steps.

Agents can start at [llms.txt](https://dsg-public-evidence.shipstatic.com/llms.txt), then read [empirical JSON](https://dsg-public-evidence.shipstatic.com/evidence.json), [publication fingerprints](https://dsg-public-evidence.shipstatic.com/publication.json), Markdown reports or the [read-only OpenAPI](https://dsg-public-evidence.shipstatic.com/openapi.json). These public files require no login or browser JavaScript. See [access verification](docs/AGENT_ACCESS_20261030.md).

## Research and public empirical evidence (2026-10-30)

- [Research Priority & Evidence Matrix](docs/RESEARCH_PRIORITY_EVIDENCE_MATRIX.md): Zenodo DOI provenance, publication dates and proof limits.
- [DSG-Agent-v0 Public Evidence Snapshot](docs/DSG_AGENT_V0_PUBLIC_EVIDENCE_20261030.md): historical Qwen3-8B evaluation, authenticated control-plane tests, observed BLOCKED cases and missing E2E acceptance.
- [Machine-readable Evidence Manifest](docs/evidence/DSG_AGENT_V0_PUBLIC_EVIDENCE_20261030.json): dated result fields and direct public Zenodo API references.
- [NVIDIA Production Empirical Evidence and Ed25519 Signature Scope](docs/DSG_NVIDIA_PRODUCTION_PUBLIC_PROOF_20261030.md): post-promotion exact-digest read-only Workroom E2E, Memory evidence, signature-verification status, reproducibility and exclusions.
- [Public Reproduction Protocol](docs/PUBLIC_REPRODUCTION_PROTOCOL_20261030.md): runnable Zenodo API metadata verification; authorized Ed25519 verification and exact-image read-only E2E acceptance steps.

**Scope:** This is a sanitized, time-bounded evidence inventory. The earlier pre-promotion audit reported blocked Brain planning, while a later exact-image NVIDIA Nemotron API read-only Workroom E2E passed. This does **not** establish Kaggle Qwen3-30B GPU acceptance, arbitrary mutations, automatic recovery, public third-party E2E replay. The new DOI archives the publication package; it does not upgrade those test results.

## Related and prior publications

Earlier owner-supplied Zenodo publications that may form part of the research lineage are recorded separately in [`docs/RELATED_PUBLICATIONS.md`](docs/RELATED_PUBLICATIONS.md).

Those records are not automatically treated as DSG Spacetime releases. Ambiguous or not-yet-directly-verified DOI relationships are explicitly marked as such.

## License

Unless a file states otherwise, material actually published in this repository is licensed under **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)**. See `LICENSE.md`.

This license applies only to material contained in this public repository. It does **not** license the private DSG Spacetime production implementation, DSG Fabric internals, production runtime binaries, undisclosed algorithms, private schemas, private tests, anti-bypass mechanisms, customer data, credentials, or other proprietary DSG material outside this repository.

## Public material in this repository

- AI-agent system architecture at a conceptual level
- citation and Zenodo metadata
- high-level security/threat-model statements
- redacted verification/evidence summaries
- compliance-support mappings
- related/prior-publication lineage notes
- publication guard CI

No production source is intentionally included.

## Current publication state

**v1.3.0: PUBLISHED_METADATA_VERIFIED — DOI `10.5281/zenodo.24988682`; archive-byte verification pending.**

**v1.2.0: PUBLISHED_VERIFIED — DOI `10.5281/zenodo.23796173`**. The earlier v1.1.0 and v1.0.0 releases remain verified and archived.
