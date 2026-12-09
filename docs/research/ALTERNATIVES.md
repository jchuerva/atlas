# Research and alternatives

This records prior design exploration, not a fresh verification of upstream releases. Recheck current source and documentation before implementation.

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
