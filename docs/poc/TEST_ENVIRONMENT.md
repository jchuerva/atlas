# Isolated test environment

Use official macOS Apple Silicon digiKam distribution and local SQLite. The intended model-validation host is a Mac mini M4 with 16 GB unified memory. Record macOS, architecture, RAM, digiKam version, application path, database directory and library root. Prefer a separate macOS account or explicitly isolated catalog. Do not attach production collections.

For Fovea checks, also record Python and package versions, model identity and revision, runtime/backend, checkpoint and embedding dimensions, worker process count, configured concurrency, startup and steady latency, peak memory, and the applicable model terms. Benchmark each candidate on the M4 instead of transferring published iPhone 12 Pro Max latency. Run model tests only against the isolated media above and keep provider credentials outside Git.

```text
~/AtlasPOC/
  database/
  evidence/
  backup/
  test-library/
    photos/landscape.jpg
    photos/portrait.heic
    raw-jpeg/DSCF1234.RAF
    raw-jpeg/DSCF1234.JPG
    live-photos/IMG_4321.HEIC
    live-photos/IMG_4321.MOV
    videos/beach.mp4
    videos/family.mov
```

Use real matched RAW+JPEG and Live Photo pairs; independent videos preferably at least 20 seconds. Disable metadata writeback and sidecar generation; disable automatic tagging during baseline. Scan eight files, verify visibility and decoding, start with pairs ungrouped. Add manual tags `Manual POC/Keep` to landscape and beach, `Manual POC/Portrait` to portrait. Set ratings 5/2/4/1 for landscape/portrait/beach/family and manual captions on landscape, portrait and beach. Capture screenshots and baseline metadata.

Close digiKam before initial file-level backup of all DBs and assets. For live backups use SQLite backup API. Example baseline commands (adjust paths):

```bash
find "$HOME/AtlasPOC/test-library" -type f -exec shasum -a 256 {} \; > "$HOME/AtlasPOC/evidence/originals.sha256"
sqlite3 -readonly "$HOME/AtlasPOC/database/digikam4.db" 'PRAGMA integrity_check;'
sqlite3 -readonly "$HOME/AtlasPOC/database/digikam4.db" 'SELECT type,name,sql FROM sqlite_master ORDER BY type,name;' > "$HOME/AtlasPOC/evidence/schema.txt"
```

Keep private media, database copies and credentials out of Git. Use separate disposable copies for destructive tests. Supply actual paths and versions to the coding agent. A cloud agent without the Mac can implement harnesses but must mark local execution NOT RUN.
