# Research and alternatives

This records prior design exploration and the pinned MobileCLIP source snapshot below. Recheck current source, versions, terms and documentation before implementation.

| Alternative | Disposition | Rationale |
|---|---|---|
| Build a full catalog from scratch | Deferred | High development cost and duplication of mature DAM capabilities |
| Photonarium / GreyCard as catalog | Not selected | Prior exploration found multimedia or format gaps; editor-only use may still be possible |
| RAWMakase as catalog or extension host | Not selected | Video catalog and upstream compatibility concerns |
| Immich / LibrePhotos | Not selected | Did not fit desired catalog/editing architecture; not a claim of general inferiority |
| Redlamp as catalog | Not selected | Young project and different persistence model |
| digiKam plugin | Deferred | Background service preferred; external macOS ABI and installation uncertainty |
| MariaDB | Not selected | SQLite simplicity and local deployment preferred |
| All vectors only in catalog | Not selected | Specialized persistent index would be constrained by native schema-only rule |
| Vectors only in derived index | Not selected | Rebuild of visual vectors could require original media and inference |
| Original vectors in catalog + derived index | Accepted | Rebuild without inference or NAS access |
| Permanent editor sidecars | Target excludes | Central recipe preservation; temporary files permitted |
| Separate authoritative edit DB | Not selected | Additional irreplaceable store; revisit if catalog lifecycle tests fail |
| MCP-first | Deferred | REST sufficient initially |

## MobileCLIP model comparison

[Fovea's canonical comparison](https://github.com/jchuerva/fovea/blob/main/docs/MOBILECLIP_COMPARISON.md) is the detailed record for all 14 released variants at the official Apple repository commit `48faa0fea4b08d74188b3841771aca6ff2c92852`: MobileCLIP v1 `S0`, `S1`, `S2`, `B`, `B-LT`, `S3`, `L-14` and `S4`; MobileCLIP2 `S0`, `S2`, `B`, `S3`, `L-14` and `S4`.

| Evaluation role | Candidate | Atlas recommendation |
|---|---|---|
| Balanced first benchmark | MobileCLIP2-S2 | Provisional balanced candidate; not a selected model or runtime |
| Faster fallback | MobileCLIP2-S0 | Benchmark when S2 misses latency or memory limits |
| Higher-quality alternative | MobileCLIP2-S3 | Main quality-oriented v2 alternative |
| v1 retrieval comparator | MobileCLIP-S3 | Keep as a control because larger original MobileCLIP models can outperform v2 on text-to-image retrieval |
| Resource/dimension control | MobileCLIP2-B | Keep as a control because S3 does not dominate every resource dimension; B has fewer parameters, a smaller checkpoint and 512-d embeddings instead of S3's 768-d embeddings |

This is a recommendation for validation, not implementation or production approval. Before selection, benchmark the candidates for photo and text retrieval on the target Mac mini M4 with 16 GB unified memory. Apple reports model latency on an iPhone 12 Pro Max; the comparison sources checked contain no verified M4 latency or memory result. Parameter counts and checkpoint sizes do not establish runtime memory, latency or safe concurrency. Published ImageNet, COCO and Flickr results, and aggregate benchmark scores, are proxies rather than evidence of quality on a personal media library. Photos and sampled video frames must use the same image/text model revision; Fovea owns video sampling, aggregation, timestamps and parent references separately from embedding generation.

The repository's [MIT license](https://github.com/apple-aiml-research/ml-mobileclip/blob/48faa0fea4b08d74188b3841771aca6ff2c92852/LICENSE) covers code, while released weights use the separate [Apple Machine Learning Research Model License Agreement](https://github.com/apple-aiml-research/ml-mobileclip/blob/48faa0fea4b08d74188b3841771aca6ff2c92852/LICENSE_MODELS). That agreement limits use to research purposes, excludes commercial exploitation, product development and commercial product/service use, and is revocable. Whether those terms permit the intended Fovea use is unresolved; this is a deployment gate, not legal clearance.

Source snapshot: [official repository](https://github.com/apple-aiml-research/ml-mobileclip/tree/48faa0fea4b08d74188b3841771aca6ff2c92852), its [results](https://github.com/apple-aiml-research/ml-mobileclip/tree/48faa0fea4b08d74188b3841771aca6ff2c92852/results), [v1 configs](https://github.com/apple-aiml-research/ml-mobileclip/tree/48faa0fea4b08d74188b3841771aca6ff2c92852/mobileclip/configs), [v2 configs](https://github.com/apple-aiml-research/ml-mobileclip/tree/48faa0fea4b08d74188b3841771aca6ff2c92852/mobileclip2/model_configs), and the [MobileCLIP paper](https://arxiv.org/abs/2311.17049) and [MobileCLIP2 paper](https://arxiv.org/abs/2508.20691).

## Editor candidates

| Editor | Recipe mechanism reported in prior research | Automation status |
|---|---|---|
| RapidRAW | RRDATA | CLI documented; roundtrip untested |
| Photolulu | .photolulu.json | Manual export; CLI not confirmed |
| Redlamp | JSON and resources | CLI documented; young project |
| ART | ARP | CLI; remote/headless interface version availability to verify |
| RawTherapee | PP3 | Mature CLI |
| CalibRaw | JSON | CLI reported; verify |

Select using real Fujifilm RAF files, quality, usability, memory, full recipe/resource roundtrip and render reproducibility. No editor is selected. Project maturity is a risk criterion, not a substitute for testing.

## Reference starting points

- [digiKam documentation](https://docs.digikam.org/), [source](https://github.com/KDE/digikam), [database settings](https://docs.digikam.org/en/setup_application/database_settings.html), [grouping](https://docs.digikam.org/en/main_window/image_view.html)
- [Digikam-DB Python project](https://digikam-db.readthedocs.io/en/stable/) — prior art, not selected dependency
- [External versioning precedent](https://gist.github.com/asherber/6723ebc019fba4ba28a6ab94c5fc41eb) — historical, not proof for current releases
- [SQLite WAL](https://www.sqlite.org/wal.html), [limits](https://www.sqlite.org/limits.html), [backup API](https://www.sqlite.org/backup.html)
- [RapidRAW](https://www.getrapidraw.com/), [Photolulu](https://photolulu.victoriano.me/), [Redlamp](https://github.com/pdcgomes/redlamp), [ART](https://artraweditor.github.io/), [RawTherapee](https://rawtherapee.com/), [CalibRaw](https://github.com/Duecki1/CalibRaw)

Record exact upstream version, commit, evidence and test results for each future claim. Native digiKam natural-language search is not assumed equivalent to Fovea vector search; test whether enriched tags and descriptions improve it.
