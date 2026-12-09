# Deployment and security

```mermaid
flowchart TD
  T[Telegram] <--> O[OpenClaw on Azure]
  V[Vista browser] <-->|Authenticated HTTPS| M
  U[Fovea operator browser] -->|Local access| M
  O <-->|Private network and authenticated REST| M
  subgraph M[Mac mini M4 local host]
    F[Fovea Python API and controls]
    W[Supervised Python model workers]
    I[Iris]
    D[digiKam]
    S[(Local SQLite, JSON state and caches)]
    F --> W
    F --> S
    I --> S
    D --> S
  end
  M <-->|SMB media files only| N[(Synology)]
  F -. optional inference .-> A[Azure AI]
```

Target host: Mac mini M4, 8 GB RAM as currently assumed; confirm actual resources. Keep all active SQLite files on local SSD. Fovea stores configuration and resumable job state in service-owned JSON, and supervises bounded Python model workers separately from its API and operator controls. Synology stores originals, published edits and backups. OpenClaw runs in Azure. Private connectivity (e.g. Tailscale) plus authenticated HTTPS is proposed for remote clients; no public database ports. Fovea's operator UI is local-only initially and must not be exposed remotely until authentication, authorization and transport security are designed. Browser access for Vista must also be authenticated. Restrict service accounts, read-only media access for Fovea, controlled publication paths for Iris, bounded requests and separate administrative permissions. Never expose raw SQL to agents. Avoid logging private images, recipes, tokens or personal metadata. Azure inference is optional and should be explicitly configured with cost and privacy controls.

Use local background services (launchd is a candidate), bounded workers, backoff when NAS is unavailable and graceful shutdown. Do not assume digiKam scans while closed; initial discovery polls already-cataloged items. Test worker failure isolation, model memory pressure, JSON-state recovery, remote access and resource limits before deployment.
