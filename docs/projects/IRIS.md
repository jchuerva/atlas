# Iris — Photo Editing Integration

Independent service that preserves native editing recipes, manages virtual versions and publishes selected edits. Users edit directly in an external editor; Fovea is not involved.

```mermaid
flowchart TD
  E[Interchangeable editor] <--> A[Editor adapter]
  A --> S[Recipe synchronizer]
  S --> R[Recipe manager]
  R <--> V[Version manager]
  V <--> DB[(digikam4.db)]
  V --> REN[Render service]
  REN <--> A
  REN --> C[(Render cache)]
  REN --> P[Version publisher]
  A --> P
  P --> N[(Synology published edits)]
  P --> H[Native version adapter]
  H --> DB
  API[REST API] --> V
  API --> REN
```

## Editing and publication flow

```mermaid
flowchart LR
    V["Vista"]
    D["digiKam"]

    V -.-> I["Iris core<br/>recipes · versions · publish"]
    D -.-> I

    I --> A["Editor Adapter Interface<br/>open · capture · restore · render"]

    A --> R["RapidRAW Adapter"]
    A --> P["Photolulu Adapter"]
    A --> W["RAWMakase Adapter"]
    A --> O["Other Editor Adapter"]

    R --> E["Edited Asset · derived JPEG"]
    P --> E
    W --> E
    O --> E

    E --> N[("Synology · published edits")]
    N -->|"Scan for New Items<br/>(digiKam open)"| C["digiKam Catalog"]
    C -.->|"then, digiKam closed"| F["fovea run"]
    F -.->|safe apply| C
```

Dashed lines and grey dashed nodes are planned, not implemented.

Adapters declare capabilities: capture, restore, named versions, automatic render, manual export detection and resource handling. Preserve exact native recipe bytes and compatible engine version; do not translate between editors. Restore temporary sidecars before reopening an edit. Remove temporary files only after verified persistence and recoverability. Direct opening may need an Iris launcher or explicit restore step.

Proposed publication policy: keep all virtual versions in the catalog, export only the preferred version as a stable derived JPEG. Register native history and relations where validated; grouping is a fallback/complement for single representative visibility. Manual export is supported if CLI is unavailable. Do not claim exact future reproduction without compatible engine/resources; keep archival renders for important edits. RAW+JPEG edits attach to the actual source; Live Photo still edits do not automatically modify motion.

Editor remains undecided. RapidRAW, Photolulu, Redlamp, ART, RawTherapee and CalibRaw are candidates. No custom editor or mandatory permanent sidecars.
