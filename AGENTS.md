# Instructions for coding agents

Atlas is the documentation coordinator. Read README, architecture, ADRs and POC before changing implementation repositories. Respect domain boundaries: Fovea owns analysis/index; Iris owns editing; Vista consumes REST; digikam-db-go-client knows native digiKam databases only. No plugin, fork, schema modification, permanent sidecar dependency or MCP implementation without a superseding decision.

Do not invent APIs, schema details, test results or upstream compatibility. Inspect actual source/version and record evidence. Use isolated fixtures and explicit paths; never write production catalogs or originals. Default auxiliary databases to read-only. Preserve manual metadata and recipe resources. Keep transactions short. Treat external writes as unapproved until validated. Never expose remote SQL or secrets. Do not remove sidecars until recoverability is proven.

When implementing a task, deliver code, tests, reproducible commands, actual results and limitations. Mark unexecuted tests NOT RUN. Update relevant project documentation and propose ADR changes in Atlas when cross-project contracts change. Do not create additional services or repositories without justification. Repository URLs are listed in the README.
