# Workflows

## Import and analysis

```mermaid
sequenceDiagram
  participant N as Synology
  participant D as digiKam
  participant DB as Catalog
  participant F as Fovea
  participant W as Python model worker
  participant A as Configured provider
  N->>D: New media available
  D->>DB: Scan and catalog
  F->>DB: Discover pending media
  F->>N: Read originals
  F->>W: Analyze photos or frames
  W->>A: Requested capability
  A-->>W: Metadata and vectors
  W-->>F: Results and model provenance
  F-->>DB: Persist results after write validation
  F->>F: Update derived index when durable embeddings exist
```

The first photo workflow does not write results to the catalog. Durable writes and initial Fovea operational state remain separate: analysis records belong in the catalog after validation, while resumable job state and configuration use service-owned JSON. For semantic search, photos and sampled video frames use a matching image encoder and revision to the text encoder. Fovea owns video sampling, frame aggregation and timestamp/parent-reference metadata; the model provider only supplies embeddings and is not a native video-understanding component. Initial discovery depends on digiKam scanning. NAS outages must not be interpreted as deletions.

## Photo editing

```mermaid
sequenceDiagram
  actor U as User
  participant E as Editor
  participant I as Iris
  participant DB as Catalog
  participant N as Synology
  participant D as digiKam
  U->>E: Edit original non-destructively
  E->>I: Recipe available
  I->>DB: Preserve recipe and revision
  U->>I: Select preferred version
  I->>E: Render if supported
  E-->>I: Rendered JPEG or manual export
  I->>N: Publish derived image
  D->>N: Scan published file
  D->>DB: Register file
  I->>DB: Register validated version relations
```

Publication and native visibility are POC gates. Never overwrite the original. Use atomic publication where supported and verify replacement behavior. Preserve all virtual recipes, even when only one JPEG is published.

## Search

```mermaid
sequenceDiagram
  participant U as Vista or OpenClaw
  participant F as Fovea
  participant X as Vector index
  participant D as Catalog
  participant I as Iris
  U->>F: Query and filters
  F->>X: Vector retrieval
  F->>D: Hydrate and filter
  F-->>U: Logical media results
  U->>I: Resolve preferred version
  I-->>U: Authorized media reference
```

## Memories (possible workflow)

```mermaid
flowchart LR
    U["User"] --> V["Vista"]
    V --> S["Select photos / videos"]
    S --> P["Preview<br/>low-resolution media"]
    P -->|confirm| H["HyperFrames"]
    N[("Synology · originals")] --> H
    H --> M[("Synology · Memories · 4K")]
    M --> V
```

## RAW+JPEG and Live Photos

Use verified capture identity and native relations; do not group by basename alone across collections. Prefer camera JPEG for browsing until an edit is published (proposed). For Live Photos, preserve both still and MOV, validate pairing identifiers when available, and expose motion separately if native playback is unavailable. Never assume every group represents one capture. Independent videos use timestamped frame analysis. Published edits should not appear as duplicate search results.
