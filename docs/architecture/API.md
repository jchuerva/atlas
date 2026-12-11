# REST integration

REST is the initial integration mechanism. MCP is explicitly deferred. Fovea also provides a local-only operator UI through its API. OpenClaw AI Agent is a remote API consumer, while Vista consumes the same search and catalog domain APIs. Neither needs SQL or direct access to a native database library.

## Proposed endpoint families

| Service | Endpoints (illustrative, not implemented) |
|---|---|
| Fovea | GET /media, /media/{id}, /albums, /tags, /people, /media/{id}/thumbnail, /media/{id}/analysis; POST /search/structured, /search/semantic, /search/hybrid, /search/similar; GET /analysis/status, /analysis/summary, /analysis/logs, /index/status; POST /analysis/pause, /analysis/resume, /analysis/stop, /analysis/jobs/{id}/skip, /index/rebuild |
| Iris | GET /media/{id}/versions, /media/{id}/preferred, /versions/{id}; POST /versions/{id}/render, /versions/{id}/publish |

Fovea's Python service exposes native catalog information and analysis operations; Iris exposes editing capabilities. Configuration routes are also expected for catalog and folder scope, worker limits, scan interval and provider selection. Fovea's planned semantic search uses matching image and text encoders from the same selected model/revision for cataloged photos, sampled video frames and text queries. Frame sampling, aggregation, parent references and timestamp creation remain Fovea workflow responsibilities rather than behavior of the embedding provider; video results retain matched-frame timestamps. The encoder is not a native video-understanding model. Exact payloads, ranking, endpoint naming, request/response schemas, control semantics, media delivery, pagination, authentication, error formats and OpenAPI contracts are implementation proposals. Use stable media references, bounded queries, typed filters and explicit job status for long-running work. Serve files through authorized media endpoints or existing authorized Synology integration; never expose arbitrary filesystem paths, connection strings or provider credentials.

## Future MCP

A possible `atlas-mcp` repository could wrap REST APIs with typed agent tools (search_media, semantic_search, get_media_metadata, get_thumbnail, list_edit_versions, get_preferred_version, render_edit_version). It is not required now and must not become an alternative authoritative store. Reassess when REST integration is insufficient.
