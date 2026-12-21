# ehgraph

ehgraph (Event Horizon Graph) is a **topology database**. You run one instance per purpose, either as the standalone server (connect over MCP or HTTP) or embedded in-process in a host such as noetl-server ([Embedding](Embedding)). The graph for a user session stays resident in that process until the session ends.

Examples:

- `ehgraph-network` — network topology, the store qnetmon reads
- `ehgraph-noetl-cluster` — NoETL services and cluster topology, embedded in noetl-server

Each instance is a single primary in this release. It has its own change log, snapshots, and object-store backup. Instances do not know about each other. Read replicas are planned and not built. Sharding is deferred.

## What you get

- A durable, ordered change log. Every acknowledged write has a `graph_version` for that namespace.
- Immutable snapshots, and reads that say which version they reflect.
- A session graph: the scope you asked for is loaded once into memory and stays pinned until you close the session or it goes idle.
- The same tools over MCP (`tools/list`, `tools/call`) and HTTP (`POST /v1/tools/{tool}`).
- Backup and restore of sealed log parts, snapshots, and the manifest. The head pointer is shipped last.

## Where to go

- [Getting Started](Getting-Started) — config, a laptop process, one instance per domain
- [Architecture](Architecture) — instance, namespace, change log, sessions
- [API and MCP](API-and-MCP) — tools, the result envelope, errors
- [Operations](Operations) — health, metrics, backup, Kubernetes
- [Performance](Performance) — targets, the benchmark harness, measured numbers
- [Developer Guide](Developer-Guide) — crates, build, test, contributing
- [Roadmap](Roadmap) — replicas later, sharding not now
- [Tool contract](Tool-Contract) — the MVP tool surface

Source and spec: the `noetl/ehgraph` repository, `specs/001-ehgraph-mvp/`.

## Lifecycle, images, and the kind deploy (2026-12-05)

Facts from the playbook port, image publish, and the standalone instance on kind `noetl`. Grep these pages; do not assume the wiki Operations page is current (it was last synced before PR #28).

- [Lifecycle Playbooks](Lifecycle-Playbooks) — `POST /api/execute`, version floor, fail-closed rules, credentials, merge SHAs for #25–#28
- [Lifecycle end to end on kind](Lifecycle-E2E-Kind) — throwaway-cluster runbook and the 2026-12-05 verified results
- [Images and Registry](Images-and-Registry) — `ghcr.io/noetl/ehgraph` and `ehgraph-ops-worker` tags, digests, build policy, digest pin
- [Deployments](Deployments) — kind `noetl` on MS-A2, what was applied, how to remove it
- [Backups](Backups) — PR #28 `gs://` default, `adc` auth, what the owner must create
- [Open Items](Open-Items) — tools #130/#131 (fixed in 6.1.1), worker #415, ops pool, pins, PAT rotation

## Graph database evaluation (2026-12-09)

- [Graph DB Evaluation](Graph-DB-Evaluation) — tracker for the graph database evaluation ([#32](https://github.com/noetl/ehgraph/issues/32))
- [Graph DB Evaluation Report](Graph-DB-Evaluation-Report) — the report (2026-12-10)
- [Read-Only Mmap CSR Snapshots and Multi-Tenant Architecture](Read-Only-Mmap-CSR-Snapshots-and-Multi-Tenant-Architecture) — why format-3 mmap CSR snapshots help, multi-tenant cloud and folder-backup diagrams, Size M numbers ([PR #51](https://github.com/noetl/ehgraph/pull/51))

Last updated 2026-12-21.
