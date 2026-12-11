# Integration POC

Validate the architectural foundation before implementing production services. This supersedes the earlier plugin POC. Use isolated catalog and real fixtures; no production writes, schema changes or plugin is permitted. The shared-client storage harness covers native catalog integration, while Fovea requires separate model, worker-isolation and operator-control checks.

| Test | Acceptance evidence |
|---|---|
| Native schema inspection | Exact version, table/trigger/index definitions, baseline integrity |
| Catalog reads | Correct paths, types, tags, ratings, comments, groups |
| External writes | Add namespaced tags/comments/properties without losing manual data; UI refresh behavior documented |
| Property persistence | Restart, rescan, reread metadata, maintenance; compare values |
| Lifecycle | Rename, move, copy, delete/reimport, NAS disconnect; record ID changes and recovery |
| Concurrent access | digiKam plus two external writers; no lost updates, corruption or unbounded locks |
| Payload size | Test 10 KB, 100 KB, 1 MB, 10 MB properties; measure latency and size |
| Auxiliary reads | Inspect thumbnail, recognition and similarity mappings; no writes |
| Derived index | Store deterministic vectors, build index, search, delete/rebuild from catalog alone; equivalent results |
| Index updates | Incremental changes, deletions and interrupted rebuild recovery |
| Model providers | Validate Florence-2 captions first, then benchmark the MobileCLIP recommendation on the 16 GB Mac mini M4: MobileCLIP2-S2 as the provisional balanced candidate, S0 as the faster fallback, S3 as the higher-quality alternative, original MobileCLIP-S3 as a v1 comparator and MobileCLIP2-B as a resource/dimension control; measure personal-library proxy quality, startup and steady latency, peak RAM, failure modes, cost, privacy and model/version provenance on isolated inputs |
| Provider configuration | Select providers independently by capability; reject unsupported assignments |
| Model applicability | Record the exact Apple weight terms and resolve whether their research-only, non-commercial and revocable conditions permit the intended Fovea use; do not infer clearance from the MIT code license |
| Semantic photo/video search | Match compatible text queries to photo and sampled-video-frame embeddings from the same model/revision, reject incompatible spaces, validate frame sampling and aggregation separately, retain matched-frame timestamps and validate retrieval and video ranking |
| Python runtime and isolation | Reproducible environment; a failed or exhausted model worker leaves the API and controls available |
| Worker limits | Configured concurrency stays within measured memory limits; increasing jobs does not silently load extra model copies |
| Discovery and controls | Selected catalog folders and scan intervals work; pause, resume, stop and skip preserve recoverable state |
| Operator state | JSON configuration and resumable job state survive safe restart and recovery; updates are versioned and atomic |
| Recipe roundtrip | Capture real native recipe and resources, store, restore, reopen and render; compare output |
| Native versioning | Compare DB before/after digiKam native edit; reproduce external relation/history on isolated DB; test visibility |
| Grouping | RAW+JPEG, HEIC+MOV and published JPEG representative; restart and rescan |
| Publication | Replace preferred JPEG; verify thumbnail refresh, identity and relations |
| Integrity | Unchanged native schema, integrity_check OK, original hashes unchanged, no unintended sidecars |
| Recovery | Consistent backup and restore, recipe recovery after ID change |

Use fake 4D vectors: landscape [1,0,0,0], beach video [0.9,0.1,0,0], portrait [0,1,0,0], family video [0,0.9,0.1,0]. Query [1,0,0,0] ranks landscape then beach, remaining tied. Reject invalid vectors. Test hybrid video/tag filtering. The deterministic storage/index checks need no model calls; model-provider and worker-isolation checks use isolated test media separately.

## Gates

- Unsafe external writes or routine property loss block production adoption. Investigate native bridge or revise ADR; never silently work around by modifying schema.
- Recipe loss on normal operations blocks database-only editing. Deletion/reimport needs tested recovery.
- Native history failure may permit grouping fallback, but document reduced behavior.
- Auxiliary read failure does not block initial catalog-only client.
- A provider that exceeds the verified M4 memory, quality, latency, privacy or cost target blocks production use. Published iPhone 12 Pro Max latency and ImageNet/retrieval scores are not substitutes for target-host evidence. Unresolved model-term applicability also blocks production use. Lost job state or a failed model worker that takes down operator controls blocks production use.
- No MobileCLIP variant, runtime or concurrency setting is selected until the recommendation's M4 and personal-library retrieval gates pass.
- Test representative catalog sizes (1k, 10k, 100k, optionally 500k photos plus videos) for storage, RAM, latency and index rebuild. Synthetic benchmarks are not real-world performance proof.

## Evidence

For each test record PASS/FAIL/BLOCKED/NOT RUN, version/commit, commands, expected/observed results, logs and artifacts. No claim of success based solely on compilation. Test upgrades if two versions are available; otherwise mark NOT RUN. Preserve a baseline and restore between destructive tests.
