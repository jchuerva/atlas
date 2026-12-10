# OpenClaw integration

OpenClaw (Telegram) is the conversational UI. The OpenClaw AI Agent runs remotely and uses authenticated REST calls to Fovea and Iris. Catalog and semantic queries go through Fovea's Python service and derived index. Iris resolves preferred versions and renders when supported. Existing authorized Synology media retrieval may be reused for HyperFrames video generation.

```mermaid
sequenceDiagram
  actor U as User
  participant T as Telegram
  participant O as OpenClaw Agent
  participant F as Fovea REST
  participant I as Iris REST
  U->>T: Create a summer memories video
  T->>O: Request
  O->>F: Semantic and structured search
  F-->>O: Media references and metadata
  O->>I: Resolve preferred edits
  I-->>O: Authorized media references
  O->>O: Retrieve media and generate preview
  O-->>T: Preview for approval
```

No direct remote SQL or catalog-client calls. No MCP in MVP. Agent operations should be read-only by default; publishing and other mutations require explicit authorization. Existing HyperFrames workflow remains external to Atlas.
