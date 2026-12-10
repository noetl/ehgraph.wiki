# Graph DB Evaluation (tracker)

Living tracker for the customer graph-database evaluation. Issue: [noetl/ehgraph#32](https://github.com/noetl/ehgraph/issues/32). Report: [Graph-DB-Evaluation-Report](Graph-DB-Evaluation-Report) (in progress). Due **Monday 2026-12-14**.

## Scope

End-to-end analysis and recommendations: graph strategy, scaling, read/write throughput and latency, reliability, HA, security, operations, licensing and cost, and a strategy to design, deploy and operate graph technology at scale. ehgraph is compared against each candidate.

Candidates (from the customer's reference ranking; its scoring method is not stated and is not assumed here): TigerGraph, NebulaGraph, Neo4j, Memgraph, FalkorDB, Stardog, JanusGraph, ArcadeDB, Azure Cosmos DB (Gremlin API), Amazon Neptune, GraphDB. Plus ehgraph.

## Method

- Throwaway containers, one database at a time, dedicated ports, removed after each run. No changes to the shared kind cluster or any running NoETL instance.
- Generated, seeded social graph (power-law degree) at a few sizes; generator and harness in `bench/graph-db-eval/` (PR pending).
- Workloads: bulk load, single-write latency, point read, 1/2/3-hop traversal, shortest path / PageRank where supported, concurrency 1/8/32 clients, memory/disk footprint.
- Exact versions, image digests, hardware and raw numbers are recorded with every result. Nothing is estimated; anything that could not run is listed with the reason.

## Environment

| Machine | Arch | CPU / RAM | Role |
|---|---|---|---|
| MS-A2 (AMD box) | amd64 | 32 threads / 60 GiB | Core suite (amd64) |
| DGX Spark | arm64 | 20 cores / 121 GiB | Core suite (arm64) |
| Mac Studio | arm64 (M1 Max, 32 GiB) | 10 cores | Coordination, harness authoring/review (low free disk, no benchmark runs) |

## Per-database status

| Database | Plan | Status |
|---|---|---|
| ehgraph | Benchmark | Pending |
| Neo4j Community | Benchmark | Pending |
| Memgraph | Benchmark | Pending |
| FalkorDB | Benchmark | Pending |
| NebulaGraph | Benchmark | Pending |
| JanusGraph | Benchmark | Pending |
| ArcadeDB | Benchmark | Pending |
| TigerGraph | Benchmark if community edition runs on amd64 under its license | Pending |
| GraphDB Free | Benchmark if feasible (RDF/SPARQL) | Pending |
| Stardog | Desk research (no sign-up-free license assumed) | Pending |
| Azure Cosmos DB (Gremlin) | Desk research only (managed cloud) | Pending |
| Amazon Neptune | Desk research only (managed cloud) | Pending |

## Results so far

None yet.

## Open questions

- Customer workload profile (OLTP traversal vs analytics, data size, latency SLOs, cloud preference) is not stated; the report gives criteria by use case.

## Decisions

- 2026-12-09: Managed services (Cosmos DB, Neptune) are desk research only; no cloud deploys.
- 2026-12-09: Benchmarks run on MS-A2 (amd64) and the DGX Spark (arm64); the Mac Studio is not used for runs (disk nearly full).

Last updated 2026-12-09.
