# Publication Status

## v1.3.0 archival documentation — provider publication confirmed 10 December 2026

**PUBLISHED_METADATA_VERIFIED — archive-byte and exact Git tree verification pending.** [Zenodo API record 24988682](https://zenodo.org/api/records/24988682) reports `published`, version 1.3.0, publication date 2026-12-08 (UTC; 2026-12-09 ICT), DOI [10.5281/zenodo.24988682](https://doi.org/10.5281/zenodo.24988682), concept DOI 10.5281/zenodo.22172532, CC BY-NC-ND 4.0, archive size 150090 bytes and provider MD5 `28eb354a2d982b49b89d6a7fbc62dd9a`. The archive bytes were not independently downloaded in this review. The [CMR architecture progress record](docs/CMR_ARCHITECTURE_PROGRESS_20261209.md) reports 46 exact-source R22.1 CI tests; live recovery, activation and production E2E remain unverified. CMR is separate research; it is not automatically included in a standalone technology sale. Historical v1.2.0 byte verification below remains valid only for its immutable archive.

**Formal proof correction:** [2026-12-10 erratum](docs/FORMAL_VERIFICATION_ERRATUM_20261210.md) documents the inconsistent historical January model and a locally solver-checked public reference model. Not a runtime certification.

**Natural-language mathematical verification:** [evaluation supplement](docs/NATURAL_LANGUAGE_FORMAL_VERIFICATION_20261210.md) records source-inspected finite-encoding Z3 verification, reported component checks, the unverified semantic-fidelity boundary and the proposed 600-case benchmark (NOT RUN). Standalone evaluation only.

## Production website ship proof — 2 November 2026

**Owner-observed website RELEASE PASS; external no-login current-serving Python replay PASS (2 Nov 2026, exit 0, exact source/digest plus all nine public URLs).** Exact pinned source SHA: `ccee11e6220af294da39353192622d99844de1b5`. Exact image digest: `sha256:e375163cc279ce39f03acfbf1f5220354f21ee99e56f5dc1fad9b918f99a6320`. [Private workflow run 41481778354](https://github.com/tdealer01-crypto/DSG-Private-Production-Runtime/actions/runs/41481778354) completed successfully on retry job `125413476223`; owner-authenticated AWS SSM/ECR readback matched. Public proof: [report](docs/DSG_ONE_WEBSITE_SHIP_PROOF_20261102.md) · [JSON](docs/evidence/DSG_ONE_WEBSITE_SHIP_20261102.json) · [independent Python public-site probe](docs/verify_dsg_one_website_ship.py).

**Not a v1.3.0 release:** private OIDC/CI attestation cannot be replayed anonymously, Workroom Claim→Checkpoint→Resume is NOT VERIFIED, and at that historical date no v1.3.0 DOI had been issued. The immutable historical v1.2.0 publication remains unchanged.

## v1.3.0 documentation candidate — 2 November 2026

**Historical state on 2 November 2026: v1.3.0 VERSION RELEASE NOT PUBLISHED.** This public status update is documented in [status](docs/STATUS_V1_3_0_20261102.md), [JSON](docs/evidence/STATUS_V1_3_0_20261102.json), and [reproduction instructions](docs/VERIFY_STATUS_V1_3_0.md). It is not a new version DOI or independent runtime E2E proof. The independently replayable historical **v1.2.0** archive below is unchanged.

Historical byte-verified package: **DSG Spacetime v1.2.0 — Production Evidence and Reproduction Protocol**.

Status: **PUBLISHED_VERIFIED — GitHub release and Zenodo archive checked against the exact release commit**.

| Publication check | Observed result |
| --- | --- |
| GitHub Release | [v1.2.0](https://github.com/tdealer01-crypto/doi/releases/tag/v1.2.0), public, not draft/prerelease |
| Release commit | `1880eb4519e0d1b7cf6b7b598d710d34779647c7` |
| GitHub commit signature | `verification.verified=true` |
| Exact-main publication guard | PASS, run `41018811717` |
| Zenodo version DOI | [10.5281/zenodo.23796173](https://doi.org/10.5281/zenodo.23796173) |
| Concept DOI | `10.5281/zenodo.22172532` |
| Provider record | [23796173](https://zenodo.org/records/23796173), version 1.2.0, published 2026-10-30 |
| Downloaded archive | 66,697 bytes; 24 file blobs all match the exact release Git tree |
| Archive MD5 | `c4772614bdce84b343404a20b9eb3d5a` (matches provider metadata) |
| Archive SHA-256 | `ded472103bba0dbf5518f7eaf869bdf5f7c1e10df611be427fc30916ddd4465b` |
| Verified at | 2026-10-30T07:19:26.963979+00:00 |

This publication archives public-safe documentation and a dated empirical evidence summary. **Publication/archive verification is not independent Production E2E reproduction.** The original private Ed25519 CI payload remains private and anonymous signature replay is not available.

- Evidence source: PR #15, merge `02244191d716d8a2438fcb4350c5d02fa1c392f4`.
- Release preparation: PR #16; immutable release tag `v1.2.0`.
- [Machine-readable publication verification](docs/evidence/PUBLICATION_V1_2_0.json).
- [No-credential release-byte verification](docs/VERIFY_RELEASE_V1_2_0.md).
- [Release notes and public announcement](docs/RELEASE_V1_2_0.md).
- [Public evidence page — ไทย / English](https://dsg-public-evidence.shipstatic.com), published with no expiry requested.
- GitHub profile announcement: **PUBLISHED_VERIFIED** — [profile README](https://github.com/tdealer01-crypto/tdealer01-crypto/blob/main/README.md), commit [`09479be`](https://github.com/tdealer01-crypto/tdealer01-crypto/commit/09479be5c61a9e8ca94c51abfab2746db715502b), committed 2026-10-30T07:30:20Z. GitHub API readback matched the submitted README, with its previous content preserved. The earlier connector `403` was resolved after the owner added this repository to the installation. This profile commit is unsigned; the separately verified archival release signature is unchanged. Other social-network publication is not claimed.

- Public agent access: **PASS** — anonymous [llms.txt](https://dsg-public-evidence.shipstatic.com/llms.txt), [empirical JSON](https://dsg-public-evidence.shipstatic.com/evidence.json), Markdown and OpenAPI; all 13 GET resources and HEAD evidence read passed. Stable-domain responses allow cross-origin reads and indexing. Firecrawl followed the discovery index to the JSON and returned the same archived public evidence. [Verification receipt](docs/evidence/PUBLIC_AGENT_ACCESS_20261030.json).

The frozen archive contains the honest pre-ingestion pending status present when its GitHub release was made. This later confirmation records the provider-assigned DOI without changing that release tag or its archived bytes. Cite the DOI for the immutable package; read this status file for post-publication verification.

# Verified historical v1.1.0 archive

Status: **VERIFIED — DSG SPACETIME v1.1.0 AI AGENT SYSTEM DOI PUBLISHED**

Release: **DSG Spacetime v1.1.0**

This public repository is the sanitized publication/citation surface for DSG Spacetime. It is separate from the private production implementation.

## Verified publication evidence

- GitHub Release `v1.1.0` is published, not draft/prerelease.
- release target commit: `a6f10c88d474ee289e9be1e9158d575fd76d3220`.
- that commit passed the public publication guard on `main`.
- Zenodo ingested the release as **DSG Spacetime**, version **1.1.0**.
- v1.1.0 version DOI: **10.5281/zenodo.22755320**.
- concept DOI across versions: **10.5281/zenodo.22172532**.
- previous v1.0.0 version DOI remains **10.5281/zenodo.22172533**.
- public repository license remains **CC BY-NC-ND 4.0** (`CC-BY-NC-ND-4.0`).

## v1.1.0 release scope

The v1.1.0 public package documents the **DSG AI Agent System as a whole** at an implementation-safe level.

The public scope covers the relationship between:

- AI Agent / reasoning,
- Automation Spacetime,
- Core Spin,
- Governance Spacetime,
- Nodes and governed Routes,
- approved execution adapters/capabilities,
- durable evidence, verification and proof.

Individual tools such as browser automation, source control, cloud APIs, databases, models or payment systems are capabilities within the architecture, not the release subject by themselves.

The publication does not contain production source code, private governance algorithms, internal policy rules, private prompts, private tests, secrets, credentials, customer data, sensitive deployment topology or private repository history.

## Citation guidance

Use **10.5281/zenodo.22755320** to cite the exact v1.1.0 AI Agent System archival release.

Use **10.5281/zenodo.22172532** to cite the DSG Spacetime concept across versions.

Use **10.5281/zenodo.22172533** only when citing the previous v1.0.0 archival release.

## Boundary

This verification is for the sanitized public publication/citation package. It does not publish, relicense or expose private DSG implementation, private algorithms, prompts, secrets, customer data or private repository history.

