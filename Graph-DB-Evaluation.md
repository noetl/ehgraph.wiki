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
| ehgraph | Benchmark | amd64 size S running |
| Neo4j Community | Benchmark | amd64 size S running |
| Memgraph | Benchmark | amd64 size S running |
| FalkorDB | Benchmark | amd64 size S running |
| NebulaGraph | Benchmark | amd64 size S running |
| JanusGraph | Benchmark | amd64 size S running |
| ArcadeDB | Benchmark | amd64 size S running |
| TigerGraph | Desk research only (license §3.8 prohibits running comparative benchmarks) | Not run; cite audited LDBC SNB BI |
| GraphDB Free | Desk research only (license Art. 15.3 bars publishing evaluation results) | Not run/published |
| Stardog | Desk research only (evaluation license needs sign-up; anti-competitive-evaluation clause) | Not run |
| Azure Cosmos DB (Gremlin) | Desk research only (managed cloud) | Pending |
| Amazon Neptune | Desk research only (managed cloud) | Pending |

## License review and benchmark decisions (2026-12-09)

Checked every candidate's license for benchmark / "DeWitt" clauses before running or publishing anything.

| Database | License used | Benchmark / publication clause | Decision |
|---|---|---|---|
| TigerGraph Community | TigerGraph Community Edition License, §3.8 ([link](https://www.tigergraph.com/license-agreement/)) | Prohibits **running** comparative benchmarks, not only publishing them | **Not run.** Desk research only, citing the audited [LDBC SNB BI results](https://ldbcouncil.org/benchmarks/snb/bi/), kept separate from our measured charts. Harness adapter disabled unconditionally. No TigerGraph container was ever started; no TigerGraph results exist. |
| GraphDB Free | Ontotext License Agreement, Art. 15.3 ([link](https://graphdb.ontotext.com/LICENSE-GraphDB-Free.txt)) | "not allowed to publish evaluation results ... without the written permission of the Licensor" | **Not run / not published.** Desk research only. Harness adapter disabled; images removed; smoke-test artifacts deleted. (11.x also needs a registration-only license.) |
| Stardog | Stardog Free / Enterprise agreements ([link](https://www.stardog.com/legal/stardog-free/)) | Free is evaluation-only behind a license key (sign-up); bars evaluating "for the purpose of competing with Stardog" | **Not run.** Desk research only. |
| Neo4j Community 5.26 | GPL-3.0 ([link](https://github.com/neo4j/neo4j/blob/2026.10/LICENSE.txt)) | None | Run. (Enterprise terms are not used.) |
| Memgraph (MAGE image, Community) | BSL 1.1 with Additional Use Grant ([link](https://github.com/memgraph/memgraph/blob/master/licenses/BSL.txt)); MAGE Apache-2.0 | None in BSL (non-production use is granted). The Enterprise License (not used; no key) restricts publishing evaluations | Run, Community only, no enterprise key. |
| FalkorDB | SSPL-1.0 / AGPL-3.0 dual ([link](https://github.com/FalkorDB/FalkorDB/blob/main/LICENSE)) | None | Run. |
| NebulaGraph | Apache-2.0 ([link](https://github.com/vesoft-inc/nebula/blob/master/LICENSE)) | None | Run. |
| ArcadeDB | Apache-2.0 ([link](https://github.com/ArcadeData/arcadedb/blob/main/LICENSE)) | None | Run. |
| JanusGraph | Apache-2.0 ([link](https://github.com/JanusGraph/janusgraph/blob/master/LICENSE.txt)) | None | Run. |
| Cosmos DB Gremlin, Neptune | Cloud service terms | n/a (no cloud deploys) | Desk research only. |

## Results so far

Harness written (`bench/graph-db-eval/`, PR pending). Smoke tests on amd64 pass correctness checks for ehgraph, Neo4j, Memgraph, FalkorDB, NebulaGraph, JanusGraph; ArcadeDB shortest-path fix being re-checked. Full size-S amd64 run in progress.

## Open questions

- Customer workload profile (OLTP traversal vs analytics, data size, latency SLOs, cloud preference) is not stated; the report gives criteria by use case.

## Decisions

- 2026-12-09: TigerGraph is not run at all (Community license §3.8 prohibits running comparative benchmarks; no written permission). Covered from desk research with the audited LDBC SNB BI results, kept separate from our measured charts.
- 2026-12-09: GraphDB Free is not run or published (license Art. 15.3); Stardog desk research only. All other candidates' licenses (GPL-3.0, BSL 1.1 Community, SSPL/AGPL, Apache-2.0) have no benchmark clause.
- 2026-12-09: ehgraph is measured via HTTP tools (primary) and Bolt (secondary); Bolt shows ~41 ms per query from a missing TCP_NODELAY (crates/ehgraph/src/bolt.rs), recorded as a finding, not fixed in this evaluation.

- 2026-12-09: Managed services (Cosmos DB, Neptune) are desk research only; no cloud deploys.
- 2026-12-09: Benchmarks run on MS-A2 (amd64) and the DGX Spark (arm64); the Mac Studio is not used for runs (disk nearly full).

Last updated 2026-12-09.
