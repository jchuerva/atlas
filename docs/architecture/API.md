# REST integration

REST is the initial integration mechanism. MCP is explicitly deferred. OpenClaw (Telegram) is the user interface; OpenClaw AI Agent is the remote API consumer. Vista consumes the same domain APIs. Neither needs SQL or direct access to the Go library.

## Proposed endpoint families

| Service | Endpoints (illustrative, not implemented) |
|---|---|
| Fovea | GET /media, /media/{id}, /albums, /tags, /people, /media/{id}/thumbnail, /media/{id}/analysis; POST /search/structured, /search/semantic, /search/hybrid, /search/similar; GET /analysis/status, /index/status; POST /index/rebuild |
| Iris | GET /media/{id}/versions, /media/{id}/preferred, /versions/{id}; POST /versions/{id}/render, /versions/{id}/publish |

Fovea's catalog facade exposes native catalog information via the shared client; Iris exposes editing capabilities. Exact endpoint naming, media delivery, pagination, authentication, error formats and OpenAPI contracts are implementation proposals. Use stable media references, bounded queries, typed filters and explicit job status for long-running work. Serve files through authorized media endpoints or existing authorized Synology integration; never expose arbitrary filesystem paths.

## Future MCP

A possible `atlas-mcp` repository could wrap REST APIs with typed agent tools (search_media, semantic_search, get_media_metadata, get_thumbnail, list_edit_versions, get_preferred_version, render_edit_version). It is not required now and must not become an alternative authoritative store. Reassess when REST integration is insufficient.
