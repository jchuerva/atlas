# Fovea — Media Analysis & Search

All-Python service that owns AI analysis and semantic search, not photo editing. It provides a local operator web UI, a REST API, background processing and a derived vector index. The repository currently contains design documentation; implementation and integration safety have not been validated.

```mermaid
flowchart LR
  UI[Local operator UI] --> API[REST API]
  API --> CFG[Configuration and controls]
  CFG --> D[Catalog discovery]
  D --> Q[Bounded processing queue]
  Q --> W[Supervised Python model worker]
  W --> P[Capability-specific provider]
  P --> R[Tags, descriptions and embeddings]
  R -. after write validation .-> DB[(digikam4.db)]
  Q --> J[(JSON operational state)]
  CFG --> J
  J --> UI
  DB --> B[Derived index builder]
  B --> IDX[(fovea-index.db)]
  API --> S[Search]
  S --> DB
  S --> IDX
```

Discovery is limited to media already present in the configured catalog and folder scope; Fovea must not scan unrelated filesystem paths. The initial workflow is one local photo: run a Florence-2 candidate caption, show provider/model provenance and job state, and leave the catalog and originals unchanged. Later workflows add repeatable controls, validated durable records, and semantic search.

The UI configures catalog and folder scope, provider selection, concurrency and discovery interval, then starts, pauses, resumes, stops or skips jobs. Configuration and resumable job state use service-owned JSON files. Inference runs in separately supervised Python processes so model failure or memory pressure does not take down the API and controls. Provider selection is per capability; Florence-2 is a captioning candidate, SigLIP 2 is an embedding candidate, and Apple Vision is a possible macOS provider. None is selected for production.

Persist reusable results only after isolated catalog-write validation. Versioned records identify capability, provider, model revision, source fingerprint, processing-contract version, status and analysis time. A visible tag may be an operator marker but is not proof that analysis is current. The index is always derived and rebuildable from persisted compatible embeddings without originals or inference. Manual tags, comments, ratings and captions must survive Fovea writes.

REST exposes proposed catalog, search and operations families. The initial operator UI is local-only; remote access needs a separate authentication, authorization and transport-security design. Retry, stop/pause semantics, JSON schemas, taxonomy, video sampling, stable media identity, model defaults, vector engine and API payloads remain open.
