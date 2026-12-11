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

Target host: Mac mini M4 with 16 GB unified memory. Keep all active SQLite files on local SSD. Fovea stores configuration and resumable job state in service-owned JSON, and supervises bounded Python model workers separately from its API and operator controls. No MobileCLIP runtime, concurrency default or M4 performance result is established. Published iPhone 12 Pro Max latencies, parameter counts and checkpoint sizes do not demonstrate M4 latency or memory fit; measure all of them on the target host. Synology stores originals, published edits and backups. OpenClaw runs in Azure. Private connectivity (e.g. Tailscale) plus authenticated HTTPS is proposed for remote clients; no public database ports. Fovea's operator UI is local-only initially and must not be exposed remotely until authentication, authorization and transport security are designed. Browser access for Vista must also be authenticated. Restrict service accounts, read-only media access for Fovea, controlled publication paths for Iris, bounded requests and separate administrative permissions. Never expose raw SQL to agents. Avoid logging private images, recipes, tokens or personal metadata. Azure inference is optional and should be explicitly configured with cost and privacy controls. Use of released Apple model weights remains gated on resolving applicability of their separate research model terms; the MIT code license is not clearance for the weights.

Use local background services (launchd is a candidate), bounded workers, backoff when NAS is unavailable and graceful shutdown. Do not assume digiKam scans while closed; initial discovery polls already-cataloged items. Test worker failure isolation, model memory pressure, JSON-state recovery, remote access and resource limits before deployment.
