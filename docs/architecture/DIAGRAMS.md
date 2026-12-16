# Architecture diagrams

Legend: solid lines and nodes are implemented today; dashed lines and grey dashed nodes are planned or proposals, not definitive contracts.

## 1. Global architecture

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

## 2. Data architecture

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

## 3. Fovea — AI processing pipeline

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

## 4. Iris — Decoupled photo editing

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

## 5. Memories generation (possible workflow)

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

## 6. Physical deployment

```mermaid
flowchart TB
    U["User"]

    subgraph Clients["Clients"]
        WEB["Web Browser"]
        TG["Telegram"]
        TERM["Terminal"]
    end

    U --> WEB
    U --> TG
    U --> TERM

    subgraph M2014["Mac mini 2014 · Debian 13"]
        OC["OpenClaw"]
        JOBS["Automations"]
        OC <--> JOBS
    end

    subgraph M4["Mac mini M4 · macOS"]
        V["Vista"]
        F["Fovea CLI"]
        I["Iris"]
        DK["digiKam"]
        C["digikam-db-client"]
        AI["Florence-2 worker<br/>(MobileCLIP planned)"]
        HF["HyperFrames"]
        DDB[("digikam4.db")]
        RUNS[(".fovea/runs JSON")]

        V <-.-> F
        F -->|"apply (digiKam closed)"| DDB
        C -.-> DDB
        DK <--> DDB
        F <--> RUNS
        F --> AI
        V -.-> I
    end

    subgraph NAS["Synology DS720+"]
        ORIG[("Original Media")]
        EDIT[("Edited Media")]
        MEM[("Memories")]
        BACKUP[("Album Backups")]
    end

    WEB --> V
    TG <--> OC
    TERM -.-> F

    OC -.->|SSH · fovea CLI| F
    V -.->|memories| HF

    DK <-->|SMB| ORIG
    F -->|SMB · read-only| ORIG
    I <-.->|SMB| EDIT
    HF -.->|SMB| ORIG
    HF -.->|SMB| MEM
    F -.-> BACKUP

    classDef planned fill:#f3f4f6,stroke:#6b7280,color:#374151,stroke-dasharray:5 5
    class C planned
```

## 7. Development iterations

```mermaid
flowchart TD
    A["0 · Atlas Foundation"]
    B["1 · Catalog Integration<br/>read-only discovery ✔"]
    C["2 · Fovea Core<br/>CLI + Florence-2 + safe apply"]
    D["3 · MobileCLIP, Video & Live Photos"]
    E["4 · Semantic Search & Fovea REST API"]
    F["5 · Vista MVP"]
    G["6 · OpenClaw Integration"]
    H["7 · Iris MVP"]
    I["8 · Advanced Catalog Management"]
    J["9 · Memories & HyperFrames"]
    K["10 · Atlas Ecosystem Expansion"]

    A --> B
    B --> C
    C --> D
    C --> E
    D --> E

    E --> F
    E --> G
    E --> H
    B --> H

    F --> I
    C --> I

    D --> J
    G --> J
    F --> J

    H --> K
    I --> K
    J --> K

    classDef foundation fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef core fill:#ede9fe,stroke:#7c3aed,color:#2e1065
    classDef apps fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef advanced fill:#ffedd5,stroke:#ea580c,color:#7c2d12

    class A,B foundation
    class C,D,E core
    class F,G,H apps
    class I,J,K advanced
```

## 8. Repository structure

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

## 9. Simplified architecture

```mermaid
flowchart TB
    subgraph Clients["User Interfaces"]
        V["Vista"]
        O["OpenClaw / Telegram"]
        DK["digiKam Desktop"]
        T["Terminal"]
    end

    subgraph Atlas["Atlas Ecosystem"]
        F["Fovea · CLI"]
        I["Iris"]
        C["digikam-db-client"]

        F -.-> C
        I -.-> F
    end

    subgraph External["External Components"]
        ED["Photo Editor"]
        HF["HyperFrames"]
        AI["Florence-2<br/>(MobileCLIP planned)"]
    end

    subgraph Storage["Data & Storage"]
        DDB[("digiKam DBs")]
        RUNS[("Fovea run records")]
        NAS[("Synology NAS")]
    end

    O -.->|SSH · CLI| F
    T -.-> F
    V <-.->|REST| F

    V -.-> I
    I <-.-> ED

    F --> AI
    F <--> RUNS
    F -->|safe apply| DDB

    C -.-> DDB
    DK <--> DDB

    DK <--> NAS
    F -->|read-only| NAS
    ED <--> NAS

    V -.-> HF
    HF -.-> NAS

    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef purple fill:#ede9fe,stroke:#7c3aed,color:#2e1065
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef orange fill:#ffedd5,stroke:#ea580c,color:#7c2d12

    class V,O,DK,T blue
    class F,I,C orange
    class ED,HF,AI purple
    class DDB,RUNS,NAS green
```
