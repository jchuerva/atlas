# Integration POC

Validate the architectural foundation before implementing production services. This supersedes the earlier plugin POC. Use isolated catalog and real fixtures; no real AI, production writes, schema changes, plugin or UI required. A small Go harness is sufficient; keep it in a temporary branch or test directory of digikam-db-go-client (proposed).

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
| Recipe roundtrip | Capture real native recipe and resources, store, restore, reopen and render; compare output |
| Native versioning | Compare DB before/after digiKam native edit; reproduce external relation/history on isolated DB; test visibility |
| Grouping | RAW+JPEG, HEIC+MOV and published JPEG representative; restart and rescan |
| Publication | Replace preferred JPEG; verify thumbnail refresh, identity and relations |
| Integrity | Unchanged native schema, integrity_check OK, original hashes unchanged, no unintended sidecars |
| Recovery | Consistent backup and restore, recipe recovery after ID change |

Use fake 4D vectors: landscape [1,0,0,0], beach video [0.9,0.1,0,0], portrait [0,1,0,0], family video [0,0.9,0.1,0]. Query [1,0,0,0] ranks landscape then beach, remaining tied. Reject invalid vectors. Test hybrid video/tag filtering. No model calls needed.

## Gates

- Unsafe external writes or routine property loss block production adoption. Investigate native bridge or revise ADR; never silently work around by modifying schema.
- Recipe loss on normal operations blocks database-only editing. Deletion/reimport needs tested recovery.
- Native history failure may permit grouping fallback, but document reduced behavior.
- Auxiliary read failure does not block initial catalog-only client.
- Test representative catalog sizes (1k, 10k, 100k, optionally 500k photos plus videos) for storage, RAM, latency and index rebuild. Synthetic benchmarks are not real-world performance proof.

## Evidence

For each test record PASS/FAIL/BLOCKED/NOT RUN, version/commit, commands, expected/observed results, logs and artifacts. No claim of success based solely on compilation. Test upgrades if two versions are available; otherwise mark NOT RUN. Preserve a baseline and restore between destructive tests.
