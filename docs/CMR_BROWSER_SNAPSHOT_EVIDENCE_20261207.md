# DSG Spacetime — Continuous Materialization Runtime / Browser Capability Snapshot V2

Record date: 2026-12-07 (publication preparation). Experiment artifacts dated 2026-12-06.
Status: PUBLIC-SAFE EVIDENCE NOTE / NEW DOI NOT ASSIGNED.
Related historical archive: [DSG Spacetime v1.2.0](https://doi.org/10.5281/zenodo.23796173); series concept DOI: https://doi.org/10.5281/zenodo.22172532. These identify earlier archives, not this experiment.

## Research proposition
Infrastructure is a path to a user goal, not an end in itself. When an authorized capability is unavailable, prepare an isolated, task-scoped alternative on existing infrastructure; execute and verify it; persist a content-addressed capability snapshot and evidence; create a repair pin for permanent integration; release temporary resources and proceed with independently executable work. The repair team consumes the pin separately. A snapshot is not a grant of authority. Current authorization, resource limits and dependency validity must be checked on every restoration.

The proposed pipeline overlaps preparation of future work, current execution and verification/snapshot/reclamation of completed work where dependencies permit. GPU acceleration, runtime overlap, and permanent installation are hypotheses, not established results of this experiment.

## Experiment and verification scope
A prototype packages browser automation source and two supporting text files into a ZIP payload encoded in RGB pixels of a lossless PNG. The receiver validates the envelope, digest and archive contents before reviewing and reconstructing the temporary runtime. SHA-256 checks integrity, not publisher identity or authorization. This is serialized source, not a full browser process or VM memory snapshot.

Local artifact recheck: PNG 35 x 35 RGB, 3741 bytes; header magic DSGCMR01; payload length 3624 bytes; valid embedded SHA-256, zero trailing padding, ZIP CRC check successful. Base64 decoding reproduced the PNG byte-for-byte.

| Check | Result |
|---|---|
| Local image decoding and three-file archive recovery | PASS |
| Local Base64-to-PNG byte equality | PASS |
| Local offline Chromium fixture / JavaScript | Historical local receipt: OFFLINE_PASS (JS_OK), cleanup=true |
| Local live navigation to example.com | BLOCK in saved receipt: host network policy denied |
| Receiver-side image transport | Prior receiver reports: JPEG conversion / damaged PNG caused integrity failure |
| Receiver-side live opening | USER_REPORTED_SUCCESS: user stated the browser opened; original remote execution receipt, HTTP status, URL, screenshot, artifact binding and cleanup evidence not supplied in this record |
| Independent live browser E2E | NOT VERIFIED |
| GPU runtime / comparative performance / cost | NOT TESTED |
| Production integration | NOT VERIFIED |

## Artifact identities
PNG SHA-256: `e954e11a6638a1b1d77640020feb026d0f0195388fd4aab4545c80015aba299c`
Embedded ZIP payload SHA-256: `bd22ee1fcdd48b589a543ec750390ecdbb202cd5e7094b00ba3d81db402517e8`

| Recovered file | Bytes | SHA-256 |
|---|---:|---|
| browser.py | 5341 | a38430ce2ec3501d7982e3e54c0f65d3478be626bc81eefa03223d5634929fe8 |
| requirements.txt | 19 | df7696acf1e200684a962c8b7cb25363273b8239093235e68bb3f60231a9799f |
| README.txt | 2333 | 5912295ba98f1720c7a9c283f61667c390a54b105f68a1fed1b5da44a12efb22 |

Only hashes and scoped observations are published here, not the executable snapshot or private implementation. Consequently an anonymous reader cannot independently reconstruct the program from this note alone.

## Repair pin CMR-TRANSPORT-001
OPEN. Image delivery altered or truncated pixel data; preserve original bytes via verified file transport or Base64. Local Base64 round trip passed. A compression-resilient visual encoding with error correction remains future work; do not accept a corrupted payload. Continue permitted experiments without waiting for permanent repair.

## Next evidence and publication gates
Obtain receiver's original artifact hash, actual navigation receipt, HTTP status and final URL, screenshot, runtime identity, timestamps and cleanup result. Verify these belong to the restored browser, not an unrelated browser tool. Preserve provider policy and authorization. Benchmark GPU and CPU separately; no performance or cost advantage is claimed. Integrate permanently only after reviewed tests and authorization.

This note is a dated research observation for the existing DSG Spacetime publication series, not a v1.3.0 release, a new DOI, a claim of novelty/priority over all existing work, or whole-system production acceptance. Release metadata and existing publication gates remain unchanged.
