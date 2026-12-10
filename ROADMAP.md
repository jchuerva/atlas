# Roadmap

```mermaid
flowchart TD
  P[Integration and storage POC] --> C[digikam-db-go-client MVP]
  P --> F[Fovea read-only photo MVP]
  C --> I[Iris MVP]
  F --> V[Vista MVP]
  I --> V
  F --> O[OpenClaw REST integration]
  I --> O
  O -. if needed .-> M[Future MCP]
```

1. Validate isolated storage, lifecycle, concurrency, index rebuild and native versioning. Resolve blockers through ADRs.
2. Implement the shared catalog client with verified operations and compatibility tests for Iris; add auxiliary readers incrementally.
3. Fovea photo baseline: isolated catalog discovery, supervised Python provider support and a local operator UI that captions one photo with provenance without catalog writes.
4. Fovea operations and durability: repeatable background controls, provider-aware JSON job state, safe namespaced catalog records, embeddings and a derived index; keep catalog writes blocked until validation passes.
5. Iris MVP: select one editor after roundtrip tests, preserve recipes, restore, publish preferred edit, REST. Can proceed independently of Fovea after the shared client gate.
6. Vista MVP: authenticated catalog browsing, search, logical media viewer and versions.
7. OpenClaw REST integration: search, metadata and preferred media retrieval; integrate existing video workflow. Can begin before Vista if APIs are ready.
8. Optional MCP only when justified by actual agent integration needs.

No delivery dates or effort commitments are assumed. Each project owns detailed implementation issues; Atlas tracks cross-project dependencies and decisions.
