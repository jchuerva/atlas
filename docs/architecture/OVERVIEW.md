# Architecture overview

```mermaid
flowchart TB
    U["User"]

    subgraph Clients["User Interfaces"]
        V["Vista · React / TypeScript"]
        TG["Telegram"]
        DK["digiKam Desktop"]
        ED["External Photo Editor"]
        CLI["Terminal · direct use"]
    end

    U --> V
    U --> TG
    U --> DK
    U -.-> CLI

    subgraph Debian["Mac mini 2014 · Debian"]
        OC["OpenClaw AI Agent"]
    end

    TG <--> OC

    subgraph Mac["Mac mini M4 · macOS"]
        subgraph Services["Services"]
            F["Fovea · Python CLI<br/>analyze · apply · run"]
            CA["Fovea catalog adapter<br/>digikam-sqlite-v1"]
            API["Fovea REST / Search API"]
            I["Iris · Editor Integration"]
            HF["HyperFrames Renderer"]
            C["digikam-db-client"]
        end

        subgraph AI["Local AI Processing"]
            FL["Florence-2 worker<br/>base-ft / large-ft"]
            MC["MobileCLIP / MobileCLIP2"]
            FF["Video Frame Sampling"]
        end

        subgraph DB["Local Persistence"]
            DDB[("digikam4.db")]
            RUNS[("Fovea run records<br/>.fovea/runs JSON")]
            IDX[("Fovea search index")]
        end

        CLI -.-> F
        F --> FL
        F <--> RUNS
        F --> CA
        CA <-->|read · safe apply| DDB
        F -.-> MC
        F -.-> FF
        FF -.-> MC
        MC -.-> IDX
        API -.-> IDX
        API -.-> F
        CA -.->|future| C
        C -.-> DDB
        I -.-> API
        DK <--> DDB
    end

    OC -->|"SSH · fovea CLI (main path)"| F
    V <-.-> API
    V -.-> I
    V -.->|memories| HF
    OC <-.-> API
    I <-.-> ED

    subgraph NAS["Synology DS720+"]
        MEDIA[("RAW / JPEG / HEIC / Videos")]
        DER[("Edited Images / Memories")]
        BK[("Album Backups")]
    end

    DK <--> MEDIA
    F -->|read-only| MEDIA
    I -.-> MEDIA
    ED --> DER
    DK --> DER
    HF -.-> MEDIA
    HF -.-> DER
    API -.-> BK

    AT["Atlas · Architecture / Docs / Contracts"]

    AT -.- F
    AT -.- I
    AT -.- V
    AT -.- C

    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef purple fill:#ede9fe,stroke:#7c3aed,color:#2e1065
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef orange fill:#ffedd5,stroke:#ea580c,color:#7c2d12
    classDef planned fill:#f3f4f6,stroke:#6b7280,color:#374151,stroke-dasharray:5 5

    class V,TG,DK,ED,CLI blue
    class FL,OC purple
    class DDB,RUNS,MEDIA,DER,BK green
    class F,CA,I,HF orange
    class API,C,MC,FF,IDX planned
```

Dashed lines and grey dashed nodes are planned, not implemented.

Arrows indicate logical dependencies, not unrestricted permissions. The editor integration may be file-based rather than an API. Editors read originals and write recipes or derived outputs, not original pixels. OpenClaw and Vista access both catalog and semantic information through REST, never through remote SQLite files. The catalog client is integrated by clients such as Iris, not deployed as a server.

## Repository dependencies

```mermaid
flowchart TD
    AT["Atlas"]

    AT --- F["fovea"]
    AT --- I["iris"]
    AT --- V["vista"]
    AT --- C["digikam-db-client"]

    F --> F1["CLI · analyze / apply / run"]
    F --> F2["Florence-2 worker"]
    F --> F3["Catalog adapter"]
    F --> F4["Run records · review"]
    F -.-> F5["Embeddings & Semantic Search"]
    F -.-> F6["REST API"]

    I --> I1["Editor Adapters"]
    I --> I2["Editing Workflow"]
    I --> I3["Version Management"]

    V --> V1["Media Gallery"]
    V --> V2["Search & Filters"]
    V --> V3["Albums & Ratings"]
    V --> V4["Duplicates"]
    V --> V5["Memories"]

    C --> C1["Catalog Access"]
    C --> C2["Metadata Access"]
    C --> C3["Album Management"]
    C --> C4["Database Compatibility"]

    F3 -.->|future dependency| C
    V -.->|REST| F
    I -.->|REST| F

    classDef planned fill:#f3f4f6,stroke:#6b7280,color:#374151,stroke-dasharray:5 5
    class F5,F6 planned
```

The shared client must not depend on Fovea or Iris. Fovea owns its index schema. Iris owns recipe semantics. No mandatory service-to-service dependency is required for basic analysis or editing.

Fovea is an all-Python service and does not depend on digikam-db-client. Its initial operator UI is local to the Mac running Fovea; OpenClaw and Vista consume the remote-capable REST boundary after authentication and transport security are designed.

See [storage](STORAGE.md), [API](API.md), [deployment](DEPLOYMENT.md) and individual project specifications in `../projects/`.
