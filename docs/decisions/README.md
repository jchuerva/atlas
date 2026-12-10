# Architecture decisions

These decisions describe accepted design intent, not proven feasibility. A failed POC may require a superseding decision.

## 0001 — digiKam catalog (Accepted)

Use digiKam as the central catalog.

**Consequences:** Avoid rebuilding DAM functionality; validate external integration.

## 0002 — SQLite (Accepted)

Use SQLite on local SSD, not MariaDB or network-mounted DB files.

**Consequences:** Simple deployment; concurrent writes need validation.

## 0003 — Native tables only (Accepted)

Use native tables and namespaced ImageProperties; no schema changes.

**Consequences:** Upstream lifecycle compatibility is a gate.

## 0004 — Derived vector index (Accepted)

Persist original embeddings in digikam4.db and derive fovea-index.db.

**Consequences:** Duplicate storage is accepted for inference-free rebuilds.

## 0005 — No permanent sidecars (Accepted)

Target database-preserved recipes with temporary native sidecars.

**Consequences:** Do not delete sole copies; recovery and resource preservation required.

## 0006 — Editor independence (Accepted)

Iris integrates interchangeable editors; Fovea does not edit.

**Consequences:** Adapters expose optional capabilities; editor selection remains open.

## 0007 — No plugins (Accepted)

Use independent background services, no digiKam plugin or fork initially.

**Consequences:** External writes must be proven safe; revisit if blocked.

## 0008 — REST first (Accepted)

Vista and OpenClaw consume REST; defer MCP.

**Consequences:** No direct remote SQL; future MCP may wrap APIs.

## 0009 — Shared client scope (Accepted)

digikam-db-client covers all four native digiKam databases, not Fovea index or Iris cache. Its implementation language remains undecided.

**Consequences:** Auxiliary access initially read-only; implement incrementally.

## 0010 — Fovea Python runtime and operator UI (Accepted)

Fovea uses Python for its service, local operator UI, scheduling, persistence, indexing and provider integrations. Model inference runs in separately supervised Python processes and providers are selected independently by capability.

**Consequences:** Fovea does not depend on the shared catalog client. The first workflow is local and read-only; durable catalog writes remain blocked on validation. Configuration and resumable operational state initially use service-owned JSON rather than another service database.
