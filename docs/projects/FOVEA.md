# Fovea — Media Analysis & Search

Go background service; owns AI analysis and semantic search, not photo editing.

```mermaid
flowchart TD
  S[Scheduler] --> D[Catalog discovery]
  D --> Q[Processing queue]
  Q --> P[Photo analyzer]
  Q --> V[Video analyzer]
  V --> FF[Frame extraction]
  P --> AI[Model providers]
  FF --> AI
  AI --> T[Tags and descriptions]
  AI --> E[Embeddings]
  T --> C[Catalog writer]
  E --> C
  C --> DB[(digikam4.db)]
  DB --> B[Index builder]
  B --> IDX[(fovea-index.db)]
  API[REST API] --> SEARCH[Hybrid search]
  SEARCH --> IDX
  SEARCH --> DB
```

Discover cataloged photos and videos, process incrementally and preserve manual metadata. Use controlled hierarchical AI tags, contextual descriptions, visual/text embeddings and timestamped video frame analysis. Aggregate video tags and descriptions. Use FFmpeg as candidate frame extractor. Track model/version, source fingerprint, processing status and retries in native properties. Avoid duplicate analysis of logical assets and published edits. Local Apple Vision, CLIP/SigLIP, Florence-2 and multimodal Azure models are candidates, not selections. Benchmark quality, RAM and cost before choosing.

Index builder reads persisted vectors only; semantic search combines vector results with structured filters and hydrates live metadata. REST also provides catalog queries via the shared client. No second authoritative database. Initial scheduling, sampling, taxonomy and model contracts remain open.
