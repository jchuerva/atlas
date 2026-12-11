# Roadmap

```mermaid
flowchart TD
  P[Integration and storage POC] --> C[digikam-db-client MVP]
  P --> F[Fovea photo and search milestones]
  C --> I[Iris MVP]
  F --> V[Vista MVP]
  I --> V
  F --> O[OpenClaw REST integration]
  I --> O
  O -. if needed .-> M[Future MCP]
```

1. Validate isolated storage, lifecycle, concurrency, index rebuild and native versioning. Resolve blockers through ADRs.
2. Implement the shared catalog client with verified operations and compatibility tests for Iris; add auxiliary readers incrementally.
3. Fovea caption baseline: read-only catalog discovery is implemented; next add supervised Python provider support and a local operator UI that trials a Florence-2 caption with provenance and without catalog writes.
4. Fovea embedding foundation: use the 14-variant comparison to validate MobileCLIP2-S2 as the provisional balanced candidate, MobileCLIP2-S0 as the faster fallback, MobileCLIP2-S3 as the higher-quality alternative, and original MobileCLIP-S3 as a v1 retrieval comparator. Benchmark the candidates on the 16 GB Mac mini M4 and isolated photo/text retrieval, then select and integrate a compatible image/text encoder only after quality, peak-memory, latency, concurrency and model-term gates pass. MobileCLIP2-B remains a resource and 512-dimension control.
5. Fovea operations and durability: add repeatable background controls, provider-aware JSON job state, safe namespaced catalog records and a derived index; keep catalog writes blocked until validation passes.
6. Fovea video and semantic search: extend discovery to cataloged videos, use the selected compatible image/text encoder for sampled frames, keep sampling, aggregation, timestamps and parent-video references as separate Fovea responsibilities, then enable and validate photo/video semantic search.
7. Iris MVP: select one editor after roundtrip tests, preserve recipes, restore, publish preferred edit, REST. Can proceed independently of Fovea after the shared client gate.
8. Vista MVP: authenticated catalog browsing, search, logical media viewer and versions.
9. OpenClaw REST integration: search, metadata and preferred media retrieval; integrate existing video workflow. Can begin before Vista if APIs are ready.
10. Optional MCP only when justified by actual agent integration needs.

No delivery dates or effort commitments are assumed. Each project owns detailed implementation issues; Atlas tracks cross-project dependencies and decisions.
