# Roadmap

```mermaid
flowchart TD
  P[Integration and storage POC] --> C[digikam-db-go-client MVP]
  C --> F[Fovea MVP]
  C --> I[Iris MVP]
  F --> V[Vista MVP]
  I --> V
  F --> O[OpenClaw REST integration]
  I --> O
  O -. if needed .-> M[Future MCP]
```

1. Validate isolated storage, lifecycle, concurrency, index rebuild and native versioning. Resolve blockers through ADRs.
2. Implement shared client with verified catalog operations and compatibility tests; add auxiliary readers incrementally.
3. Fovea MVP: small fixture analysis, model benchmark, tags/descriptions, video frames, stored embeddings, derived index, REST.
4. Iris MVP: select one editor after roundtrip tests, preserve recipes, restore, publish preferred edit, REST. Can proceed independently of Fovea after shared client gate.
5. Vista MVP: authenticated catalog browsing, search, logical media viewer and versions.
6. OpenClaw REST integration: search, metadata and preferred media retrieval; integrate existing video workflow. Can begin before Vista if APIs are ready.
7. Optional MCP only when justified by actual agent integration needs.

No delivery dates or effort commitments are assumed. Each project owns detailed implementation issues; Atlas tracks cross-project dependencies and decisions.
