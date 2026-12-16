# Storage and data model

| Store | Owner | Policy |
|---|---|---|
| digikam4.db | digiKam; Fovea/Iris own namespaced records | Authoritative catalog, conditional on validation |
| thumbnails-digikam.db | digiKam | External read-only initially |
| recognition.db | digiKam | External read-only initially |
| similarity.db | digiKam | External read-only initially |
| fovea-index.db | Fovea | Derived, disposable |
| Fovea configuration and job state JSON | Fovea | Service-owned, versioned local operational state |
| Iris render cache | Iris | Derived, disposable |
| Synology originals | User | Persistent, immutable during processing |
| Published edits | Iris | Derived outputs; retain archival renders when exact reproduction matters |

## Data architecture

```mermaid
flowchart TD
    F["Fovea CLI"]
    CA["Fovea catalog adapter"]
    C["digikam-db-client"]
    DK["digiKam"]

    F --> CA

    subgraph Native["digiKam · Native Databases"]
        D1[("digikam4.db")]
        D2[("thumbnails-digikam.db")]
        D3[("recognition.db")]
        D4[("similarity.db")]
    end

    DK --> D1
    DK --> D2
    DK --> D3
    DK --> D4

    CA -->|read-only discovery| D1
    CA -->|"safe apply: ImageComments,<br/>florence/&lt;label&gt; tags, fovea/florence/* markers"| D1

    CA -.->|future| C
    C -.-> D1
    C -.-> D2
    C -.-> D3
    C -.-> D4

    subgraph Local["Fovea · Local State (no database)"]
        R[("settings.yaml")]
        RUNS[("runs/RUN_ID/*.json")]
        G["Generated captions / tags"]
        AP["Approved values"]
        P["Model ID + revision · source path + SHA-256"]
        RC["Receipts · errors · catalog backups"]

        RUNS --- G
        RUNS --- AP
        RUNS --- P
        RUNS --- RC
    end

    subgraph Future["Fovea · Planned"]
        E["Image / text embeddings"]
        VF["Sampled video frames"]
        IDX[("Derived search index<br/>rebuildable")]
        E --- IDX
        VF --- IDX
    end

    F --> R
    F <--> RUNS
    F -.-> E
    F -.-> VF

    classDef planned fill:#f3f4f6,stroke:#6b7280,color:#374151,stroke-dasharray:5 5
    class C,E,VF,IDX planned
```

Dashed lines and grey dashed nodes are planned, not implemented.

## Native catalog tables

Candidate mapping (verify exact schema and semantics for installed version): Images, Albums, ImageMetadata, VideoMetadata, Tags, ImageTags, ImageComments, ImageRelations, ImageHistory, ImageProperties. Use native tags and comments for discoverability. Use ImageProperties for namespaced application data. Do not add tables, triggers or indices to digiKam databases.

`ImageProperties` is a native image ID / property / text value store. Its existence does not guarantee third-party lifecycle stability. Physical image deletion may cascade to properties; copies may inherit them. Validate rescans, moves, copies, deletion and upgrades.

## Proposed property contracts

| Namespace | Examples |
|---|---|
| Fovea | `fovea.source`, `fovea.processing`, `fovea.analysis.photo`, `fovea.analysis.video`, `fovea.embedding.visual`, `fovea.embedding.text`, `fovea.frame.0001.analysis`, `fovea.frame.0001.embedding.visual` |
| Iris | `iris.manifest`, `iris.version.<id>.metadata`, `iris.version.<id>.revision.<n>` |

Use versioned JSON envelopes. Fovea analysis records include capability, provider/model identity and revision, processing-contract version, analysis time, source fingerprint and result status. A visible processed marker is not authoritative provenance by itself. Embeddings: model ID/revision, dimensions, normalization, source fingerprint, encoding, Float32 little-endian Base64 vector (proposed). Photos and sampled video frames must use the same selected image encoder revision as the matching text-query encoder; changing model, revision, dimensions or normalization requires reanalysis. Fovea separately owns frame sampling, aggregation, timestamp and parent-video metadata. Fovea's configuration and resumable operational state are separate service-owned JSON files; define crash-safe updates, recovery and retention before production use. Recipes preserve exact native bytes, editor/version, source fingerprint, resource manifest and revision ID. Small resources may be inline; large required resources may need persistent content-addressed NAS storage and backup. No permanent sidecars is a target, not a reason to discard required resources.

## Logical media identity

```mermaid
flowchart TD
  A[Logical photo] --> R[RAW original]
  A --> J[Camera JPEG]
  A --> P[Preferred published edit]
  R --> E[Virtual recipes and revisions]
  L[Logical Live Photo] --> H[HEIC or JPEG]
  L --> M[Paired MOV]
  V[Independent video] --> F[Timestamped frame analysis]
```

Use native relations where verified; distinguish same-capture pairs from arbitrary groups and bursts. Numeric image IDs may change after reimport. Use source fingerprints, collection/path identity and stable edit IDs for reconciliation; identical hashes alone do not prove the same logical asset. Attach recipes to the actual edited source. Avoid duplicate search results and analysis of published derivatives unless explicitly needed.

## Index lifecycle

```mermaid
flowchart LR
  DB[(Stored original embeddings)] --> B[Index builder]
  B --> IDX[(Derived vector index)]
  Q[Query embedding] --> S[Search engine]
  IDX --> S
  DB --> S
  S --> R[Hydrated results]
```

Index rebuild must require only a consistent catalog snapshot, not NAS access or inference. Query embedding generation still needs a compatible model. Changing embedding models requires reanalysis. Incremental updates must handle deletion, version changes and interrupted rebuilds. Engine and quantization remain undecided.

## Durability

Use short transactions, bounded busy retries, source identity checks and atomic manifest/revision updates. Never hold a write transaction during inference or rendering. Do not change digiKam journal settings without validation. SQLite serialization does not guarantee application cache consistency. Back up using a consistent SQLite backup mechanism; do not copy a live main file alone. Export recoverable Iris recipe archives as backups, not a second active catalog. Back up required external resources. Test restore before relying on database-only recipes.
