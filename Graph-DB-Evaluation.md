# Graph DB Evaluation (tracker)

Living tracker for the graph-database evaluation. Issue: [noetl/ehgraph#32](https://github.com/noetl/ehgraph/issues/32). Report: [Graph-DB-Evaluation-Report](Graph-DB-Evaluation-Report) (in progress). Due **Monday 2026-12-14**.

## Scope

End-to-end analysis and recommendations: graph strategy, scaling, read/write throughput and latency, reliability, HA, security, operations, licensing and cost, and a strategy to design, deploy and operate graph technology at scale. ehgraph is compared against each candidate.

Candidates (from the initial shortlist ranking; its scoring method is not stated and is not assumed here): TigerGraph, NebulaGraph, Neo4j, Memgraph, FalkorDB, Stardog, JanusGraph, ArcadeDB, Azure Cosmos DB (Gremlin API), Amazon Neptune, GraphDB. Plus ehgraph.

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
| ehgraph | Benchmark | Done: amd64 + arm64, S + M, all checks pass (Bolt at S only: shortest path 8/100 rejected by Cypher limit) |
| Neo4j Community | Benchmark | Done: amd64 + arm64, S + M, all checks pass |
| Memgraph | Benchmark | Done: amd64 + arm64, S + M, all checks pass |
| FalkorDB | Benchmark | Done: amd64 + arm64, S + M, all checks pass |
| NebulaGraph | Benchmark | Done: amd64 + arm64, S + M, all checks pass |
| JanusGraph | Benchmark | Done: amd64 + arm64, S + M, all checks pass |
| ArcadeDB | Benchmark | Done: amd64 + arm64, S + M, all checks pass |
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

### Revision 6 (2026-12-14 00:50 PT): published

Owner: fresh report with benchmarking and all latest changes. All benchmarks rerun on 2026-12-13 (amd64 and arm64) with ehgraph at `e53f879` (image index `sha256:33e78283...`) and the other six runnable engines at the same pinned images; results merged in PR [#42](https://github.com/noetl/ehgraph/pull/42) (`bench/graph-db-eval/results-2026-12-13/`). New changelog (§0), new §3.9 before/after, new §3.12 run-to-run variation, charts redrawn from the rerun. ehgraph: Bolt point read 41.1 to 0.12 ms and single Cypher write 250 to 1.55 ms p50 at size S on amd64 (after PRs #35, #37, #41); HTTP figures essentially unchanged; Bolt at size M was OOM-killed on both hosts and is reported as unmeasured. **No change to scores or ranking.** Reviews: Claude Code 0 P1, 3 P2 (fixed), Codex 0 P1, 1 P2 (fixed), final Claude check of the last edits 0 P1, 0 P2. PDF 235 pages + DOCX on the owner's box. Revision 5.1 kept in `v5-2026-12-11/`.

### Revision 5.1 (2026-12-11 17:52 PT): published

Added **§6.2 Final weighted ranking vs. initial shortlist ranking**: side-by-side table of all 13 evaluated products (final rank, scored edition, §1.2 score, initial shortlist rank and "v2"/"now" scores from §2.1, key reason), plus unranked rows for Spanner Omni (indicative 55), Stardog and GraphDB (not scored). One-sentence pointer added at the top of Section 6. §6.1 unchanged. The former §6.2 "What a single-score ranking can miss" is now §6.3 (nothing in the report referenced it as §6.2). PDF 227 pages. Revision 5 kept in `v5-2026-12-11/`.

### Revision 5 (2026-12-11 16:45 PT): published

Owner: add Google Cloud Spanner Graph, including its option to run outside Google Cloud, and a final explanation. Spanner Graph is now the 13th product (desk research only), covered in every section: licence (§1.1), weighted score (§1.2), security incl. PQC (§1.3), scaling (§1.4), runtime (§1.5), operations (§1.6), illustrative TCO (§1.7), engineering/protocols (§1.8, §4.2), matrix (§4.1), profile with "ehgraph vs Spanner Graph" (§5.13), §2 tables, §6 note and §8 risk; removed from §2.6 "Not covered". Outside-GCP option verified: **Spanner Omni** (self-managed, deploy anywhere: on-prem RHEL 9/Ubuntu 22 x86-64, AWS EKS/EC2, Azure AKS/VMs since 2026-12-02, Google Cloud; Preview 2026-04-22, GA 2026-09-30 with LTS `2026.r4-lts`; Spanner Graph supported, but scale-up graph algorithms excluded; no SLA; Commercial edition by quote). Score: managed Spanner Graph 78 (first; Neptune 72, Neo4j 71; top three are one tier as performance is capped desk-only), Omni 55 indicative. New **§1.10 Final conclusion and architecture recommendation** for an operational topology/device/event/dependency/issue graph with PQC requirements: shortlist comparison, decision table by hosting/PQC constraint, ehgraph positioning, principles (system of record separated via CDC, PQC at the transport boundary), what to avoid, PoC plan. Claude strict review: 0 P1, 4 P2 (3 in report, 1 in a working file), all fixed. PDF 225 pages. Revision 4 kept in `v4-2026-12-11/`.

### Revision 4 (2026-12-11 09:20 PT): published

Owner: add implementation languages, feature development and library health (incl. security), algorithms in use and planned, pluggable architecture, and client protocols (security and performance) for every candidate. Added **§1.8 Engineering, extensibility and protocol comparison** (key findings plus two summary tables; previous overall findings moved to §1.9) and **§4.2 Engineering, extensibility and client protocols (per product)** for all 12 products (existing matrix is now §4.1). About 260 new citations, all accessed 2026-12-11 (GitHub repos and release data, official docs, driver repos, security advisories). Corrections from that research applied across the report: FalkorDB removed Bolt in 4.20.0 and 6.x is a Rust engine (4.x C line continues); Memgraph `mage` repository archived and merged into `memgraph/memgraph` from 3.8.0; ArcadeDB has PageRank (`algo.pagerank`, not benchmarked); ehgraph Bolt latency (#33) fixed by PR #35 after our runs (our measured Bolt numbers kept and marked as pre-fix; the post-fix figure is project-published, not re-measured). Claude strict review: 0 P1, 7 P2 (all fixed); confirmation review: 0 P1, 3 P2 (two missing citations, one unused footnote), all fixed. PDF 189 pages. Revision 3 kept in `v3-2026-12-11/`.

### Revision 3 (2026-12-11 08:00 PT): published

Owner: "check all unverified points". All 208 "not verified" occurrences (112 lines) in revision 2 were re-checked against live primary sources (vendor docs, licence files, pricing, marketplace and SLA pages, accessed 2026-12-11) in six parallel batches; 163 patches applied with 180 dated citations. Each is now a cited fact or an explicit "not publicly disclosed" / "not documented" statement; points that depend on our own runs say "not tested / not measured". "not verified" now appears only in the legend and method statement. Notable corrections: Memgraph BSL change date (2030-09-12 on master; v3.9.0 tag malformed), Memgraph Enterprise supports Kerberos, Neptune SLA 99.99% Multi-AZ / 99.5% single-AZ, Cosmos DB data-plane RBAC not supported for Gremlin, NebulaGraph Cloud listed on Azure Marketplace, JanusGraph (BerkeleyDB JE) syncs on commit and ArcadeDB does not by default (durability notes updated). References to the commissioning party replaced with neutral wording in the report, this tracker, Home and issue #32. Claude review of the revision: 0 P1, 7 P2, all fixed. Revision 2 kept in `v2-2026-12-10/`.

### Revision 2 (2026-12-10 22:30 PT): published

Owner review asked for new Executive Summary parts; no benchmark reruns. Report wiki commit `27203e6`; PDF 117 pages + DOCX on the owner's box (v1 kept alongside).

- 1.1 License comparison first (legally binding): profiles P1 permissive (ehgraph, NebulaGraph OSS, ArcadeDB, JanusGraph: Apache-2.0), P2 commercial/proprietary (Neo4j EE/AuraDB, Memgraph EE, NebulaGraph EE/Cloud, FalkorDB Cloud, TigerGraph all editions incl. $0 Community, Stardog, GraphDB, Neptune, Cosmos DB), P3 copyleft/source-available (Neo4j Community GPL-3.0, FalkorDB SSPL/AGPL, Memgraph Community BSL 1.1). Benchmark/publishing clauses incl. TigerGraph EE (may run, may not publish) and Cloud, Memgraph EE §3.2(v), Neo4j online trial and Aura AUP, GraphDB Free, AWS Service Terms 1.8 (conditional), Microsoft reciprocal clause; NebulaGraph EE terms not public. Driver licenses. Why copyleft is a corporate concern.
- 1.2 Purpose/workload baseline, requirements, weighted scoring (PROPOSED BASELINE, reviewers to confirm), scores with low-confidence marks and sensitivity.
- 1.3 Security (authn, M2M, RBAC, encryption, audit, PQC, compliance); states our benchmarks ran without TLS and mostly without auth.
- 1.4 Scaling (NebulaGraph BALANCE DATA Enterprise-only; experimental in 3.8 OSS), 1.5 Runtime, 1.6 Operations/PaaS/marketplaces (listings not verified), 1.7 Illustrative 3-year TCO from public list prices (us-east-1 / East US, 2026-12-10) with stated assumptions; enterprise licenses "by quote".
- Fixes: reference numbering, consistent dates, independence disclosure (2.0), not-covered candidates (2.6), limitations and next steps (3.11).
- Review: Claude Code accuracy reviews of 1.1-1.7, 2.0, 2.6, 3.11 and references; all P1/P2 found were fixed; final verdict no P1/P2 remaining. Many items remain explicitly "not verified" (see report).

### Status (2026-12-09 23:50 PT): report ready for owner review

- Harness + results merged: PR [#34](https://github.com/noetl/ehgraph/pull/34) → `155be865` (`bench/graph-db-eval/`, results in `results-2026-12-09/`). Claude Code review: four passes, final verdict no P1/P2. Codex unavailable (usage limit).
- Report: [Graph-DB-Evaluation-Report](Graph-DB-Evaluation-Report) (wiki, with charts). Standalone PDF (67 pages), DOCX and Markdown prepared for the owner to send.
- ehgraph Bolt latency: [#33](https://github.com/noetl/ehgraph/issues/33).

### Headline measured numbers, size M (100,009 nodes / 999,954 edges), amd64 / arm64

Single node, each DB capped at 8 CPUs / 8 GiB, Python client on the same host. p50 latency in ms; 32-client 1-hop ops/s (client-limited for the fastest engines, see the results README).

| Engine | Load el/s | Write p50 | Point p50 | 1-hop p50 | 3-hop p50 | Shortest path p50 | 1-hop ops/s @32 | RSS after load MB |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| ehgraph | 81,209 / 39,552 | 1.47 / 14.5 | 0.23 / 0.89 | 0.26 / 0.99 | 9.63 / 13.1 | 21.2 / 25.0 | 37,299 / 33,165 | 4,080 / 4,129 |
| Neo4j Community | 52,676 / 34,688 | 0.80 / 3.62 | 0.30 / 1.59 | 0.37 / 2.25 | 1.21 / 4.40 | 0.54 / 2.54 | 36,043 / 29,224 | 3,824 / 3,804 |
| Memgraph | 88,160 / 69,614 | 0.12 / 0.34 | 0.11 / 0.084 | 0.16 / 0.52 | 1.41 / 2.32 | 96.2 / 143 | 36,903 / 43,494 | 811 / 754 |
| FalkorDB | 35,091 / 28,353 | 0.11 / 1.50 | 0.068 / 0.95 | 0.089 / 1.16 | 2.00 / 2.31 | 28.2 / 7.38 | 75,501 / 52,737 | 164 / 484 |
| ArcadeDB | 83,060 / 84,098 | 0.49 / 1.31 | 0.32 / 1.06 | 0.42 / 1.16 | 1.75 / 2.95 | 0.53 / 1.40 | 34,334 / 29,493 | 135 / 135 |
| NebulaGraph | 208,408 / 133,415 | 0.30 / 3.48 | 0.25 / 2.04 | 0.33 / 2.27 | 5.05 / 12.9 | 2.59 / 6.67 | 15,764 / 14,524 | 320 / 344 |
| JanusGraph | 27,687 / 23,760 | 0.91 / 7.51 | 0.39 / 2.58 | 0.48 / 2.89 | 11.3 / 19.2 | 3,987 / 3,678 | 5,629 / 13,828 | 5,470 / 5,665 |

Durability defaults differ: ehgraph and Neo4j sync each commit; Memgraph, FalkorDB and NebulaGraph do not by default, so write latencies are not like-for-like. Most engines show a ~1 ms single-client floor on the arm64 host (Memgraph does not), so per-op latency is not comparable across hosts.

## Open questions

- Target workload profile (OLTP traversal vs analytics, data size, latency SLOs, cloud preference) is not stated; the report gives criteria by use case.

## Decisions

- 2026-12-09: Published results exclude per-op latency samples (~34 MB, archived outside the repo), `.meta-*` dirs, logs and the throwaway ArcadeDB password.
- 2026-12-09: Harness v1 results superseded by v2 (after review fixes) and not published.

- 2026-12-09: TigerGraph is not run at all (Community license §3.8 prohibits running comparative benchmarks; no written permission). Covered from desk research with the audited LDBC SNB BI results, kept separate from our measured charts.
- 2026-12-09: GraphDB Free is not run or published (license Art. 15.3); Stardog desk research only. All other candidates' licenses (GPL-3.0, BSL 1.1 Community, SSPL/AGPL, Apache-2.0) have no benchmark clause.
- 2026-12-09: ehgraph is measured via HTTP tools (primary) and Bolt (secondary); Bolt shows ~41 ms per query from a missing TCP_NODELAY (crates/ehgraph/src/bolt.rs), recorded as a finding, not fixed in this evaluation.

- 2026-12-09: Managed services (Cosmos DB, Neptune) are desk research only; no cloud deploys.
- 2026-12-09: Benchmarks run on MS-A2 (amd64) and the DGX Spark (arm64); the Mac Studio is not used for runs (disk nearly full).

Last updated 2026-12-11 17:52 PT.
