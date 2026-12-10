# Architecture overview

```mermaid
flowchart TD
  subgraph UI[User interfaces]
    DK[digiKam Desktop]
    ED[Photo Editor]
    FU[Fovea local operator UI]
    V[Vista Web UI]
    TG["OpenClaw (Telegram)"]
  end
  OC[OpenClaw AI Agent]
  subgraph SERVICES[Application services]
    F[Fovea REST API and workers]
    I[Iris REST API and workers]
  end
  SDK[digikam-db-go-client]
  subgraph NATIVE[Native digiKam databases]
    DB[(digikam4.db)]
    TH[(thumbnails-digikam.db)]
    RE[(recognition.db)]
    SI[(similarity.db)]
  end
  IDX[(fovea-index.db)]
  CACHE[(Iris render cache)]
  NAS[(Synology originals and published edits)]
  TG <--> OC
  FU --> F
  OC <-->|REST| F
  OC <-->|REST| I
  V <-->|REST| F
  V <-->|REST| I
  F --> DB
  I --> SDK
  SDK --> DB
  SDK --> TH
  SDK --> RE
  SDK --> SI
  DK <--> NATIVE
  DK <--> NAS
  F <--> IDX
  F --> NAS
  I --> NAS
  I <--> CACHE
  ED <--> I
  ED --> NAS
```

Arrows indicate logical dependencies, not unrestricted permissions. The editor integration may be file-based rather than an API. Editors read originals and write recipes or derived outputs, not original pixels. OpenClaw and Vista access both catalog and semantic information through REST, never through remote SQLite files. The catalog client library is linked into clients such as Iris, not deployed as a server.

## Repository dependencies

```mermaid
flowchart TD
  A[atlas documentation] -. coordinates .-> F[fovea]
  A -. coordinates .-> I[iris]
  A -. coordinates .-> V[vista]
  A -. coordinates .-> D[digikam-db-go-client]
  I --> D
  V --> F
  V --> I
```

The shared client must not depend on Fovea or Iris. Fovea owns its index schema. Iris owns recipe semantics. No mandatory service-to-service dependency is required for basic analysis or editing.

Fovea is an all-Python service and does not depend on digikam-db-go-client. Its initial operator UI is local to the Mac running Fovea; OpenClaw and Vista consume the remote-capable REST boundary after authentication and transport security are designed.

See [storage](STORAGE.md), [API](API.md), [deployment](DEPLOYMENT.md) and individual project specifications in `../projects/`.
