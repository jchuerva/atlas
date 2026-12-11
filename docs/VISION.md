# Vision and requirements

Atlas avoids rebuilding a complete Lightroom replacement. digiKam owns catalog management; Fovea is an all-Python service that enriches and searches media through a local operator UI and REST; Iris preserves editing recipes and publishes edited representations; Vista provides remote browsing. OpenClaw consumes REST capabilities and presents conversational interactions through Telegram.

## Accepted constraints

- Originals reside on Synology and remain unchanged by enrichment or editing.
- SQLite databases reside on local SSD storage, not SMB.
- Use native digiKam tables only; no schema modifications, forks or plugins.
- `digikam4.db` is the intended authoritative catalog and store for AI analysis, original embeddings and edit recipes, subject to POC validation.
- `fovea-index.db` is disposable and rebuildable from stored embeddings without original media or inference.
- No permanent editing sidecars in the target design; temporary editor-native files are allowed. Never remove the only recoverable recipe.
- REST first; MCP deferred until a concrete need arises.
- Support photos, RAW+JPEG pairs, HEIC, videos and Apple Live Photo pairs. Native Live Photo playback is not assumed.
- Editors are replaceable; no custom RAW processing engine.

## Proposed requirements

Fovea currently implements read-only discovery of cataloged photos. Its first planned AI integration is a Florence-2 caption trial for one local photo with provenance and no catalog or original-media writes; matching MobileCLIP-family image and text embeddings follow. The [14-variant comparison](research/ALTERNATIVES.md#mobileclip-model-comparison) recommends MobileCLIP2-S2 as the provisional balanced candidate, with S0 as a faster fallback, S3 as a higher-quality alternative and original MobileCLIP-S3 as a v1 comparator. This is a validation recommendation, not model/runtime approval. Later work adds controlled background processing, validated durable results, sampled video-frame processing and semantic search across photos and videos. General requirements remain idempotent jobs, versioned models and recipes, responsive mobile web access, hybrid structured/vector search, safe publication of preferred edits, backups and recovery. Prefer local inference where practical; Azure is optional. Exact model variant, runtime, vector engine, editor and scheduling policy remain open.

## Non-goals

Replacing digiKam, building a photo editor, maintaining a second authoritative catalog, exposing SQLite over the network, or implementing MCP in the MVP.
