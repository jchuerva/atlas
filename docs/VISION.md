# Vision and requirements

Atlas avoids rebuilding a complete Lightroom replacement. digiKam owns catalog management; Fovea enriches and searches media; Iris preserves editing recipes and publishes edited representations; Vista provides remote browsing. OpenClaw consumes REST capabilities and presents conversational interactions through Telegram.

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

Background processing, idempotent jobs, versioned models and recipes, responsive mobile web access, hybrid structured/vector search, safe publication of preferred edits, backups and recovery. Prefer local inference where practical; Azure is optional. Exact model, vector engine, editor and scheduling policy remain open.

## Non-goals

Replacing digiKam, building a photo editor, maintaining a second authoritative catalog, exposing SQLite over the network, or implementing MCP in the MVP.
