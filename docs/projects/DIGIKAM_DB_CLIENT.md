# digikam-db-client

Independent reusable client for native digiKam SQLite databases only. The implementation language remains undecided. No Fovea index, Iris cache, REST server or MCP dependency. Domain-specific property interpretation belongs to callers.

```mermaid
flowchart LR
  I[Iris] --> C
  subgraph C[digikam-db-client]
    CAT[Catalog]
    TH[Thumbnails]
    RE[Recognition]
    SI[Similarity]
  end
  CAT --> D1[(digikam4.db)]
  TH --> D2[(thumbnails-digikam.db)]
  RE --> D3[(recognition.db)]
  SI --> D4[(similarity.db)]
```

Proposed modules: catalog/images, albums, tags, comments, properties, relations, history; thumbnails; recognition; similarity; schema, storage and transactions. Start with catalog reads and validated writes. Auxiliary databases are read-only initially; thumbnail lookup keys, face mappings and similarity formats require investigation. Do not assume image IDs directly map across databases. Provide schema/version checks, explicit read-only mode, cancellation, typed errors, short transactions and compatibility tests. Reject unsupported writes. Direct SQL is a candidate, not an approved implementation until POC passes; investigate a native bridge if needed. No generic arbitrary SQL API exposed to remote consumers.

Fovea is an independent service and does not depend on this client. Keep its catalog integration behind the Fovea boundary; this client remains a catalog integration for callers such as Iris.
