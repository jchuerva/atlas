# Deployment and security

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

Dashed lines and grey dashed nodes are planned, not implemented.

Target host: Mac mini M4 with 16 GB unified memory. Keep all active SQLite files on local SSD. Fovea stores configuration and resumable job state in service-owned JSON, and supervises bounded Python model workers separately from its API and operator controls. No MobileCLIP runtime, concurrency default or M4 performance result is established. Published iPhone 12 Pro Max latencies, parameter counts and checkpoint sizes do not demonstrate M4 latency or memory fit; measure all of them on the target host. Synology stores originals, published edits and backups. OpenClaw runs on the Mac mini 2014 (Debian 13). Private connectivity (e.g. Tailscale) plus authenticated HTTPS is proposed for remote clients; no public database ports. Fovea's operator UI is local-only initially and must not be exposed remotely until authentication, authorization and transport security are designed. Browser access for Vista must also be authenticated. Restrict service accounts, read-only media access for Fovea, controlled publication paths for Iris, bounded requests and separate administrative permissions. Never expose raw SQL to agents. Avoid logging private images, recipes, tokens or personal metadata. Azure inference is optional and should be explicitly configured with cost and privacy controls. Use of released Apple model weights remains gated on resolving applicability of their separate research model terms; the MIT code license is not clearance for the weights.

Use local background services (launchd is a candidate), bounded workers, backoff when NAS is unavailable and graceful shutdown. Do not assume digiKam scans while closed; initial discovery polls already-cataloged items. Test worker failure isolation, model memory pressure, JSON-state recovery, remote access and resource limits before deployment.
