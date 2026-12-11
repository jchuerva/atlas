# Fovea — Media Analysis & Search

All-Python service that owns AI analysis and semantic search, not photo editing. Read-only catalog discovery and a loopback settings check are implemented. AI analysis, the broader operator controls and REST API, durable writes, semantic search and the derived index remain planned; real-catalog integration safety has not been validated.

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

Discovery currently finds cataloged photos in the configured catalog and folder scope; Fovea must not scan unrelated filesystem paths. The first planned AI workflow is one local photo: run a Florence-2 caption trial, show provider/model provenance and job state, and leave the catalog and originals unchanged. Video discovery and processing are later work.

The UI configures catalog and folder scope, provider selection, concurrency and discovery interval, then starts, pauses, resumes, stops or skips jobs. Configuration and resumable job state use service-owned JSON files. Inference runs in separately supervised Python processes so model failure or memory pressure does not take down the API and controls. Provider selection is per capability: Florence-2 comes first for captions, followed by MobileCLIP for compatible image and text embeddings. MobileCLIP will embed photos and sampled video frames, while its matching text encoder embeds search queries for photo/video semantic search; it is not a native video-understanding model. Apple Vision is a possible later macOS provider. Exact variants, runtimes and production defaults remain unselected.

Persist reusable results only after isolated catalog-write validation. Versioned records identify capability, provider, model revision, source fingerprint, processing-contract version, status and analysis time. A visible tag may be an operator marker but is not proof that analysis is current. The index is always derived and rebuildable from persisted compatible embeddings without originals or inference. Manual tags, comments, ratings and captions must survive Fovea writes.

REST exposes proposed catalog, search and operations families. The initial operator UI is local-only; remote access needs a separate authentication, authorization and transport-security design. Retry, stop/pause semantics, JSON schemas, taxonomy, video sampling and ranking, stable media identity, model variants, vector engine and API payloads remain open.
