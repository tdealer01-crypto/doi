# DSG Continuous Materialization Runtime (CMR)
## Architecture progress record — goal-first capability materialization, tool lifecycle, continuous memory and reviewed incremental upgrades

**Record date:** 9 December 2026 (Asia/Bangkok)  
**Record type:** Public-safe research and engineering progress note; not a new DOI, release, independent certification, or production-readiness declaration.  
**Relationship:** Supplement to [the architecture record of 7 December 2026](CMR_GPU_IMAGE_DYNAMIC_INFRASTRUCTURE_20261207.md). Historical records remain unchanged.

### Abstract

CMR is an independent architecture for assembling task-scoped software capabilities from reconstructable image-encoded packages using existing authorized compute, storage and execution environments. It separates reasoning and tool selection from materialization, authority and evidence. The moving execution window prepares future work, executes the current wave, verifies and snapshots completed capabilities, and reclaims resources only after dependent consumers have finished. The latest engineering work extends this architecture with an agent harness, reviewed parallel byte-region staging and repair, logical goal checkpoints, and an encrypted event journal with explicit context-completeness reporting. These are incremental foundations, not proof of arbitrary AI-generated systems, universal process restoration, or unrestricted self-modification.

**Keywords:** continuous materialization; goal-first orchestration; lossless PNG capability packages; agent harness; deterministic assembly; dependency-aware lifecycle; logical memory; incremental upgrade; governance; evidence.

## 1. Architecture and component boundaries

CMR is a separate product/research implementation. It uses the Spacetime Source governance core, rather than the separate proprietary DSG ONE production runtime. The CMR implementation and governance source are packaged in a common custom runtime image; a managed agent harness remains a separate provider. No additional proprietary source is published in this record.

```mermaid
flowchart TD
  U[User goal / Workroom] --> C[CMR lifecycle and context]
  C <--> H[Managed AI agent harness]
  H --> T[Browser / code interpreter / available tools]
  C --> S[Spacetime authority and evidence]
  C --> R[Capability registry]
  R --> M[Restore or assemble reviewed PNG package]
  S --> M
  M --> E[Supported isolated execution environment]
  T --> V[Observed tool outputs]
  E --> V
  V --> Q[Verification and goal acceptance]
  Q --> J[Logical checkpoint / snapshot / repair pin]
  Q --> U
  J --> L[Release resources after dependents finish]
  J --> C
  H -. "Task-scoped CMR tool access: integration goal" .-> S
```

The diagram is a target architecture. It does not assert that every arrow is implemented or live-verified. In particular, task-scoped ingress, general protected job execution and complete resource-state restoration remain unverified.

The original lossless RGB PNG envelope remains a reconstructable byte representation, with the DSGCMR01 format marker, payload length and SHA-256 integrity digest. The format does not provide confidentiality or authentication by itself. Trusted package provenance, authorized signing and appropriate encryption are separate concerns. Ordinary native programs run in supported execution environments; pixels are not a substitute for physical hardware or an operating system.

## 2. Continuous materialization and moving execution window

```mermaid
flowchart LR
  A[Ahead: discover / prepare] --> B[Current: restore / execute]
  B --> C[Behind: verify / snapshot]
  C --> D[Dependency complete?]
  D -->|Yes| E[Reclaim eligible resources]
  D -->|No| F[Retain required resources]
  C --> G[Repair pin / permanent integration]
  B --> H[Next wave]
  F --> H
```

Preparation, execution and verification may overlap subject to dependencies and resource capacity. The same browser, interpreter or artifact may be needed across multiple turns and tool switches. An assistant's end-of-turn message alone must not trigger reclamation. The intended lifecycle includes task-scoped access provisioning, observed execution, export/persistence when supported, verification and release. A task-scoped network entrance is a lifecycle objective, not proof of a currently deployed ephemeral endpoint. The offline governance adapter is not itself a network provisioner.

## 3. Incremental Pixel capability upgrade

The original Pixel Research extension provides reviewed unsigned byte-region staging and fixed-length localized repair. In the latest candidate, the generic staging foundation selects between same-length region repair and layout regeneration for length-changing input, and computes affected dependents. It verifies exact byte parity against reviewed input. Trusted repackaging and admission remain separate.

```mermaid
flowchart TD
  A[Observed capability gap / change] --> B[Recover goal and current dependencies]
  B --> C[Revised E2E plan]
  C --> D[Reviewed candidate bytes and tests]
  D --> E{Same-length layout?}
  E -->|Yes| F[Local region repair]
  E -->|No| G[Regenerate affected layout]
  F --> H[Verify parity and affected dependents]
  G --> H
  H --> I[Trusted package / provenance / signing]
  I --> J[Isolated restore and acceptance test]
  J -. "Proposed: verified activation" .-> K[Version-pinned capability]
  K --> L[Continue original goal]
```

A bounded numeric user-interface capability has been assembled and restored from a reviewed image package in CI. The generalized R22.1 byte-stage and dependency-impact functions do not sign or activate arbitrary generated programs. A valid digest establishes integrity/equality, not semantic correctness. No GPU or neural generation throughput is claimed.

## 4. Continuous logical memory (R22)

The design distinguishes operating guidance, goal working state, recorded task events, supported tool exports and reviewed reusable methods. Goal identity and verified dependencies should survive capability or runtime changes, while omissions must remain visible. Memory is data, not an authority grant.

```mermaid
flowchart TD
  G[Authenticated goal] --> H[Verified logical head]
  H --> E[Encrypted permitted event chunks]
  E --> V[Check continuity and completeness]
  V --> C[Bounded context capsule]
  C --> A[Agent reasoning and tool selection]
  A --> O[Observed outcome]
  O --> N[Append permitted event and commit head]
  N --> H
  C --> P[Report omitted / partial / missing context]
```

R22.1 implements a bounded logical journal and context selection over the existing workspace storage abstraction, with explicit incomplete/partial outcomes, and reviewed byte-region staging. It retains the prior logical workspace architecture. Tests exercise more than one hundred recorded events, long permitted output, missing chunks, duplicate requests, legacy partial history, context injection as historical data, and reviewed byte layout changes. The cloud storage and provider interfaces in these tests are fixtures; the tests are not live persistence evidence.

Provider-native process memory, browser authentication state, arbitrary interpreter variables, private reasoning, reusable credentials, and complete VM/GPU state are not guaranteed to be restored. The design calls for scoped consent, retention/deletion, supported exports and explicit reporting of missing context. A goal index, recall UI, session rehydration, retention controls and verified activation remain future integration work.

## 5. Dated engineering evidence

Evidence classes are deliberately distinct: **CI PASS** = observed test/build result; **provider readback** = configuration or provider observation; **reported user observation** = recorded user-facing evidence, not independent public replay; **NOT VERIFIED** = no sufficient evidence for the stated claim.

| Claim | Evidence status on 9 Dec 2026 |
|---|---|
| Combined CMR and Spacetime Source image | Implemented; existing runtime deployment observed READY |
| Earlier standalone runtime baseline | AWS AgentCore V12 READY, source revision 6d7d08d1166857685fbfa0817dfbd56a1fbdae5a |
| Baseline backend test run | 41 tests passed; exact-source CI succeeded; typed numeric UI contract passed |
| Latest R22.1 candidate | Source revision 003773d43dd45e5229d8bc5d414c951b74fd8aee |
| Latest candidate CI | AWS build SUCCEEDED; 46 unit/integration-contract tests passed, including five R22 foundation tests; usage contract passed |
| Fixed PNG computation | CI observed integer sum 24 |
| Pixel package compatibility | CI PASS: staged byte parity, unsigned rejection, stale manifest denial, fresh trusted source signing |
| Numeric UI package restoration | CI PASS; live owner UI acceptance not verified |
| Code interpreter | Earlier project checkpoint records direct provider PASS and user screenshot result 338350 |
| Browser | Earlier checkpoint records provider session creation and user-reported navigation to Example Domain; browser closure not verified |
| Harness same-session continuity | Earlier direct-provider marker test recorded PASS; not universal session reconstruction |
| Encrypted journal / context capsule | R22.1 scoped CI PASS; live persistence and recovery not verified |
| Task-scoped ingress and complete cross-tool artifact lifecycle | NOT VERIFIED |
| Autonomous live self-upgrade / arbitrary code generation | NOT VERIFIED |
| General GPU-assisted execution and performance advantage | NOT VERIFIED |
| Production end-to-end completion | NOT VERIFIED |

The baseline live runtime was last observed READY on 9 December 2026 ICT (8 December 2026, 21:58 UTC). The later R22.1 candidate passed its own CI; this record does not equate that build with deployment of the new candidate. Source fingerprints identify the observed private engineering revisions, not public source availability. No internal account identifiers, infrastructure endpoints, credentials, private source or raw logs are included. Independent public replay of the private tests is not claimed.

## 6. Next research and acceptance steps

1. Verify exact candidate deployment separately from build status; demonstrate an owner-scoped live goal journal, readback and reopen.
2. Demonstrate continuity across supported provider expiry or replacement; surface context gaps rather than silently losing them.
3. Complete shared artifacts and interactive browser/interpreter use, retaining resources until all dependent work finishes.
4. Verify task-scoped tool access and protected action evidence through the existing CMR/Spacetime boundary.
5. Demonstrate reviewed version activation, migration, rollback and continued goal execution without disrupting dependent consumers.
6. Measure startup, assembly, execution, persistence, restoration, p50/p95 latency, resource utilization and cost against equivalent conventional execution. Report actual observations separately from projections.
7. Complete one user-visible end-to-end goal, including actual tool results, verified persistence and eligible resource reclamation.

## 7. Citation and archival status

This dated GitHub record extends the [7 December architecture note](CMR_GPU_IMAGE_DYNAMIC_INFRASTRUCTURE_20261207.md). The public repository records the related historical DSG Spacetime publication series at [concept DOI 10.5281/zenodo.22172532](https://doi.org/10.5281/zenodo.22172532) and the previous version 1.2.0 archive at [10.5281/zenodo.23796173](https://doi.org/10.5281/zenodo.23796173). Those identifiers refer to the historical series/archive, **not** this CMR update. Direct DOI resolution could not be independently confirmed during this update; the identifiers are taken from the existing public publication record.

No new Zenodo record, DOI, release tag, license or priority/novelty claim is made by this document. A new DOI would require a separate archival publication and registrar verification.

## สรุปภาษาไทย

CMR เป็นสถาปัตยกรรมแยกจาก DSG ONE โดยใช้ Spacetime Source เป็นแกนควบคุมและ Agent Harness เป็นส่วนคิดและใช้เครื่องมือ. จุดสำคัญคือประกอบความสามารถจากภาพตามเป้าหมาย เตรียมงานถัดไปขณะทำงานปัจจุบัน ตรวจผล เก็บหลักฐานและความจำที่ได้รับอนุญาต แล้วคืนทรัพยากรเมื่อไม่มีงานพึ่งพา. R22.1 เพิ่มพื้นฐานบันทึกเหตุการณ์แบบเข้ารหัส การเลือกบริบทโดยแสดงความไม่ครบถ้วน และการปรับปรุง byte regions ที่ผ่านการ review. ผลล่าสุด AWS CI 46/46 ผ่าน แต่ไม่ใช่หลักฐานว่า R22.1 ออนไลน์หรือกู้คืนงานจริงได้ครบแล้ว. ยังต้องพิสูจน์การใช้งานต่อเนื่อง การเชื่อมเครื่องมือทั้งหมด การเปิดใช้รุ่นใหม่และ E2E จริงก่อนรับรองระบบพร้อมบริการ.
