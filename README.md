# Atlas

Atlas is a personal media management ecosystem built around digiKam, independent AI enrichment and non-destructive photo editing. It is a documentation and coordination repository, not a runtime application or monorepo.

## Repositories

| Repository | Responsibility | Technology |
|---|---|---|
| [atlas](https://github.com/jchuerva/atlas) | Architecture, decisions, roadmap and cross-project coordination | Markdown, Mermaid |
| [fovea](https://github.com/jchuerva/fovea) | Media analysis and semantic search | Python |
| [iris](https://github.com/jchuerva/iris) | Photo editing integration and recipe preservation | Go |
| [vista](https://github.com/jchuerva/vista) | Responsive media browsing and search | React, TypeScript |
| [digikam-db-go-client](https://github.com/jchuerva/digikam-db-go-client) | Access to native digiKam databases | Go |

Each project has its own lifecycle. OpenClaw and the photo editor are external applications, not Atlas repositories.

## Start here

- [Vision and requirements](docs/VISION.md)
- [Architecture overview](docs/architecture/OVERVIEW.md)
- [Storage and data model](docs/architecture/STORAGE.md)
- [Deployment and security](docs/architecture/DEPLOYMENT.md)
- [API boundaries](docs/architecture/API.md)
- [Roadmap](ROADMAP.md)
- [Decisions](docs/decisions/README.md)
- [Research and alternatives](docs/research/ALTERNATIVES.md)
- [Integration POC](docs/poc/STORAGE_POC.md)
- [Test environment](docs/poc/TEST_ENVIRONMENT.md)
- [Agent instructions](AGENTS.md)

## Status

Architecture agreed in principle; implementation feasibility is not yet demonstrated. External writes, native versioning, property persistence and auxiliary database access are validation gates. Do not use a production catalog for experiments.
