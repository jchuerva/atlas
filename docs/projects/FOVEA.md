# Fovea — Media Analysis & Search

All-Python service that owns AI analysis and semantic search, not photo editing. Read-only catalog discovery and a loopback settings check are implemented. AI analysis, the broader operator controls and REST API, durable writes, semantic search and the derived index remain planned; real-catalog integration safety has not been validated.

```mermaid
flowchart TD
    N["Image files / folders<br/>JPEG · PNG · TIFF · HEIC · RAW…"]
    N --> W["fovea analyze / run"]

    W --> T{"Media Type"}

    T -->|Photo| P["Image Decoding<br/>Pillow · pillow-heif · rawpy"]
    T -.->|Video| X["Frame Sampling"]
    T -.->|Live Photo| L["Image + Video Association"]

    L -.-> P
    L -.-> X

    subgraph AI["Local AI Models"]
        FL["Florence-2 · supervised worker"]
        MC["MobileCLIP / MobileCLIP2"]
    end

    P --> FL
    P -.-> MC
    X -.-> MC

    FL --> A["Caption · Object tags"]
    MC -.-> E["Embeddings"]

    A --> R[("Run records · JSON<br/>generated / approved")]
    R --> REV{"Review"}
    REV -->|manual: edit approved| AP["fovea apply"]
    REV -->|automatic: run| AP
    AP --> CA["Catalog adapter<br/>path + SHA-256 match · backup"]
    CA --> DB[("digikam4.db")]

    E -.-> IDX[("Search index")]
    IDX -.-> S["Semantic Search"]
    S -.-> API["Fovea REST API"]

    API -.-> V["Vista"]
    API -.-> O["OpenClaw"]

    classDef planned fill:#f3f4f6,stroke:#6b7280,color:#374151,stroke-dasharray:5 5
    class X,L,MC,E,IDX,S,API,V,O planned
```

Dashed lines and grey dashed nodes are planned, not implemented.

Discovery currently finds cataloged photos in the configured catalog and folder scope; Fovea must not scan unrelated filesystem paths. The first planned AI workflow is one local photo: run a Florence-2 caption trial, show provider/model provenance and job state, and leave the catalog and originals unchanged. Video discovery and processing are later work.

The UI configures catalog and folder scope, provider selection, concurrency and discovery interval, then starts, pauses, resumes, stops or skips jobs. Configuration and resumable job state use service-owned JSON files. Inference runs in separately supervised Python processes so model failure or memory pressure does not take down the API and controls. Provider selection is per capability: Florence-2 comes first for captions, followed by evaluation of a compatible MobileCLIP-family image/text encoder. [Fovea's 14-variant comparison](https://github.com/jchuerva/fovea/blob/main/docs/MOBILECLIP_COMPARISON.md) recommends MobileCLIP2-S2 as the provisional balanced candidate, MobileCLIP2-S0 as the faster fallback, MobileCLIP2-S3 as the main higher-quality alternative and original MobileCLIP-S3 as a v1 retrieval comparator. MobileCLIP2-B remains a resource and 512-dimension control. This recommendation does not select a model, runtime, worker count or production default.

Any selected candidate must produce matching image and text embeddings from the same revision for photos, sampled video frames and search queries. Video sampling, aggregation, timestamps and parent-video references remain separate Fovea responsibilities; MobileCLIP is not a native video-understanding model. The target is a 16 GB Mac mini M4, but no verified M4 latency or memory result exists in the comparison sources, and parameter/checkpoint size does not prove fit. Published ImageNet and retrieval scores are proxies, not personal-library quality. Apple model weights use separate research-only, non-commercial, revocable terms whose applicability to Fovea remains unresolved; the MIT code license does not cover that decision.

Persist reusable results only after isolated catalog-write validation. Versioned records identify capability, provider, model revision, source fingerprint, processing-contract version, status and analysis time. A visible tag may be an operator marker but is not proof that analysis is current. The index is always derived and rebuildable from persisted compatible embeddings without originals or inference. Manual tags, comments, ratings and captions must survive Fovea writes.

REST exposes proposed catalog, search and operations families. The initial operator UI is local-only; remote access needs a separate authentication, authorization and transport-security design. Retry, stop/pause semantics, JSON schemas, taxonomy, video sampling and ranking, stable media identity, the embedding model/runtime, vector engine and API payloads remain open until their validation gates pass.
