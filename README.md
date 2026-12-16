# Atlas

Atlas is a personal media management ecosystem built around digiKam, independent AI enrichment and non-destructive photo editing. It is a documentation and coordination repository, not a runtime application or monorepo.

## Repositories

| Repository | Responsibility |
|---|---|
| [atlas](https://github.com/jchuerva/atlas) | Architecture, decisions, roadmap and cross-project coordination |
| [fovea](https://github.com/jchuerva/fovea) | Media analysis and semantic search |
| [iris](https://github.com/jchuerva/iris) | Photo editing integration and recipe preservation |
| [vista](https://github.com/jchuerva/vista) | Responsive media browsing and search |
| [digikam-db-client](https://github.com/jchuerva/digikam-db-client) | Access to native digiKam databases |

Each project has its own lifecycle. OpenClaw and the photo editor are external applications, not Atlas repositories.

## Architecture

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

Dashed lines are planned integrations. See [all architecture diagrams](docs/architecture/DIAGRAMS.md).

## Start here

- [Vision and requirements](docs/VISION.md)
- [Architecture overview](docs/architecture/OVERVIEW.md)
- [Architecture diagrams](docs/architecture/DIAGRAMS.md)
- [Storage and data model](docs/architecture/STORAGE.md)
- [Deployment and security](docs/architecture/DEPLOYMENT.md)
- [API boundaries](docs/architecture/API.md)
- [Roadmap](ROADMAP.md)
- [Decisions](docs/decisions/README.md)
- [Research, alternatives and model comparison](docs/research/ALTERNATIVES.md)
- [Integration POC](docs/poc/STORAGE_POC.md)
- [Test environment](docs/poc/TEST_ENVIRONMENT.md)
- [Agent instructions](AGENTS.md)

## Status

Architecture agreed in principle; implementation feasibility is not yet demonstrated. External writes, native versioning, property persistence and auxiliary database access are validation gates. Do not use a production catalog for experiments.
