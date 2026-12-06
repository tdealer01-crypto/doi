# DSG Continuous Materialization Runtime (CMR)
## GPU-assisted image-encoded capability assembly and goal-first infrastructure

Design record: 2026-12-07. Status: public-safe architecture proposal, with limited CPU prototype evidence. The browser is one example, not the scope of the architecture. See [browser experiment](CMR_BROWSER_SNAPSHOT_EVIDENCE_20261207.md). Related historical publication series: [concept DOI](https://doi.org/10.5281/zenodo.22172532) and [v1.2.0 archive](https://doi.org/10.5281/zenodo.23796173). Neither DOI denotes this new record.

## 1. Central proposition
Infrastructure is a path toward the user's goal, not an end to be perfected before work begins. Use an existing physical and authorized infrastructure substrate to construct task-scoped software capabilities as needed. Prepare the path ahead, run the current segment, verify and serialize completed capabilities behind it, mark the permanent integration point, reclaim resources, and continue. A separate repair team installs validated capabilities permanently without unnecessarily blocking forward execution.

The intended scope includes supported functions, libraries, API adapters, browser automation, network clients, data pipelines, inference modules, verification engines, workers, backends, and isolated virtual computers. This is an architectural objective, not a demonstrated universal ability to instantiate every system from an image.

## 2. Physical substrate and functional separation
- GPU: parallel image/byte transforms, tensor and graph computation, suitable kernels, optional device-side scheduling and reusable memory pools where supported.
- CPU/host: operating system, drivers, general-purpose code, browser, networking, process/container/microVM lifecycle and storage I/O.
- Existing infrastructure: physical compute, RAM, VRAM, storage, network, isolation and authorized service endpoints. No claim of creating physical resources from nothing.
- DSG Brain/EVO and Goal-first: interpret the goal, choose routes, estimate resources, generate and revise dependency-aware plans.
- Graph analysis and SMT/Z3: model constraints and verify applicable invariants; graph Laplacian alone does not solve arbitrary scheduling or permission constraints.
- Spacetime: single governance control point for authorized execution, scoped credentials, evidence and durable coordination.
- Capability Registry: persistent immutable, content-addressed packages, image representations, provenance, test contracts and repair pins.
- Forward Team: execute task-scoped capabilities and continue toward user outcomes.
- Repair Team: consume pins, integrate validated capabilities at permanent targets, test and deploy under existing authority.

GPU acceleration is conditional on workload suitability, device support and measured performance. A GPU does not automatically replace a CPU, OS, hypervisor or network policy.

## 3. Image as executable-capability representation
Store reconstructable bytes rather than asking a vision model to guess source from a screenshot. A capability package may contain source, compiled artifact, dependency lock, build recipe, execution graph, interface and authorization contract, recovery rules, test definitions, target integration and evidence references. Image encoding is reversible transport/storage; it is not encryption. Optional spatial block layouts could map independent computation units onto GPU work groups; this is a research direction, not a tested implementation.

Reference image envelope used in the browser experiment: single-frame RGB lossless PNG, 8-byte magic DSGCMR01, 8-byte unsigned big-endian payload length, 32-byte SHA-256 digest, payload, zero padding. Validate size, digest, format, archive contents and trusted provenance before restoration. A hash alone is not authentication. Never store reusable secrets, tokens, cookies or unredacted memory in a capability image. Use current authorized credential bindings at execution time.

A serialized software package differs from a full process, VM, or GPU state snapshot. Full state restoration requires compatibility and explicit handling of volatile memory, I/O, external sessions and dependencies.

Transport observations: prior receiver reports identified JPEG conversion and truncated PNG. Local Base64 round trip was reported verified. Preserve original bytes via file transport or Base64; compression-resistant spatial encoding and error correction are future work. Repair pin CMR-TRANSPORT-001 remains open.

## 4. Moving execution window
At logical time t:
- Ahead: discover missing capabilities, select available authorized routes, resolve dependencies, reserve bounded resources and prepare the next executable wave.
- Current: restore or assemble the smallest sufficient isolated runtime; execute the approved action and collect actual output.
- Behind: verify effects, commit evidence and snapshot, create a durable repair pin where applicable, release resources only after dependent consumers and persistence complete.
- Separate repair lane: restore the pinned source, integrate into the existing system, verify and close the pin.

Preparation, execution and reclamation may overlap when dependencies permit. Speculative preparation never authorizes unapproved external effects. Use dependency barriers and bounded lookahead, not unconditional parallel execution.

For every resource dimension d and time t:
sum(active reservations[d,t]) + headroom[d,t] <= available capacity[d,t].

Track CPU, GPU, RAM, VRAM, disk, network, time and budget. Memory reuse is not the same as releasing billable cloud capacity. A sequence can exceed resident working-set size only when dependencies and intermediate storage permit. No fixed speed or capacity is promised.

## 5. End-to-end operational algorithm
0. Read current durable checkpoint, source identity, prior evidence and user goal; do not restart completed work without reason.
1. Classify blockage: missing tool, incompatible dependency, unavailable provider, resource constraint, legitimate authorization denial, or uncertain external state.
2. Prefer a working existing route; otherwise search verified compatible snapshots and permitted temporary alternatives.
3. Recompute entire E2E plan revision: completed steps, remaining dependencies, impact, resource estimates, authorized actions and completion criteria. Preserve unaffected evidence.
4. Prepare next independent wave while executing the current one where feasible.
5. Materialize temporary capability inside a supported isolated environment. Verify provenance, dependencies, bounds and current authorization. Use approved existing host/network services.
6. Execute the actual action; capture provider readback, outputs and resource metrics. Use idempotency and reconcile uncertain side effects before retrying.
7. Verify the action against acceptance criteria. PASS requires evidence, FAIL requires diagnosis/revision, BLOCK requires exact missing prerequisite; continue unaffected authorized work.
8. On success persist capability snapshot, verified evidence, durable checkpoint and repair pin for permanent integration. Bind records to artifact digest, source revision, job/action and plan revision. Verify committed persistence before cleanup.
9. Release temporary runtime, allocated resources and task-scoped credential leases after dependents complete. Continue the next wave without waiting for permanent repair.
10. Repair team claims pin, checks target revision, restores reviewed source, integrates and tests, then promotes only when authorized and verifies actual deployment. Reopen on failure; never mark closed from a code change alone.
11. Completion gate verifies the original user-visible goal across the final plan; outstanding unrelated repair pins do not alone prevent completion.

Do not repeatedly request approval for an action already validly authorized. A new route must still be covered by current authority and provider policy; a snapshot or prior user access cannot confer new permissions. Never evade host restrictions or treat a different tool's result as proof of the restored tool.

## 6. Lifecycle and durable handoff
Capability: DORMANT -> MATERIALIZING -> READY -> RUNNING -> VERIFYING -> SNAPSHOT_COMMITTED -> RELEASED. Restore to a new ephemeral instance on demand, or hand off for permanent integration.
Repair: OPEN -> CLAIMED -> INTEGRATING -> TESTING -> DEPLOY_VERIFY -> CLOSED_VERIFIED. FAIL and BLOCK remain explicit; retry with revision and evidence.
Required repair pin fields: pin_id, goal/job/action IDs, plan_revision, root_cause (observed or unknown), original route, successful temporary route, snapshot digest and storage reference, evidence references, source SHA or artifact identity, dependency manifest, integration target, authorization scope, acceptance tests, owner, status and timestamps. Record unresolved cause rather than guessing.
Use durable, idempotent handoffs so crashes, duplicate deliveries or concurrent repairs do not lose work or overwrite newer state. Keep evidence immutable; validate reuse against changed source, policy and dependencies.

## 7. Costs and evaluation
Compare equivalent useful actions across ordinary persistent tools, CPU bytecode/serialized packages, ephemeral host runtimes, image decoding, and GPU-assisted assembly. Measure cold/warm startup, decode/build time, peak RAM/VRAM, throughput, utilization, network and storage overhead, cost per verified user outcome, cleanup completeness and repair backlog. Separate actual cloud bills from allocation estimates. The earlier illustrative T4 ten-minute cost is not a benchmark or guarantee of a whole computer being assembled on GPU.

## 8. Evidence matrix and research roadmap
| Claim | Status |
|---|---|
| Reversible PNG capability package and local source restoration | Scoped CPU prototype PASS as recorded in companion note |
| Offline restored Chromium execution | Historical local receipt PASS as recorded in companion note |
| Receiver opens browser | USER_REPORTED_SUCCESS; remote primary receipt not yet attached |
| General GPU-assisted image-to-runtime assembly | PROPOSED / NOT TESTED |
| Overlapping prepare/run/snapshot/reclaim with measured GPU execution | PROPOSED / NOT TESTED |
| General backend, worker, API and virtual computer assembly | PROPOSED / NOT TESTED |
| Permanent restoration via repair team and independent continued work | PROPOSED / NOT TESTED |
| Production integration and whole-system E2E | NOT VERIFIED |

Next controlled experiments: CPU/GPU reversible encoding comparison; two independent small modules in a moving execution window; authorized offline backend fixture; isolated temporary computer on compatible host; durable pin and permanent integration test; independent replay with receipts and resource metrics. Test corrupted images, stale dependencies, denied permissions, resource exhaustion, crash recovery and cleanup. GPU path must be measured on actual hardware; no simulated result may be represented as hardware proof.

## 9. Publication boundary
Public-safe design description and scoped evidence only; no private production source, credentials or internal deployment secrets. This record does not assert novelty over all prior art, patent rights, independent live E2E, production acceptance or a newly assigned DOI. Existing release tags and DOI metadata remain unchanged. A future archival release must follow the publication gates and obtain its actual DOI from the registrar.
