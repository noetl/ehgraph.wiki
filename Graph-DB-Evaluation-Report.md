# Graph Database Evaluation — Strategy, Scaling, Performance, HA and Security

| | |
|---|---|
| **Date** | 2026-12-14 |
| **Prepared** | 2026-12-10 |
| **Revised** | 2026-12-14 (revision 6: fresh benchmark rerun on ehgraph `e53f879` and all other runnable engines; the full revision history is in the changelog, Section 0) |
| **Desk research** | Verified against vendor documentation and official sources as of 9–11 December 2026 |
| **Measurements** | Single-node container benchmark on one amd64 and one arm64 host, rerun 2026-12-13 22:48–23:33 PST (2026-12-14 06:48–07:33 UTC) for revision 6; the previous runs of 2026-12-09 22:13–23:03 PST (2026-12-10 06:13–07:03 UTC) are kept for comparison (Section 3) |

---

## 0. Changelog

**Earlier revisions (one line each):**

- **Revision 1 (prepared 2026-12-10).** Initial report: desk research on 12 products (11 candidates plus ehgraph) and the single-node container benchmark of the seven runnable engines from the 2026-12-09 runs.
- **Revision 2.** Added the executive-summary sections: baseline requirements and weighted scoring, licensing, security, scaling, runtime, operations and illustrative TCO.
- **Revision 3.** Re-checked every point previously marked "not verified" against live primary sources and replaced it with a cited fact or an explicit "not publicly disclosed"; neutral wording throughout.
- **Revision 4.** Added Sections 1.8 and 4.2 on implementation languages, library health, algorithms, extensibility and client protocols, with corrections from that research (FalkorDB Bolt removal and Rust 6.x engine, Memgraph MAGE repository archived, ehgraph Bolt fix after our runs).
- **Revision 5.** Added Google Cloud Spanner Graph, managed and self-managed as Spanner Omni, as the 13th product across all sections (desk research only), and Section 1.10, the final conclusion and architecture recommendation.
- **Revision 5.1 (2026-12-11).** Added §6.2, a side-by-side table of the final weighted ranking against the initial shortlist ranking; the former §6.2 became §6.3.

**Revision 6 (2026-12-14): fresh benchmark rerun.**

- **Rerun.** The same harness (`bench/graph-db-eval`, unchanged since the 2026-12-09 result set) was rerun from ehgraph `main` at `e53f879` on the same two hosts, with the same limits (8 CPUs, 8 GiB per database container), the same client image and drivers, and the same pinned image digests for every engine except ehgraph [^r6-8]. All seven engines ran at sizes S and M on both hosts, and ehgraph over Bolt ran at S and, for the first time, at M.
  - amd64: AMD Ryzen 9 9955HX, runs under `nice -n 10`, 2026-12-13 22:48–23:25 PST.
  - arm64: NVIDIA DGX Spark, 2026-12-13 22:50–23:33 PST.
  - ehgraph image `ghcr.io/noetl/ehgraph:e53f879`: multi-arch index `sha256:33e78283cea10eea26c48a91f8aaa2baea303ed7911f00cc4ff33fa41ce95195`; amd64 child manifest `sha256:b264b98d7e904af3f45f7025d7d465b953297835b3fcf686d4b12dddb6ff8447` (local image id 783ab624435f); arm64 child manifest `sha256:ee7f76e32ee3f6fbf22a6e7c61c0a8785a685757ea7bcbab6bddf8c59086e334` (local image id 5cf7bad92883). The harness recorded the locally resolved digest: amd64 `sha256:8c3eefab3118…`, arm64 `sha256:33e78283cea1…` (the index). Previous image: `e709836` (2026-12-09 22:13–23:03 PST).
  - Every run of the seven main engines finished with status ok and verdict pass. All benchmark containers and volumes were removed after the runs.
- **ehgraph changes between `e709836` and `e53f879`** (merged pull requests; ehgraph still reports version 0.1.0 and has no GitHub releases):
  - PR #35, `fix(bolt): set TCP_NODELAY on accepted sockets (#33)`, merged 2026-12-10 09:20 PST. It fixed issue #33 (Bolt ~40 ms per request), which was closed on 2026-12-10 [^r6-1][^r6-2].
  - PR #37, `perf(api): advance cached head view incrementally on commits (#36)`, merged 2026-12-12 22:15 PST. It fixes #36, "Cypher writes rebuild the whole head view: ~34 ms per CREATE at 10k nodes / 100k edges (vs ~1.3 ms graph.upsert)", with an immutable base SessionGraph plus a copy-on-write delta overlay [^r6-3][^r6-7].
  - PR #38, `fix(cypher): detect edge-move and endpoint-reactivation write skew in tx conflict check`, merged 2026-12-12 22:18 PST [^r6-4].
  - PR #40, `perf(tx): O(delta) indexed commit-time conflict check with exact full-scan fallback`, merged 2026-12-13 08:49 PST [^r6-5].
  - PR #41, `perf(head-view): background compaction and single-flight coalesced rebuilds (follow-up to #37)`, merged 2026-12-13 08:52 PST [^r6-6].
  - PR #39 only pinned a deploy image.
- **ehgraph before/after (2026-12-09 `e709836` → 2026-12-13 `e53f879`; p50 unless noted):**

  | Measurement | amd64 | arm64 |
  |---|---:|---:|
  | Bolt, size S: point read (ms) | 41.1 → 0.12 | 41.9 → 0.60 |
  | Bolt, size S: 1-hop (ms) | 41.2 → 0.18 | 42.1 → 0.71 |
  | Bolt, size S: single Cypher write (ms) | 250 → 1.55 | 271 → 12.9 |
  | Bolt, size S: 1-hop ops/s, 32 clients | 769 → 46,499 | 763 → 39,298 |
  | Bolt, size M | not run → OOM-killed | not run → OOM-killed |
  | HTTP, size M: point read (ms) | 0.23 → 0.23 | 0.89 → 0.90 |
  | HTTP, size M: 3-hop (ms) | 9.63 → 9.10 | 13.1 → 12.6 |
  | HTTP, size M: shortest path (ms) | 21.2 → 20.8 | 25.0 → 23.9 |
  | HTTP, size M: single write, `graph.upsert` (ms) | 1.47 → 1.55 | 14.5 → 12.0 |
  | HTTP, size M: 1-hop ops/s, 32 clients | 37,299 → 37,378 | 33,165 → 33,221 |
  | HTTP, size M: bulk load (elements/s) | 81,209 → 91,709 | 39,552 → 45,179 |
  | HTTP, size M: RSS after load (MiB) | 4,080 → 4,119 | 4,129 → 4,125 |

  The Bolt `TCP_NODELAY` defect is fixed and now measured, and single Cypher writes over Bolt at size S are as fast as `graph.upsert` (Section 3.9). The HTTP figures, which are ehgraph's main measured interface, changed little.
- **What could not run.** ehgraph over Bolt at size M: on both hosts the ehgraph container was killed by the memory-cgroup OOM killer during the single-write workload (exit 137; 590 of 1,000 writes completed on amd64, 406 on arm64), and every later workload failed. RSS after load was about 4.1 GiB, the same as the HTTP M run, which survived. The run was not repeated with a larger memory limit, to keep limits identical, and the cause was not investigated further. No Bolt M latencies are reported (Section 3.9). TigerGraph, GraphDB and Stardog remain unmeasured for licence reasons, and the managed services and Spanner Graph remain desk research only.
- **Run-to-run variation.** Some engines with identical images moved materially between the two runs, for example FalkorDB's amd64 M shortest-path median (28.2 → 5.70 ms), JanusGraph's amd64 M 32-client throughput (5,629 → 22,769 ops/s) and NebulaGraph's amd64 S bulk load (74,416 → 20,045 elements/s). These are reported as run-to-run variation, without inferred causes (Section 3.12).
- **Scores and ranking: no change.** All totals, ranks, sensitivity results and the §6.2 table are unchanged.
  - ehgraph keeps P3. The fixed Bolt path removes a defect on a secondary interface, but the HTTP results that the P3 rationale rests on are essentially unchanged: ehgraph still has the slowest single writes of the seven, a 3-hop median well behind the leaders (sixth of seven on amd64 at M), and a shortest-path median behind four engines at M on amd64. The Bolt M run failed with an OOM kill, so there is no M-scale evidence for Bolt. None of this meets the "meets Musts and most Shoulds" level of a 4.
  - The other six measured engines ran identical images, so their scores are kept. The rerun's largest shifts for them (FalkorDB's 3-hop and shortest path, JanusGraph's 32-client throughput) are within the run-to-run variation seen between two runs of the same image and do not change the relative position each score rests on: FalkorDB already scored 4 and keeps the lowest simple-read latencies on amd64 and the highest 32-client throughput on both hosts; JanusGraph keeps the slowest shortest path by about three orders of magnitude (2,913 ms at M on amd64). The performance rationales in §1.2 now quote the rerun figures; Neo4j's no longer claims the lowest 3-hop median, which FalkorDB had in the rerun.
- **Sections updated.** Header; this changelog; the Section 1 introduction; Section 3 throughout (new tables, charts from the rerun, §3.1/§3.2 dates and digests, §3.9 before/after, new §3.12); measured figures and ehgraph statements in §1.2 (rationales only), §1.5, §1.8, §1.9, §1.10, §2.3, §4.2, §5 profiles, §6.2 (note only), §7.5 and Appendix A. The four notes on how Spanner Graph entered the evaluation now read "added when the evaluation scope was extended". New sources are footnotes [^r6-1] to [^r6-8] below; all earlier footnotes and references are kept.

#### Sources for revision 6

[^r6-1]: noetl/ehgraph PR #35, "fix(bolt): set TCP_NODELAY on accepted sockets (#33)" (merged 2026-12-10) — https://github.com/noetl/ehgraph/pull/35 — accessed 2026-12-13
[^r6-2]: noetl/ehgraph issue #33, "Bolt: ~40 ms per request (no TCP_NODELAY, multi-write replies)" (closed 2026-12-10) — https://github.com/noetl/ehgraph/issues/33 — accessed 2026-12-13
[^r6-3]: noetl/ehgraph PR #37, "perf(api): advance cached head view incrementally on commits (#36)" (merged 2026-12-12) — https://github.com/noetl/ehgraph/pull/37 — accessed 2026-12-13
[^r6-4]: noetl/ehgraph PR #38, "fix(cypher): detect edge-move and endpoint-reactivation write skew in tx conflict check" (merged 2026-12-12) — https://github.com/noetl/ehgraph/pull/38 — accessed 2026-12-13
[^r6-5]: noetl/ehgraph PR #40, "perf(tx): O(delta) indexed commit-time conflict check with exact full-scan fallback" (merged 2026-12-13) — https://github.com/noetl/ehgraph/pull/40 — accessed 2026-12-13
[^r6-6]: noetl/ehgraph PR #41, "perf(head-view): background compaction and single-flight coalesced rebuilds (follow-up to #37)" (merged 2026-12-13) — https://github.com/noetl/ehgraph/pull/41 — accessed 2026-12-13
[^r6-7]: noetl/ehgraph issue #36, "Cypher writes rebuild the whole head view: ~34 ms per CREATE at 10k nodes / 100k edges (vs ~1.3 ms graph.upsert)" — https://github.com/noetl/ehgraph/issues/36 — accessed 2026-12-13
[^r6-8]: ehgraph benchmark harness results, directory `bench/graph-db-eval/results-2026-12-13/` (summary.md, summary.csv, charts and per-run JSON files of the 2026-12-13 rerun) in https://github.com/noetl/ehgraph — accessed 2026-12-13

---

## 1. Executive summary

This summary covers 13 products. Revision 5 adds Google Cloud Spanner Graph as the 13th, desk-researched only and not benchmarked. It is assessed in two forms throughout: **managed Spanner** on Google Cloud, and **Spanner Omni**, the self-managed version that runs on-premises, on AWS, on Azure or on Google Cloud. The summary starts with the legally binding licensing picture, then the proposed baseline requirements and weighted scoring, followed by security, scaling, runtime, operations and an illustrative TCO. Section 1.8 compares implementation languages, library health, algorithms, extensibility and client protocols (detail in Section 4.2). Section 1.9 gives the overall findings, recommendations and headline measured results; revision 6 replaced every measured figure with a fresh benchmark rerun of 2026-12-13 (changelog in Section 0). Section 1.10 gives the final conclusion and an architecture recommendation for an operational network-topology graph with post-quantum (PQC) requirements. New facts in Sections 1.1–1.8 are cited as footnotes; "not verified" marks claims we could not confirm from a current primary source, and "by quote" marks prices that are not public.

### 1.1 License comparison

**Profiles.** P1 = permissive licence, free to use internally (Apache-2.0, MIT, BSD). P2 = commercial or proprietary: a subscription, a capacity- or node-based licence, managed-service pay-as-you-go, or a $0 proprietary "free" edition with contractual limits. P3 = copyleft or source-available with use restrictions (GPL-3.0, AGPL-3.0, SSPL-1.0, BSL 1.1). One product can fall into more than one profile, depending on the edition.

#### Profile summary

| Profile | Products (edition) | Public pricing |
|---|---|---|
| **P1 permissive** | ehgraph (Apache-2.0) [^lic1]; NebulaGraph open source (Apache-2.0) [^lic19]; ArcadeDB (Apache-2.0, "No enterprise edition") [^lic38][^lic39]; JanusGraph (Apache-2.0 code, CC-BY-4.0 docs) [^lic40] | $0. ArcadeDB sells support subscriptions only [^lic39]. |
| **P2 commercial / proprietary** | Neo4j Enterprise and AuraDB [^lic4]; Memgraph Enterprise [^lic10][^lic11]; NebulaGraph Enterprise and Cloud [^lic20]; FalkorDB Cloud [^lic35]; TigerGraph Enterprise, Savanna and Community ($0) [^lic14][^lic17]; Stardog Enterprise, Cloud and Free ($0, evaluation only) [^lic24][^lic25][^lic27]; GraphDB Enterprise and Free ($0) [^lic29][^lic30][^lic31]; Amazon Neptune (pay-as-you-go) [^lic43]; Azure Cosmos DB for Apache Gremlin (pay-as-you-go) [^lic46]; Google Cloud Spanner Graph, managed (pay-as-you-go; Enterprise or Enterprise Plus edition required for graph) [^sb-2][^sb-3]; Spanner Omni Developer ($0, non-production) and Commercial (annual per-vCPU subscription) [^sa-5] | Published: AuraDB Professional $0.09/GB/hour and Business Critical $0.20/GB/hour [^lic4]. TigerGraph Savanna $45 per GB/month, Business Critical $126 per GB/month [^lic17]. FalkorDB Cloud Startup from $73/1 GB/month, Pro from $350/8 GB/month [^lic35]. Neptune db.r5.large on demand $0.348/hour, storage $0.10/GB-month, I/O $0.20 per million requests, US East (N. Virginia) (pricing-page example; no page date) [^lic43]. Cosmos DB provisioned throughput $0.008 per 100 RU/s per hour, storage $0.25/GB-month, East US (Azure Retail Prices API, effective from 2016-04-01) [^lic46]. Managed Spanner, regional us-central1/us-east1, per node-hour including all 3 replicas: Enterprise $1.23, Enterprise Plus $1.71; SSD storage $0.30/GiB-month (pricing page as served 2026-12-11) [^sb-3]. **By quote:** Neo4j EE, Memgraph EE (priced by memory capacity), NebulaGraph EE, TigerGraph EE (annual licence priced by data capacity), Stardog, GraphDB, FalkorDB Enterprise, Spanner Omni Commercial ("contact Google") [^lic4][^lic11][^lic16][^lic20][^lic27][^lic31][^lic35][^sa-5]. |
| **P3 copyleft / source-available** | Neo4j Community (GPL-3.0) [^lic2]; FalkorDB (SSPL-1.0 or AGPL-3.0, at the user's option) [^lic34]; Memgraph Community (BSL 1.1 with an Additional Use Grant; changes to Apache-2.0 on a change date in 2030 (2030-09-12 on the current master branch; the v3.9.0 tag carries a malformed date) [^vg1-1][^vg1-2][^vg1-3]) [^lic9] | $0 |

#### Licence and benchmark-clause table

| Product | Edition | Licence | Profile | Key restrictions | Benchmark / publishing ("DeWitt") clause | Official client driver licences | Source |
|---|---|---|---|---|---|---|---|
| ehgraph | (single edition) | Apache-2.0 | P1 | Standard Apache-2.0 terms: notice and attribution | None (standard Apache-2.0 text) | Uses standard Neo4j drivers over Bolt (Apache-2.0); also HTTP and MCP [^lic1][^lic7] | [^lic1] |
| Neo4j | Community | GPL-3.0 | P3 | Copyleft on conveyed copies. A signed commercial agreement supersedes the GPL [^lic2]. | None in GPL-3.0 | Java and Python drivers Apache-2.0 (Python driver partly under the PSF License v2) [^lic7][^lic8] | [^lic2][^lic4] |
| Neo4j | Enterprise (self-managed) | Neo4j Software Agreement (commercial) | P2, by quote | Internal licence for business purposes for the subscription term. Bars reverse engineering and modification. Addendum 2.2(ii) bars running GPL/AGPL versions of the same project during the term plus 36 months [^lic5]. | **None found** in the Software Agreement (updated 17 Jun 2026) [^lic5]. The **Online Trial Agreement** §4(v) bars publishing or disclosing "the results of any benchmarking of the Products" without prior written permission [^lic6]. | As Community [^lic7][^lic8] | [^lic3][^lic5][^lic6] |
| Neo4j | AuraDB (managed) | Order form / cloud terms | P2, published (see above) | Not assessed: the cloud terms were reviewed for a benchmark clause only [^vg1-4][^vg1-5] | No benchmark clause found in the Neo4j cloud agreement or the Aura self-serve terms [^vg1-4][^vg1-5] | As Community | [^lic3][^lic4] |
| Memgraph | Community | BSL 1.1 with an Additional Use Grant | P3 | Production use allowed only for an "Authorised Purpose" (internal business). No embedding or distribution to third parties, no database-as-a-service, no competing product. Changes to Apache-2.0 on a change date in 2030 (2030-09-12 on the current master branch; the v3.9.0 tag, the version we ran, carries a malformed date) [^vg1-1][^vg1-2][^vg1-3]. | None found in the BSL text [^lic9] | Neo4j Python driver (Apache-2.0) and GQLAlchemy (Apache-2.0) [^lic12][^lic13]. Other languages listed [^lic56]: mgclient (C), pymgclient, rsmgclient and nodemgclient are Apache-2.0; mgconsole is GPL-3.0 [^vg1-6]. | [^lic9] |
| Memgraph | Enterprise | Memgraph Enterprise Licence Agreement (1 Jan 2026) | P2, by quote | §3.2: no third-party access, distribution, service-bureau use, or reverse engineering [^lic10] | **Yes.** §3.2(v): may not "conduct any competitive analysis, publish or share with any third party any results of any technical evaluation or tests performed on the Software" without prior written consent [^lic10] | As Community | [^lic10][^lic11] |
| NebulaGraph | Open source | Apache-2.0 | P1 | None beyond Apache-2.0. The README allows use as a SaaS back end [^lic19]. | None | nebula-java and nebula-go Apache-2.0 [^lic22][^lic23]. nebula-python Apache-2.0 (pyproject.toml and LICENSES/Apache-2.0.txt) [^vg1-7] | [^lic19] |
| NebulaGraph | Enterprise / Cloud | Commercial; terms not public | P2, by quote (Cloud is pay-as-you-go; no prices shown) | Not publicly disclosed (EE terms provided under contract) [^vg1-8] | **EE terms not public** (no EE licence or EULA published on nebula-graph.io; provided under contract) [^vg1-8]. The website terms of service have no benchmark clause [^lic21]. | As open source | [^lic20][^lic21] |
| FalkorDB | Server | SSPL-1.0 or AGPL-3.0 (user's choice) | P3 | Obligations if offered as a network service (see note). The vendor says both licences "permit internal and commercial use" [^lic34]. | None found | falkordb-py and falkordb-ts MIT [^lic36][^lic37]. JFalkorDB BSD-3-Clause [^vg1-9]. | [^lic34] |
| FalkorDB | Cloud / Enterprise | Commercial | P2, published or tailored | Not publicly disclosed (no terms published) [^vg1-10] | Terms not public: no terms-of-service page is linked from falkordb.com (terms URLs return 404) [^vg1-10] | As above | [^lic35] |
| TigerGraph | Community | TigerGraph Software Subscription Agreement (updated 5 Mar 2026) | P2 ($0, proprietary) | Up to 300 GB of combined graph and vector data, "solely for Your internal use" [^lic14]. Single server only [^lic16]. | **Yes.** §3.8: "not permitted to run, share or publish benchmark or comparison tests" under a Community or Enterprise Evaluation licence. The Community grant also excludes "benchmarking purposes" [^lic14]. | pyTigerGraph and ecosys (JDBC) Apache-2.0 [^lic18]. The JDBC driver pom.xml also declares Apache-2.0 [^vg1-11]. | [^lic14][^lic16] |
| TigerGraph | Enterprise / Savanna | Same agreement / Cloud Subscription Terms | P2 (EE by quote; Savanna published) | Subscription term per order [^lic14] | **Yes.** §3.8: EE licensees may run benchmarks ("While you may run benchmark testing with the Licensed Software under an Enterprise License") but "may not disclose, publicly display, publish, share or provide to any third party" the results [^lic14][^vg1-27]. Cloud terms §3(7): may not "perform benchmarking of the Cloud Services" [^lic15]. | As Community | [^lic14][^lic15][^lic17] |
| Stardog | Free | Stardog Free licence (rev. 13 Dec 2022) | P2 ($0, evaluation only) | "For the sole purpose of evaluating Stardog". No other business use. §3(b)(iv): no evaluation "for the purpose of competing with Stardog" [^lic24]. | No explicit benchmark clause. The anti-competitive-evaluation clause §3(b)(iv) applies [^lic24]. | pystardog and stardog.js Apache-2.0 [^lic28] | [^lic24] |
| Stardog | Enterprise / Cloud | Enterprise Subscription Agreement v1.4 (26 Oct 2026); Cloud Essentials and Free agreement (9 Jul 2024) | P2, by quote | EE §6(b)(iii): no evaluation for competing purposes [^lic25]. Cloud §8(a): no competitive service [^lic26]. | **None found** in either agreement [^lic25][^lic26]. The pricing FAQ says EE support helps subscribers "run benchmark tests" [^lic27]. | As Free | [^lic25][^lic26][^lic27] |
| GraphDB | Free | Ontotext Licence Agreement (GraphDB Free) | P2 ($0, proprietary) | Free of licence fees (Art. 6.1). The EULA limits Free to "non-production purposes" (Art. 3.3) [^lic29][^lic30]. | **Yes.** Art. 15.3: "not allowed to publish evaluation results obtained through the use of the Licensed Software without the written permission of the Licensor" [^lic29] | RDF4J BSD-3-Clause per the repository; Ontotext lists it as EDL-1.0 [^lic32][^lic30]. graphdb.js Apache-2.0 [^lic33]. | [^lic29] |
| GraphDB | Enterprise (commercial) | Ontotext End-User Licence Agreement, plus an individual signed agreement | P2, by quote | Fees per individual agreement (Art. 5). Ontotext may amend the EULA unilaterally (Art. 25.2) [^lic30]. | **None found** in the public EULA [^lic30]. The individual signed agreement is **not public** (terms provided under the signed agreement). The Free agreement text also names Standard and Enterprise editions, so Art. 15.3 may apply if licensed under it [^lic29]. | As Free | [^lic30][^lic31] |
| JanusGraph | (single edition) | Apache-2.0 (code); CC-BY-4.0 (docs after 27 Dec 2016) | P1 | None beyond Apache-2.0 | None | Apache TinkerPop Gremlin drivers, Apache-2.0 [^lic41] | [^lic40] |
| ArcadeDB | (single edition) | Apache-2.0 | P1 | "FREE for any usage … no strings attached" [^lic39] | None | Python bindings (arcadedb-python, arcadedb-drivers) Apache-2.0 [^vg1-12]; other languages use standard protocol drivers | [^lic38][^lic39] |
| Amazon Neptune | Managed service | AWS Customer Agreement and Service Terms | P2 pay-as-you-go | AWS terms | **Permitted with conditions.** Service Terms §1.8 (updated 4 Dec 2026): you may run benchmarks, but a disclosure must include everything needed to replicate it, and AWS may benchmark your products in return [^lic42]. The Service Terms have no Neptune-specific section [^vg1-13]. | TinkerPop gremlin-driver Apache-2.0 [^lic41][^lic44]. Neptune's own gremlin-client Apache-2.0 [^vg1-14]. | [^lic42][^lic43] |
| Azure Cosmos DB for Apache Gremlin | Managed service | Microsoft Product Terms (Online Services) | P2 pay-as-you-go | Microsoft terms | **Reciprocal.** "Competitive Benchmarking": a licensee that offers a competitive product "waives any restrictions on competitive use and benchmark testing" by using the service; otherwise it "is not allowed to use the Online Service" [^lic45]. Customer Agreement body not readable, so not checked. | Recommends TinkerPop 3.4.x drivers (Gremlin.NET, Java, Python, Node.js; Apache-2.0) [^lic47][^lic41] | [^lic45][^lic46] |
| Google Cloud Spanner Graph | Managed Spanner (Google Cloud), Enterprise or Enterprise Plus edition (graph is not available in Standard) [^sb-2][^sb-1] | Google Cloud Terms of Service plus Service Specific Terms | P2 pay-as-you-go (published) | Google Cloud terms. The Service Specific Terms have no Spanner-specific section [^sa-10]. ToS §9 (Publicity) needs written consent for a press release or blog post about "Customer's use of the Services"; whether that covers independent benchmark write-ups is not addressed [^sa-9]. Lock-in: managed Spanner runs on Google Cloud only; Spanner Omni is the portability route (next row) | **Permitted with conditions.** SST §7 "Benchmarking" (all Google Cloud Services): the account holder "may itself (but may not permit a third party to)" run tests. Publication requires "all necessary information to replicate the Tests" and a reciprocal right for Google to benchmark the publisher's public products. Tests "on behalf of a hyperscale public cloud provider" need prior written consent [^sa-10]. The ToS itself has no benchmarking section [^sa-9] | Apache-2.0: java-spanner, python-spanner, nodejs-spanner, google-cloud-go, java-spanner-jdbc [^sa-11][^sa-12][^sa-13][^sa-14][^sa-15] (several of these repos are archived and have moved to monorepos [^sb-13]) | [^sa-9][^sa-10][^sb-3] |
| Google Cloud Spanner Graph | Spanner Omni (self-managed; on-premises, AWS, Azure, Google Cloud) — Developer and Commercial editions | Downloadable "Software" under SST §3 General Software Terms (royalty-free unless otherwise stated, non-exclusive, non-transferable; usage report within 30 days of a request; delete all copies on termination) [^sa-9][^sa-10]. Commercial terms "align with your commercial contract" [^sa-5]. No dedicated Omni licence page found [^sa-5] | P2: Developer $0 (proprietary, non-production); Commercial by quote | **Developer:** "available at no charge for non-production environments"; community support only, no workers. A single server with ≤4 vCPUs does not expire; larger deployments expire after 90 days, after which writes are disabled. The free perpetual key is single-deployment and has no backup/restore [^sa-5]. **Commercial:** required for production; annual per-vCPU subscription (90-day quarterly PoC option); mandatory monthly usage report by the 5th [^sa-5][^sa-6] | **Not documented.** §7 is written for "Services", and the SST state that "Software does not constitute Services" [^sa-10]. Commercial terms follow the individual contract [^sa-5]. Confirm in writing before publishing Omni results | Omni client libraries: Java, Go, Python [^sa-7] (same Apache-2.0 libraries as above) | [^sa-5][^sa-6][^sa-10] |

#### Notes

- **Benchmark-clause outcome.** Free editions that forbid benchmarking or publication: TigerGraph Community (§3.8) and GraphDB Free (Art. 15.3). Stardog Free is evaluation-only. Commercial terms that forbid publication: TigerGraph EE (may run, may not publish), TigerGraph Cloud (no benchmarking), Memgraph EE (§3.2(v)) and Neo4j's online trial (§4(v)). The public Neo4j Software Agreement and Stardog Enterprise Agreement contain no such clause. AWS allows benchmarking with a duty to disclose how to replicate it; Microsoft's clause is reciprocal. Google's SST §7 combines both conditions (replication detail and a reciprocal right) and adds that the account holder may not let a third party run the tests, so a managed-Spanner benchmark has to be run by the account-holding organisation itself [^sa-10]. Whether §7 applies to Spanner Omni is not documented [^sa-10]. None of the open-source licences (Apache-2.0, GPL, AGPL, SSPL, BSL) contains a benchmark clause.
- **Client drivers** are permissive (Apache-2.0 or MIT) for every vendor checked, including the copyleft servers (Neo4j, FalkorDB, Memgraph) and Google's Spanner client libraries [^sa-11][^sa-14]. Linking an application to a driver therefore does not, on its own, bring the server's copyleft terms into the application [^lic7][^lic36][^lic13].

#### Why copyleft and source-available licences are a concern in corporate environments

The risk depends on what the organisation does with the software, not just on the licence name.

- **GPL-3.0 (Neo4j CE).** Internal use of an unmodified server is usually fine. GPL-3.0 lets you "make, run and propagate covered works that you do not convey, without conditions", and "mere interaction with a user through a computer network … is not conveying" [^lic48]. Obligations start when you **distribute** (convey) the software, for example by embedding or shipping it with a product.
- **AGPL-3.0 (FalkorDB option).** §13 closes the network gap. If you **modify** the program, users "interacting with it remotely through a computer network" must be offered its Corresponding Source [^lic49].
- **SSPL-1.0 (FalkorDB option).** §13 goes further. If you **offer the program as a service**, you must release the "Service Source Code", which includes "management software, user interfaces, application program interfaces" [^lic51]. MongoDB's FAQ says internal use, including by subsidiaries, does not trigger this [^lic50]. OSI does not treat SSPL as open source [^lic52].
- **BSL 1.1 (Memgraph CE).** BSL "is not an Open Source license". Production use outside the Additional Use Grant requires a commercial licence. Each version converts to a GPL-compatible licence by its Change Date, at the latest four years after release [^lic54][^lic53]. Memgraph's grant limits production use to internal purposes and excludes embedding or distribution, database-as-a-service, and competing products [^lic9].

**Linking vs network use.** Applications talk to these servers over a network protocol (Bolt, RESP, HTTP) through permissively licensed drivers. That is normally not linking. The exposure comes from modifying the server, embedding or redistributing it, or offering it as a hosted service.

**Cost.** Each P3 deployment still needs legal review of the intended use: internal, embedded, SaaS or OEM. P1 products (Apache-2.0, OSI-approved [^lic55]) avoid that review for most uses. This is not legal advice.

#### Sources for 1.1

[^lic1]: ehgraph LICENSE (Apache License 2.0), Cargo.toml `license = "Apache-2.0"`, and README (Bolt / Neo4j drivers) — local `~/projects/ehgraph-bench/LICENSE`, `Cargo.toml`, `README.md`; repository https://github.com/noetl/ehgraph — accessed 2026-12-10
[^lic2]: Neo4j LICENSE.txt — https://raw.githubusercontent.com/neo4j/neo4j/dev/LICENSE.txt — accessed 2026-12-10
[^lic3]: Neo4j legal terms overview (page dated 2026-09-11) — https://neo4j.com/licensing/ — accessed 2026-12-10
[^lic4]: Neo4j pricing (modified 2026-06-02) — https://neo4j.com/pricing/ — accessed 2026-12-10
[^lic5]: Neo4j Software Agreement (last updated 17 Jun 2026) — https://neo4j.com/legal-terms/software-agreement/ — accessed 2026-12-10
[^lic6]: Neo4j Online Trial Agreement §4(v) — https://neo4j.com/terms/online-trial-agreement/ — accessed 2026-12-10
[^lic7]: Neo4j Java driver LICENSE — https://raw.githubusercontent.com/neo4j/neo4j-java-driver/6.x/LICENSE.txt — accessed 2026-12-10
[^lic8]: Neo4j Python driver LICENSE — https://raw.githubusercontent.com/neo4j/neo4j-python-driver/6.x/LICENSE.txt — accessed 2026-12-10
[^lic9]: Memgraph BSL 1.1 with Additional Use Grant (1 Jan 2026) — https://raw.githubusercontent.com/memgraph/memgraph/master/licenses/BSL.txt — accessed 2026-12-10
[^lic10]: Memgraph Enterprise Licence Agreement, Global Version, 1 Jan 2026, §3.2 — https://raw.githubusercontent.com/memgraph/memgraph/master/licenses/MEL.pdf — accessed 2026-12-10
[^lic11]: Memgraph pricing — https://memgraph.com/pricing — accessed 2026-12-10
[^lic12]: Memgraph Python client docs — https://memgraph.com/docs/client-libraries/python — accessed 2026-12-10
[^lic13]: GQLAlchemy LICENSE — https://github.com/memgraph/gqlalchemy — accessed 2026-12-10
[^lic14]: TigerGraph Software Subscription Agreement (updated 5 Mar 2026) — https://www.tigergraph.com/license-agreement/ — accessed 2026-12-10
[^lic15]: TigerGraph Cloud Subscription Terms (updated 19 Sep 2019) — https://www.tigergraph.com/tigergraph-cloud-subscription-terms/ — accessed 2026-12-10
[^lic16]: TigerGraph comparison of editions (4.2) — https://www.tigergraph.com/docs/tigergraph-server/4.2/intro/comparison-of-editions — accessed 2026-12-10
[^lic17]: TigerGraph pricing (no page date) — https://www.tigergraph.com/pricing/ — accessed 2026-12-10
[^lic18]: pyTigerGraph LICENSE and ecosys LICENSE — https://github.com/tigergraph/pyTigerGraph/blob/master/LICENSE ; https://github.com/tigergraph/ecosys/blob/master/LICENSE — accessed 2026-12-10
[^lic19]: NebulaGraph repository and LICENSE — https://github.com/vesoft-inc/nebula — accessed 2026-12-10
[^lic20]: NebulaGraph pricing (published 24 Nov 2026) — https://www.nebula-graph.io/pricing — accessed 2026-12-10
[^lic21]: NebulaGraph terms of service (last updated 1 Oct 2020) — https://www.nebula-graph.io/terms-of-service — accessed 2026-12-10
[^lic22]: nebula-java LICENSE — https://github.com/vesoft-inc/nebula-java/blob/master/LICENSE — accessed 2026-12-10
[^lic23]: nebula-go LICENSE — https://github.com/vesoft-inc/nebula-go/blob/master/LICENSE — accessed 2026-12-10
[^lic24]: Stardog Free licence agreement — https://www.stardog.com/legal/stardog-free/ — accessed 2026-12-10
[^lic25]: Stardog Enterprise Subscription Agreement v1.4 (26 Oct 2026) — https://stardog.com/legal/stardog-enterprise-agreement/ — accessed 2026-12-10
[^lic26]: Stardog Cloud Essentials and Free Subscription Agreement (9 Jul 2024) — https://www.stardog.com/legal/stardog-cloud-essentials-free-subscription-agreement/ — accessed 2026-12-10
[^lic27]: Stardog pricing — https://www.stardog.com/pricing/ — accessed 2026-12-10
[^lic28]: pystardog and stardog.js LICENSE — https://github.com/stardog-union/pystardog/blob/main/LICENSE ; https://github.com/stardog-union/stardog.js/blob/master/LICENSE — accessed 2026-12-10
[^lic29]: GraphDB Free licence agreement (Art. 6.1, 15.3) — https://graphdb.ontotext.com/LICENSE-GraphDB-Free.txt — accessed 2026-12-10
[^lic30]: Ontotext End-User License Agreement (GraphDB) — https://graphdb.ontotext.com/LICENSE-GraphDB.txt — accessed 2026-12-10
[^lic31]: Graphwise GraphDB product page — https://graphwise.ai/components/graphdb/ — accessed 2026-12-10
[^lic32]: RDF4J LICENSE — https://github.com/eclipse-rdf4j/rdf4j/blob/main/LICENSE — accessed 2026-12-10
[^lic33]: graphdb.js LICENSE — https://github.com/Ontotext-AD/graphdb.js/blob/master/LICENSE — accessed 2026-12-10
[^lic34]: FalkorDB licence — https://docs.falkordb.com/references/license.md — accessed 2026-12-10
[^lic35]: FalkorDB pricing — https://www.falkordb.com/pricing/ — accessed 2026-12-10
[^lic36]: falkordb-py LICENSE — https://github.com/FalkorDB/falkordb-py/blob/master/LICENSE — accessed 2026-12-10
[^lic37]: falkordb-ts LICENSE — https://github.com/FalkorDB/falkordb-ts/blob/master/LICENSE — accessed 2026-12-10
[^lic38]: ArcadeDB LICENSE — https://github.com/ArcadeData/arcadedb/blob/main/LICENSE — accessed 2026-12-10
[^lic39]: ArcadeDB home page — https://arcadedb.com/ — accessed 2026-12-10
[^lic40]: JanusGraph LICENSE.txt — https://github.com/JanusGraph/janusgraph/blob/master/LICENSE.txt — accessed 2026-12-10
[^lic41]: Apache TinkerPop LICENSE — https://github.com/apache/tinkerpop/blob/master/LICENSE — accessed 2026-12-10
[^lic42]: AWS Service Terms §1.8 (last updated 4 Dec 2026) — https://aws.amazon.com/service-terms/ — accessed 2026-12-10
[^lic43]: Amazon Neptune pricing — https://aws.amazon.com/neptune/pricing/ — accessed 2026-12-10
[^lic44]: Neptune Gremlin Java clients — https://docs.aws.amazon.com/neptune/latest/userguide/access-graph-gremlin-client.html — accessed 2026-12-10
[^lic45]: Microsoft Product Terms, For Online Services, "Competitive Benchmarking" — https://www.microsoft.com/licensing/terms/product/ForOnlineServices/all — accessed 2026-12-10
[^lic46]: Azure Retail Prices API, Azure Cosmos DB, eastus, Consumption — https://prices.azure.com/api/retail/prices?$filter=serviceName eq 'Azure Cosmos DB' and armRegionName eq 'eastus' and priceType eq 'Consumption' ; pricing page https://azure.microsoft.com/en-us/pricing/details/cosmos-db/standard-provisioned/ — accessed 2026-12-10
[^lic47]: Cosmos DB for Apache Gremlin support (updated 2026-04-27) — https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/support — accessed 2026-12-10
[^lic48]: GPL-3.0 text, §0 and §2 (OSI) — https://opensource.org/license/gpl-3-0 — accessed 2026-12-10
[^lic49]: AGPL-3.0 text, §13 (SPDX) — https://raw.githubusercontent.com/spdx/license-list-data/main/text/AGPL-3.0-only.txt — accessed 2026-12-10
[^lic50]: MongoDB SSPL FAQ — https://www.mongodb.com/legal/licensing/server-side-public-license/faq — accessed 2026-12-10
[^lic51]: SSPL v1 text, §13 — https://www.mongodb.com/legal/licensing/server-side-public-license — accessed 2026-12-10
[^lic52]: OSI, "The SSPL is not an Open Source License" (19 Jan 2021) — https://opensource.org/blog/the-sspl-is-not-an-open-source-license — accessed 2026-12-10
[^lic53]: MariaDB BSL FAQ — https://mariadb.com/bsl-faq-mariadb/ — accessed 2026-12-10
[^lic54]: Business Source License 1.1 — https://mariadb.com/bsl11/ — accessed 2026-12-10
[^lic55]: Apache-2.0 (OSI-approved) — https://opensource.org/license/apache-2-0 — accessed 2026-12-10
[^lic56]: Memgraph client libraries — https://memgraph.com/docs/client-libraries — accessed 2026-12-10
[^sa-5]: Spanner Omni editions overview — https://docs.cloud.google.com/spanner-omni/editions-overview — accessed 2026-12-11
[^sa-6]: Spanner Omni: Install and manage license — https://docs.cloud.google.com/spanner-omni/install-manage-license — accessed 2026-12-11
[^sa-7]: Spanner Omni: Differences from Spanner — https://docs.cloud.google.com/spanner-omni/differences — accessed 2026-12-11
[^sa-9]: Google Cloud Terms of Service — https://cloud.google.com/terms — accessed 2026-12-11
[^sa-10]: Google Cloud Service Specific Terms — https://cloud.google.com/terms/service-terms — accessed 2026-12-11
[^sa-11]: googleapis/java-spanner LICENSE — https://github.com/googleapis/java-spanner/blob/main/LICENSE — accessed 2026-12-11
[^sa-12]: googleapis/python-spanner LICENSE — https://github.com/googleapis/python-spanner/blob/main/LICENSE — accessed 2026-12-11
[^sa-13]: googleapis/nodejs-spanner LICENSE — https://github.com/googleapis/nodejs-spanner/blob/main/LICENSE — accessed 2026-12-11
[^sa-14]: googleapis/google-cloud-go LICENSE — https://github.com/googleapis/google-cloud-go/blob/main/LICENSE — accessed 2026-12-11
[^sa-15]: googleapis/java-spanner-jdbc LICENSE — https://github.com/googleapis/java-spanner-jdbc/blob/main/LICENSE — accessed 2026-12-11
[^sb-1]: Spanner editions overview — https://docs.cloud.google.com/spanner/docs/editions-overview — accessed 2026-12-11 (page last updated 2026-12-09)
[^sb-2]: Set up and query Spanner Graph — https://docs.cloud.google.com/spanner/docs/graph/set-up — accessed 2026-12-11 (page last updated 2026-12-03)
[^sb-3]: Spanner pricing — https://cloud.google.com/spanner/pricing — accessed 2026-12-11 (values from the page's embedded per-region tables)
[^sb-13]: GitHub API latest releases: googleapis/google-cloud-python, google-cloud-go, google-cloud-dotnet, ruby-spanner, google-cloud-php-spanner, google-cloud-cpp, google-cloud-rust, google-cloud-java, java-spanner (archived), nodejs-spanner (archived), go-sql-spanner, langchain-google-spanner-python; GoogleCloudPlatform/pgadapter; cloudspannerecosystem/spanner-graph-notebook — https://api.github.com/repos/googleapis/ — accessed 2026-12-11


### 1.2 Baseline requirements and weighted scoring

#### Purpose and workload profile (assumed baseline)

> **ASSUMPTION — reviewers to confirm.** No workload has been specified for this evaluation. We propose this baseline so that requirements and scores can be tested and challenged.

The target deployment runs an **enterprise operational graph**:

- online applications call it for low-latency traversals of 1–3 hops;
- it also serves periodic analytics such as PageRank, shortest path and community detection;
- it holds **tens of millions to billions of edges** (see the R1/R2 reference sizes in [^req5]);
- the workload is mixed and **read-heavy, with continuous writes** arriving from systems of record through CDC or events [^req1] (§1, §7.1);
- it needs **HA within one region**, **DR across regions**, and **enterprise security** (SSO, RBAC, TLS, audit).

Hosting cloud and query language are open. If they are fixed, they become gates (pass or fail), not scores.

#### Baseline requirements

| ID | Group | Requirement | Measurable acceptance criterion | Priority |
|---|---|---|---|---|
| F1 | Functional / workload | Property-graph model with ACID transactions | Multi-statement read-write transactions; no Gremlin-subset or "no transactions" limits [^req1] (§1) | Must |
| F2 | Functional / workload | Analytics on the same data | PageRank and shortest path available in the deployed edition, or through a supported analytics plug-in or replica | Should |
| P1 | Performance | Online read latency | 1-hop p99 ≤ 10 ms and 3-hop p99 ≤ 50 ms at the target size and concurrency, **with TLS and authentication on** (our runs had neither [^req3]) | Must |
| P2 | Performance | Durable write latency | Single durable (fsync-acknowledged) write p99 ≤ 20 ms; durability mode stated [^req1] (§3.3) | Must |
| P3 | Performance | Throughput and load | Sustains the target deployment's peak read QPS at ≤ 70% CPU; bulk-loads the full graph within the agreed window | Should |
| S1 | Scalability | Data growth | Holds 1B+ edges (R2) without re-platforming: sharding, or a documented scale-up path [^req4] (§1) | Must |
| S2 | Scalability | Read scale-out | Read capacity grows by adding replicas without downtime | Should |
| R1 | Reliability / HA / DR | In-region HA | Automatic failover with RTO ≤ 60 s and RPO = 0 (committed data), shown in a failover drill | Must |
| R2 | Reliability / HA / DR | Cross-region DR | RPO ≤ 15 min, RTO ≤ 4 h; online backup with point-in-time restore tested quarterly | Must |
| SEC1 | Security | Identity and access | SSO (OIDC/SAML) or LDAP; RBAC at least per graph or label; service identities with rotatable credentials [^req3] | Must |
| SEC2 | Security | Encryption and audit | TLS for client and intra-cluster traffic; encryption at rest (native or volume); audit log of security events [^req3] | Must |
| O1 | Operations | Deploy and observe | Official Kubernetes operator or Helm chart, or a managed service; Prometheus-compatible metrics; rolling upgrades [^req4] (§2–3) | Should |
| L1 | Licensing / legal | Licence fit | No unresolved copyleft or SSPL obligations for the intended use; contract allows internal benchmarking (publication rights preferred) [^req2] | Must |
| C1 | Cost | 3-year TCO | 3-year TCO including staffing within budget at R1 and R2; list price or written quote available [^req5] | Must |
| E1 | Ecosystem | Skills and integration | Standard query language (Cypher/GQL or Gremlin), Kafka/CDC connectors, and drivers for the organisation's languages; skills hireable | Should |

#### Weighted scoring method

> **PROPOSED BASELINE — reviewers to confirm the weights.**

| Criterion | Weight | Fed by | Main requirement IDs |
|---|---:|---|---|
| Licensing fit (obligations, benchmark rights, lock-in) | 15 | Desk research [^req2] | L1 |
| Security | 15 | Desk research [^req3] | SEC1, SEC2 |
| HA / DR | 15 | Desk research [^req1] (§5, §6.1)[^req4] | R1, R2 |
| Scalability | 15 | Desk research [^req4] (§1) | S1, S2 |
| Measured performance | 15 | **Our measurements** (single-node, Community, no TLS) [^req1] (§1, §3.5); unmeasured products are scored from desk research and capped at 2 | P1–P3 |
| Operability | 10 | Desk research plus our deployment experience [^req4] (§2–3) | O1 |
| Ecosystem / skills | 5 | Desk research [^req1] (§5, §6) | E1, F2 |
| TCO / price transparency | 10 | Illustrative TCO [^req5] | C1 |
| **Total** | **100** | | |

**Scale (0–5):**

| Score | Meaning |
|---:|---|
| 0 | Absent or disqualifying |
| 1 | Major gaps; fails a Must |
| 2 | Partial; Must met only with significant workarounds, or evidence is weak |
| 3 | Meets the Musts with notable caveats |
| 4 | Meets Musts and most Shoulds |
| 5 | Best in class among the candidates, with documented or measured evidence |

**How scores are applied:**

- **Edition.** Each product is scored on the edition the organisation would run in production: Enterprise or managed where one exists.
- **Performance proxy.** Measured performance comes from the Community edition we tested, and is used as a proxy for the production edition.
- **Weighted total.** Weighted total = Σ(score × weight) / 5.
- **Low confidence.** Where evidence is missing, the score is conservative and marked "(lc)".

#### Scores

| Product (scored edition) | Lic 15 | Sec 15 | HA/DR 15 | Scale 15 | Perf 15 | Ops 10 | Eco 5 | TCO 10 | **Total** |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Google Cloud Spanner Graph (managed, Enterprise / Enterprise Plus; desk only) | 3 | 4 | 5 | 5 | 2 (lc) | 5 | 3 | 4 (lc) | **78** |
| Amazon Neptune (managed) | 3 | 4 | 5 | 3 | 2 (lc) | 5 | 3 | 4 | **72** |
| Neo4j Enterprise / Aura | 3 | 4 | 4 | 3 | 4 | 4 | 5 | 2 | **71** |
| NebulaGraph (Enterprise; OSS core) | 3 | 3 (lc) | 3 (lc) | 4 (lc) | 3 | 3 | 2 | 3 | **62** |
| ArcadeDB (Apache-2.0) | 5 | 2 (lc) | 3 (lc) | 2 | 4 | 2 (lc) | 2 | 4 | **62** |
| TigerGraph Enterprise (desk only) | 1 | 4 | 4 | 5 | 2 (lc) | 3 | 2 (lc) | 2 | **60** |
| Memgraph Enterprise | 2 | 4 | 3 (lc) | 2 | 4 | 3 | 3 | 2 (lc) | **58** |
| JanusGraph (Apache-2.0) | 5 | 1 | 3 (lc) | 5 | 1 | 1 | 3 | 3 | **56** |
| Cosmos DB for Apache Gremlin | 3 | 2 | 4 (lc) | 3 | 1 (lc) | 4 | 1 | 3 (lc) | **54** |
| FalkorDB (SSPL/AGPL; Cloud) | 2 | 2 | 2 (lc) | 2 | 4 | 3 | 3 | 3 (lc) | **51** |
| ehgraph 0.1.0 | 5 | 1 | 0 | 1 | 3 | 2 | 1 | 3 (lc) | **41** |

**Rationale** (L = licence, S = security, H = HA/DR, Sc = scale, P = performance, O = operations, E = ecosystem, T = TCO):

- **Spanner Graph (managed).** Scored on the managed Enterprise / Enterprise Plus edition, following the edition rule above; Spanner Omni is assessed separately below and not ranked.
  - L3: pay-as-you-go with published prices; SST §7 allows benchmarking only by the account holder itself, with full replication detail and a reciprocal right for Google [^sa-10]; managed service is Google Cloud only, with Omni as the portability route [^sa-5]. Same score as Neptune.
  - S4: IAM at project, instance and database level [^sa-16]; fine-grained access control (SQL roles, column-level privileges) [^sa-17][^sa-18]; encryption at rest by default, CMEK including Cloud EKM [^sa-19]; Admin Activity and Data Access audit logs [^sa-21]; Google states PQC (hybrid X25519MLKEM768) protects traffic into `*.googleapis.com` [^sa-26]. Not 5: how FGAC applies to property graphs is not documented [^sa-18], and Spanner-specific client mTLS, workload identity and FedRAMP were not verified.
  - H5: regional configuration with 3 read-write replicas in 3 zones at 99.99%; Enterprise Plus dual-region (zero RPO) and multi-region at up to 99.999% [^sa-35][^sb-1]; external consistency via TrueTime [^sa-34]; backups retained up to 1 year and copyable across regions, PITR up to 7 days [^sa-39][^sa-40]. The SLA page itself could not be read; percentages come from the editions and instance-configuration docs.
  - Sc5: automatic, load-based splitting gives write scale-out without user sharding [^sa-33]; 10 TiB per node, no single database maximum published [^sa-36]; managed autoscaler on Enterprise editions [^sa-38]. Graph query limits apply (100 joins per graph query, quantified-path depth 100) [^sa-37].
  - P2 (lc): not measured; capped as for every unmeasured product.
  - O5: fully managed ("deployment, patching, backups, and maintenance"), updates without downtime [^sb-7].
  - E3: ISO GQL with SQL interoperability [^sb-8]; no openCypher or Gremlin (an openCypher mapping reference only) [^sb-8]; graph not available in the PostgreSQL dialect [^sb-2]; graph algorithms still Preview [^sb-4].
  - T4 (lc): published list prices; illustrative R1 $161k and R2 $476k over 3 years on Enterprise regional (§1.7), but the node counts behind those figures are assumptions, not sourced sizing (A12).
  - Arithmetic: (3×15 + 4×15 + 5×15 + 5×15 + 2×15 + 5×10 + 3×5 + 4×10) / 5 = (45 + 60 + 75 + 75 + 30 + 50 + 15 + 40) / 5 = 390 / 5 = **78**.
  - **Desk-only lead.** The score rests on documentation, not measurement. With Sc4 instead of Sc5 it would be 75, still first. Hosting is a gate: managed Spanner requires Google Cloud.
- **Spanner Omni (indicative, not ranked).** L2 (lc): Commercial terms are contract-only and benchmark terms undocumented [^sa-5][^sa-10]. S3: TLS 1.3 and server-to-server mTLS are mandatory, but there is no built-in encryption at rest, a separate role system without custom roles, and a default `admin`/`admin` user [^sa-7][^sa-29]. H3 (lc): "Spanner Omni doesn't have an SLA" [^sa-7]. Sc4 (lc): same engine [^sb-7], minus geo-partitioning, tiered storage and scale-up graph algorithms [^sa-7]. P2 (lc). O3: self-managed, Helm chart only [^sa-1]. E3. T2: by quote [^sa-5]. Indicative total (30 + 45 + 45 + 60 + 30 + 30 + 15 + 20) / 5 = **55**.
- **Neptune.**
  - L3: pay-as-you-go; benchmarking allowed if disclosed; AWS-only lock-in [^req2].
  - S4: IAM/SigV4, TLS required, KMS; no property-level access control [^req3].
  - H5: 99.99% Multi-AZ SLA, Global Database RPO/RTO [^req1] (§6.1).
  - Sc3: single writer, 15 replicas, 128 TiB [^req4] (§1).
  - P2 (lc): not measured.
  - O5: fully managed [^req4] (§3).
  - E3: three query languages, AWS only [^req1] (§6.1).
  - T4: published prices; R1 $273k, R2 $1.02M over 3 years [^req5].
- **Neo4j EE.**
  - L3: by quote; no benchmark clause in the Software Agreement, but the trial bars publication [^req2].
  - S4: LDAP, OIDC, property-level RBAC, intra-cluster TLS; no native at-rest encryption [^req3].
  - H4: clustering and online backup in EE; Aura Business Critical 99.95% [^req4][^req5].
  - Sc3: no write sharding; composite databases are EE only [^req4] (§1).
  - P4: lowest shortest path at M on amd64 (0.57 ms; ArcadeDB 0.63 ms) and second-lowest 3-hop (1.19 ms; FalkorDB 0.96 ms) with durable writes (0.80 ms) [^req1] (§1; revision 6 rerun, §3.5).
  - O4: Helm; Aura on three clouds [^req4] (§2).
  - E5: GDS, CDC/Kafka, GQL [^req1] (§6.1).
  - T2: EE by quote; Aura Business Critical R1 $1.41M [^req5].
- **NebulaGraph.**
  - L3: Apache-2.0 core frozen at 3.8.0; new features ship in closed EE [^req1] (§1)[^req2].
  - S3 (lc): EE adds property-level permissions, LDAP and audit; no at-rest encryption documented (data-security docs cover SSL only) [^vg6-32]; OSS has auth off by default [^req3].
  - H3 (lc): Raft replicas; DR not evidenced [^req4] (§1).
  - Sc4 (lc): distributed partitions; `BALANCE DATA` is EE [^req4] (§1).
  - P3: fastest load (200k elements/s), but 3-hop 5.45 ms and 15.2k ops/s [^req1] (§1; revision 6 rerun, §3.5).
  - O3: operator; backup and restore in Community [^req4] (§3).
  - E2: no audited benchmarks; OSS line stalled [^req1] (§6.1).
  - T3: $0 OSS (R2 $960k); EE by quote [^req5].
- **ArcadeDB.**
  - L5: Apache-2.0, no enterprise edition [^req2].
  - S2 (lc): root password enforced, type-level permissions; SSL off by default; no LDAP or audit logging documented [^req3][^vg6-27].
  - H3 (lc): free Raft HA; Raft via Apache Ratis, majority write quorum by default [^req4][^vg6-28] (§1).
  - Sc2: full copy per node, no sharding [^req1] (§6.1).
  - P4: shortest path 0.63 ms (second to Neo4j on amd64, lowest on arm64), 133 MiB RSS [^req1] (§1; revision 6 rerun, §3.5).
  - O2 (lc): official Helm chart, non-blocking `BACKUP DATABASE` plus a backup scheduler, Prometheus endpoint enabled by default [^req4][^vg6-29][^vg6-30].
  - E2: smaller ecosystem [^req1] (§6.1).
  - T4: $0, with optional $599 per server per month support [^req5].
- **TigerGraph EE.**
  - L1: Community forbids benchmarking; EE forbids publishing results [^req2].
  - S4: LDAP, SAML, OIDC, row policies, TLS 1.3; at-rest encryption not native [^req3].
  - H4: EE replication, cross-region, point-in-time restore [^req1] (§6.1).
  - Sc5: native MPP; audited LDBC BI at SF10000 [^req4] (§1).
  - P2 (lc): not measured by us.
  - O3: operator; Savanna is AWS only [^req4].
  - E2 (lc): little evidence in our files.
  - T2: Savanna R2 $2.55M; EE by quote [^req5].
- **Memgraph EE.**
  - L2: BSL in Community; EE §3.2(v) bars publishing test results [^req2].
  - S4: RBAC/LBAC/PBAC, SSO, audit, cluster TLS [^req3].
  - H3 (lc): EE automatic failover; backup is snapshot-based (CREATE SNAPSHOT, then RECOVER SNAPSHOT from local, S3 or HTTP; in HA, MAIN pushes the restore to REPLICAs) [^req4][^vg6-3].
  - Sc2: in-memory, no sharding [^req4] (§1).
  - P4: among the lowest write and point-read latencies (FalkorDB lower on amd64; Memgraph lowest on arm64), but writes not fsynced, and shortest path 96.6 ms [^req1] (§1; revision 6 rerun, §3.5).
  - O3: HA Helm chart; metrics are EE [^req4] (§3).
  - E3: GraphRAG focus [^req1] (§6.1).
  - T2 (lc): by quote; R2 infrastructure not costed [^req5].
- **JanusGraph.**
  - L5: Apache-2.0 [^req2].
  - S1: no auth by default, no authorizer [^req3].
  - H3 (lc): through the backend; eventual consistency [^req1] (§6.1).
  - Sc5: Cassandra, Scylla or HBase [^req4] (§1).
  - P1: slowest shortest path (2,913 ms) and slowest 3-hop (10.4 ms) at M on amd64, measured on BerkeleyDB; 32-client throughput was 22.8k ops/s in the rerun but 5.6k ops/s in the 2026-12-09 runs with the same image [^req1] (§1; §3.12).
  - O1: two distributed systems; no Prometheus reporter [^req4] (§3).
  - E3: TinkerPop standard.
  - T3: $0 licence; highest staffing [^req5].
- **Cosmos DB Gremlin.**
  - L3: reciprocal benchmark clause; Azure lock-in [^req2].
  - S2: account keys only; Entra data-plane RBAC not supported for Gremlin (only the NoSQL API supports it) [^req3][^vg6-22].
  - H4 (lc): multi-region writes and continuous backup [^req1] (§6.1).
  - Sc3: automatic partitioning, but a graph-unfriendly partition model [^req1] (§6.1).
  - P1 (lc): not measured; 30 s timeout and `repeat()` limited to 32 [^req1] (§1).
  - O4: managed.
  - E1: Microsoft steers new and migrating workloads elsewhere [^req1] (§1).
  - T3 (lc): lowest list price (R1 $105k), but RU adequacy is unproven: Microsoft publishes no per-traversal RU cost and advises measuring request charges [^req5][^vg6-23].
  - **Fails F1** (no transactions).
- **FalkorDB.**
  - L2: SSPL/AGPL needs legal review [^req2].
  - S2: Redis ACLs; `nopass` by default [^req3].
  - H2 (lc): replicas; persistence off by default [^req4].
  - Sc2: a single graph is not sharded [^req4] (§1).
  - P4: best 1-hop (0.097 ms) and 71.2k ops/s; writes not synced [^req1] (§1; revision 6 rerun, §3.5).
  - O3: needs Redis skills [^req4] (§3).
  - E3: GraphRAG SDK [^req1] (§6.1).
  - T3 (lc): Cloud from $350 per 8 GB; not costed at R1/R2 [^req5].
- **ehgraph.**
  - L5: Apache-2.0 [^req2].
  - S1: no TLS; static tokens; unauthenticated metrics [^req3].
  - H0: no replica [^req4] (§1).
  - Sc1: single node; design point about 10^6 elements [^req4] (§2).
  - P3: strong point and 1-hop reads, weak 3-hop, shortest path and writes [^req1] (§1). Kept in revision 6: the rerun measured the fixed Bolt path at size S, but the HTTP results changed little and the Bolt run at size M was OOM-killed (§3.9; Section 0).
  - O2: StatefulSet, playbooks, Prometheus, backup to GCS; own team only [^req4] (§3).
  - E1: pre-1.0, no vendor.
  - T3 (lc): not costed [^req5].
  - **Fails R1/S1.**

**Sensitivity** (weights renormalised to 100):

- **Base order (11 scored products):** Spanner Graph 78, Neptune 72, Neo4j 71, NebulaGraph and ArcadeDB 62, TigerGraph 60, Memgraph 58, JanusGraph 56, Cosmos DB 54, FalkorDB 51, ehgraph 41. Stardog and GraphDB are profiled but not scored.
- **Licensing weight doubled.** Spanner Graph 75.7, Neptune 70.4, Neo4j 69.6, ArcadeDB 67.0, NebulaGraph and JanusGraph 61.7, Memgraph 55.7, TigerGraph and Cosmos DB 54.8, FalkorDB 49.6, ehgraph 48.7.
  - Apache-2.0 products rise; ArcadeDB moves from joint fourth to sole fourth, 2.6 points behind Neo4j.
  - TigerGraph falls from sixth to joint eighth.
  - Spanner: (390 + 3×15) / 5 × 100/115 = 87 × 0.8696 = 75.7.
- **Performance weight doubled.** Spanner Graph 73.0, Neo4j 72.2, Neptune 67.8, ArcadeDB 64.3, NebulaGraph 61.7, Memgraph 60.9, TigerGraph 57.4, FalkorDB 54.8, JanusGraph 51.3, Cosmos DB 49.6, ehgraph 43.5.
  - Neo4j moves to second, 0.8 points behind Spanner Graph: a tie.
  - JanusGraph drops from eighth to ninth.
  - Spanner: (390 + 2×15) / 5 × 100/115 = 84 × 0.8696 = 73.0.
- **Stable in all three:** the top three (Spanner Graph, Neptune, Neo4j) and the bottom place (ehgraph). Spanner Graph leads each time, but its margin is 6 points in the base case and under 1 point when performance is doubled, and its performance score is a desk-only cap. Gaps under about 5 points should be treated as ties.
- **Gates come before scores.** If the target deployment is not on AWS, Neptune is out. If it is not on Google Cloud, managed Spanner is out and only Spanner Omni (indicative 55, no SLA [^sa-7]) remains from that family. If F1 is a Must, Cosmos DB Gremlin is out.

**Relation to the initial shortlist ranking ("v2"/"now").** The initial shortlist ranking puts TigerGraph (78) and NebulaGraph (75) first and Neptune tenth (47) [^req1] (§2.1). It did not include Spanner Graph. Its method was not shared, and we do not infer one.

Our baseline differs from it because of three things:

- licensing and benchmark rights carry weight here;
- unmeasured products are capped on performance;
- HA/DR guarantees are credited for managed services.

This lowers TigerGraph and raises Neptune and ArcadeDB, consistent with the commentary in [^req1] (§6.1). If the initial shortlist ranking mainly weights very-large-scale analytics, its order is defensible for that workload [^req1] (§6.1). The two rankings answer different questions until the workload and weights above are confirmed.

#### Sources for 1.2

[^req1]: report-v1.md (this directory; sections as cited: §1 Executive summary, §2.1 Candidates, §3.3 Durability, §3.5 Per-workload results, §5 Profiles, §6.1 Reference ranking commentary, §7.1 Reference architecture) — accessed 2026-12-10
[^req2]: sec-license.md (this directory), licence and benchmark-clause table and notes — accessed 2026-12-10
[^req3]: sec-security.md (this directory), main table, Community/free gaps, benchmark auth/TLS state — accessed 2026-12-10
[^req4]: sec-scale-runtime-ops.md (this directory), §1 Scaling, §2 Runtime, §3 Operations — accessed 2026-12-10
[^req5]: sec-tco.md (this directory), R1/R2 reference deployments and 3-year TCO tables — accessed 2026-12-10
[^sa-1]: Spanner Omni overview — https://docs.cloud.google.com/spanner-omni/overview — accessed 2026-12-11
[^sa-16]: Spanner IAM roles and permissions — https://docs.cloud.google.com/spanner/docs/iam — accessed 2026-12-11
[^sa-17]: About fine-grained access control (Spanner) — https://docs.cloud.google.com/spanner/docs/fgac-about — accessed 2026-12-11
[^sa-18]: Fine-grained access control privileges (Spanner) — https://docs.cloud.google.com/spanner/docs/fgac-privileges — accessed 2026-12-11
[^sa-19]: Customer-managed encryption keys (CMEK) for Spanner — https://docs.cloud.google.com/spanner/docs/cmek — accessed 2026-12-11
[^sa-21]: Spanner audit logging — https://docs.cloud.google.com/spanner/docs/audit-logging — accessed 2026-12-11
[^sa-26]: Moving to post-quantum cryptography: How enterprises can prepare now (Google Cloud blog, 2026-12-03) — https://cloud.google.com/blog/products/identity-security/moving-to-post-quantum-cryptography-how-enterprises-can-prepare-now — accessed 2026-12-11
[^sa-29]: Spanner Omni authentication — https://docs.cloud.google.com/spanner-omni/authentication — accessed 2026-12-11
[^sa-33]: Spanner schema and data model (splits) — https://docs.cloud.google.com/spanner/docs/schema-and-data-model — accessed 2026-12-11
[^sa-34]: Spanner: TrueTime and external consistency — https://docs.cloud.google.com/spanner/docs/true-time-external-consistency — accessed 2026-12-11
[^sa-35]: Spanner instance configurations — https://docs.cloud.google.com/spanner/docs/instance-configurations — accessed 2026-12-11
[^sa-36]: Spanner compute capacity — https://docs.cloud.google.com/spanner/docs/compute-capacity — accessed 2026-12-11
[^sa-37]: Spanner quotas and limits — https://docs.cloud.google.com/spanner/quotas — accessed 2026-12-11
[^sa-38]: Spanner managed autoscaler — https://docs.cloud.google.com/spanner/docs/managed-autoscaler — accessed 2026-12-11
[^sa-39]: Spanner backups overview — https://docs.cloud.google.com/spanner/docs/backup — accessed 2026-12-11
[^sa-40]: Spanner point-in-time recovery — https://docs.cloud.google.com/spanner/docs/pitr — accessed 2026-12-11
[^sb-4]: Spanner Graph algorithms overview — https://docs.cloud.google.com/spanner/docs/graph/graph-algorithms-overview — accessed 2026-12-11 (page last updated 2026-12-03)
[^sb-7]: Differences between Spanner and Spanner Omni — https://docs.cloud.google.com/spanner-omni/differences — accessed 2026-12-11
[^sb-8]: Spanner Graph overview (Spanner Omni) — https://docs.cloud.google.com/spanner-omni/spanner-graph-overview — accessed 2026-12-11 (page last updated 2026-12-03)


### 1.3 Security comparison

"n/a" means the item does not apply, for example compliance certificates for a product with no managed offering. "not verified" means we could not confirm it from a current primary source (no current vendor or platform statement found). "Not documented" means we checked the vendor's official docs (cited) on 2026-12-11 and they make no statement either way.

#### Main table

| Product / edition | User authentication (native · LDAP · OIDC/SAML SSO · Kerberos) | Machine-to-machine auth (mTLS · workload identity · API tokens/rotation) | Authorization granularity | Encryption in transit (client · intra-cluster) | Encryption at rest | Audit logging | Post-quantum (PQC) TLS | Compliance certs (managed offering) |
|---|---|---|---|---|---|---|---|---|
| **Neo4j Community** (self-managed; what we benchmarked) | Native users only. "A limited set of user management functions" [^sec1]. No LDAP, SSO or Kerberos (all three are documented as Enterprise) [^sec4][^sec5] | Client certs: the SSL framework supports `client_auth=REQUIRE` (mutual auth) [^sec6]; its edition is not stated. API tokens: none documented; token login only via OIDC SSO (Enterprise) [^vg2-1] | **None.** "In Neo4j Community Edition there are no roles, but all users have implied administrator privileges" [^sec2] | Bolt/HTTPS TLS through the SSL framework. Bolt encryption is **off by default** [^sec6]. No cluster in Community | Not native. The checklist says "Use volume encryption (e.g., Bitlocker)" [^sec10] | `security.log` is Enterprise only [^sec9][^vg2-2]; no security log documented for Community | See the Neo4j Enterprise row; the SSL framework docs do not state the edition for PQC [^sec6] | n/a |
| **Neo4j Enterprise** | Native, LDAP/AD [^sec4], OIDC SSO [^sec5], Kerberos via the Kerberos Add-on [^sec1] (add-on; licensing terms not published in the docs [^vg2-3]). SAML: not documented, SSO is OIDC only [^vg2-3] | mTLS (`client_auth=REQUIRE`) [^sec6]. No native API tokens or workload identity documented; token login only via OIDC JWT [^vg2-1] | RBAC with fine-grained privileges down to property level (`READ {property}`) [^sec3] | TLS for Bolt, HTTPS, intra-cluster (ports 6000/7000/7688) and backup [^sec6] | Not native; volume encryption recommended [^sec10] | `security.log` (Enterprise), which records security events [^sec9] | **Yes, Bolt only.** X25519MLKEM768 with the OpenSSL provider and OpenSSL ≥ 3.5, since 2026.05 [^sec7][^sec8]. HTTP is not supported yet, "pending backporting … to the LTS versions of the JVM" [^sec6] | n/a (see Aura) |
| **Neo4j Aura** (managed) | Native; OIDC SSO on Business Critical and Virtual Dedicated Cloud only (not Free/Professional) [^vg2-5][^vg2-6]. SAML not documented | Aura API: OAuth2 client credentials, bearer tokens expire after 3600 s (management API) [^vg2-7]. DB workload identity not documented | RBAC and fine-grained access on Business Critical and Virtual Dedicated Cloud only [^vg2-5] | "Aura always requires encrypted connections" [^sec11] | AES-256 through the cloud provider; customer-managed keys supported [^sec11] (Virtual Dedicated Cloud tier only [^vg2-5]) | Trust Center lists "Audit Logging" [^sec12]; security and query log forwarding on Business Critical and Virtual Dedicated Cloud only [^vg2-5] | No PQC documented for Aura; endpoints list TLS 1.2 and 1.3 only [^vg2-8] | SOC 2 Type 2, ISO/IEC 27001:2022, HIPAA (listed) [^sec12]. FedRAMP: not listed on the Trust Center as of Dec 2026 (TX-RAMP is listed) [^sec12] |
| **Memgraph Community** (benchmarked) | Native users and passwords ("supported within the Community version") [^sec14]. LDAP and SSO are Enterprise [^sec16][^sec17] | No Bolt client-cert (mTLS) option; Bolt flags are server cert/key only [^sec18][^vg2-20]. API tokens and workload identity: none documented | **No RBAC.** Roles need Enterprise [^sec15][^sec16]. A user created without a password can log in "using any password" [^sec14] | Bolt TLS (`--bolt-cert-file`/`--bolt-key-file`); no edition restriction stated [^sec18] | Not native; docs recommend disk encryption (LUKS) [^vg2-21] | No; the audit log is Enterprise [^sec19] | No PQC documented as of Dec 2026 | n/a |
| **Memgraph Enterprise / Cloud** | Native, LDAP, SSO (OIDC, SAML) through auth modules [^sec16][^sec17]. Kerberos via built-in `kerberos.py` auth module (GSSAPI) [^vg2-22] | Intra-cluster mTLS (HA) [^vg2-23]. No Bolt client certs, API tokens or workload identity documented [^sec18] | RBAC, label-based (LBAC) and property-based (PBAC) access control [^sec16] | Bolt TLS. Intra-cluster TLS (`--cluster-cert-file`, `--cluster-ca-file`) [^sec18]. Cloud: "All connections use SSL" (self-signed certificate) [^sec20] | Not native; disk encryption (LUKS) recommended [^vg2-21] | Query audit log (`--audit-enabled`) [^sec19] | No PQC documented as of Dec 2026 | No certifications published (no trust or compliance page found) [^vg2-24] |
| **NebulaGraph 3.8 (open source)** (benchmarked) | Native only. **Authentication is disabled by default**: root plus any password is accepted until `--enable_authorize=true` [^sec21]. LDAP is Enterprise [^sec23] | mTLS: the NebulaGraph Operator lists mTLS [^sec28]. Engine-level: `ca_path`/`cert_path`/`key_path` (server certificates); two-way certificates documented for Console (client side) only [^sec24][^vg2-25]. Client-certificate enforcement by graphd is not documented on the 3.8.0 SSL page [^eb-26] | Built-in roles per graph space (GOD, ADMIN, DBA, USER, GUEST). "Does not support custom roles" [^sec22] | SSL client↔graphd and between graph/meta/storage. `enable_ssl` defaults to false [^sec24] | Not native; none documented in the 3.8 docs | No; the audit log is Enterprise [^sec23][^sec25] | No PQC documented as of Dec 2026 | n/a |
| **NebulaGraph Enterprise 5.x** | LDAP and RBAC [^sec25]. The pricing page lists SAML 2.0 and OIDC [^sec27] (Enterprise only; not Open source or Cloud [^sec27]). Kerberos: not documented for the engine | API tokens and mTLS not documented (pricing lists REST API only) [^sec27] | Fine-grained "down to the property level" [^sec26] | TLS (as open source) [^sec24][^sec27] | Not documented; pricing lists only transmission encryption [^sec27] | Audit log [^sec25] | No PQC documented as of Dec 2026 | No certifications published on pricing page or site [^sec27] |
| **TigerGraph Community** (not benchmarked; licence) | Password only. "LDAP and SSO": No [^sec29]. Auth is **off by default**; default superuser `tigergraph`/`tigergraph` [^sec30][^sec31] | REST tokens via `/requesttoken` [^sec31] | "Built-in roles only" [^sec29] | **No TLS**: "Data in-transit encryption (TLS) is not available" [^sec34] | Listed as "Encryption at rest" [^sec29]. Done at disk or kernel level, "invisible to TigerGraph" [^sec36] | Audit log exists, disabled by default [^sec37] (edition not stated) | No (no TLS) | n/a |
| **TigerGraph Enterprise / Savanna** | Password, LDAP [^sec32], SAML 2.0 SSO [^sec34], OIDC [^sec33]. Kerberos (SPNEGO) SSO for GraphStudio and Admin Portal from 4.3.0 [^vg2-10] | REST bearer tokens via `/requesttoken` [^sec31]; default lifetime 1 month (JWT `/gsql/v1/tokens`: one week); no rotation feature documented, revocation via `DELETE` [^vg2-11][^vg2-12]. LDAP client certs not supported [^sec32]. NGINX mTLS from 4.3.0 (still RC at time of writing); not supported by pyTigerGraph [^eb-44][^eb-30] | RBAC with object privileges and **vertex-level row policies** (not edges) [^sec30][^sec39] | TLS 1.2/1.3. TLS 1.3 is the default for client and internal cluster traffic [^sec35] | Disk, kernel or FUSE encryption, not native [^sec36]. Compliance page: "AES 256 Encryption at Rest" [^sec38] | `System.Audit.Enable` (off by default) [^sec37] | **Yes (client-facing).** TLS 1.3 X25519MLKEM768 from 4.2.3. Not for intra-cluster, LDAP/SSO, Kafka or Java clients [^sec35] | Savanna: SOC 2 Type 2. DB: PCI-DSS [^sec29][^sec34]. ISO 27001 [^sec38]. HIPAA and FedRAMP: not listed on the compliance page [^sec38] |
| **FalkorDB (SSPL/OSS)** (benchmarked) | Redis/Valkey `AUTH` and ACL users [^sec40][^sec45]. Default Redis user `on nopass` [^sec45]. Auth only with `--requirepass` [^sec41]. No LDAP, SSO or Kerberos documented; Enterprise docs list password auth only [^vg2-13] | Redis TLS is mutual by default (`tls-auth-clients`) when built with TLS [^sec46]. Official image (based on `redis`) enables TLS only with `TLS=1` (default 0), self-generated certs and `--tls-auth-clients no` [^vg2-14] | Command ACL plus per-graph read/write key patterns (`%R~`, `%W~`; `GRAPH.RO_QUERY`) [^sec40]. No property level | Redis `tls-port`, `tls-replication`, `tls-cluster` [^sec46] (image: `TLS=1` enables client TLS [^vg2-14]) | Not native; none documented [^vg2-13] | `ACL LOG` only (auth attempts and rule changes) [^sec40] | No PQC documented [^vg2-13]. Redis documents `tls-groups` but no PQC [^sec46] | n/a |
| **FalkorDB Cloud** | Not documented; no SSO stated on plans, Trust Center or enterprise security pages [^sec42][^vg2-13] | mTLS and API tokens not documented [^vg2-13] | "Graph Access Control" on all tiers [^sec42] | TLS on Startup tier and above; not on Free. VPC on Enterprise [^sec42] | Encrypted at rest; keys in the cloud KMS, "rotated annually" [^sec44] | Trust Center lists "Audit Logging" [^sec44] | No PQC documented [^sec44][^vg2-13] | SOC 2 Type II [^sec43][^sec44]. HIPAA (listed) [^sec44]. ISO 27001 and FedRAMP: not listed on the Trust Center [^sec44] |
| **ArcadeDB** (single Apache-2.0 edition; "no separate enterprise edition" [^sec52]) (benchmarked) | Native users. **Root password required** at first start (PBKDF2-hashed) [^sec48][^sec49]. No LDAP, SSO or Kerberos settings in the server configuration [^vg2-15] | HA shared cluster token (`arcadedb.ha.clusterToken`, default derived from cluster name and root password) and optional Raft TLS (`ha.tls.enabled`), mutual by default (`ha.tls.mutualAuth` defaults to `true`) [^vg2-15][^vg2-16][^ec-7] | Users and groups per database, permissions down to **type level** (create/read/update/delete records) [^sec50]. Property level: not found | SSL disabled by default ("Consider enabling") [^sec49]. HA peer transfers encrypted when `arcadedb.ssl.enabled=true` [^sec51] | No built-in encryption at rest documented [^vg2-15] | No audit log documented [^vg2-15] | No PQC documented (JVM: see note) | n/a (support subscriptions only [^sec52]) |
| **JanusGraph** (Gremlin Server, Apache 2.0) (benchmarked) | **No auth by default** ("allow all requests") [^sec54]. `JanusGraphSimpleAuthenticator` (HTTP basic/SASL) [^sec53]. Kerberos through TinkerPop [^sec54]. No LDAP or SSO authenticator is shipped; the docs list only simple/SASL-HMAC (JanusGraph) and Simple/Kerberos (TinkerPop) [^sec53][^sec54] | Client certs: `ssl.needClientAuth=REQUIRE` [^sec54]. HMAC session tokens, 1 h expiry by default [^sec53] | **None built in.** "Gremlin Server is not shipped with `Authorizer` implementations" [^sec54] | `ssl.enabled` defaults to false [^sec54]. Client-to-backend TLS is configurable, e.g. `storage.cql.ssl.enabled` [^vg3-9]. No JanusGraph internode encryption documented (storage-backend concern) | None built in; not covered in the JanusGraph docs (storage-backend concern) | `enableAuditLog` (default false) logs the user, address and query [^sec54] | No PQC statement documented; tested on Java 11, 17, 21 and 25 [^vg3-5] (JVM: see note) | n/a |
| **Stardog** (Free / Enterprise / Cloud) (not benchmarked) | Native (default `admin`/`admin`, "minimal and insecure") [^sec77], LDAP [^sec78], Kerberos [^sec79], OAuth 2.0 JWT (Entra ID, Okta) [^sec80]. **Free: no LDAP** [^sec85] | JWT bearer tokens [^sec80]. mTLS: not in current docs (a client-certificate option appears only in the 4.0 release notes) [^vg3-13] | RBAC [^sec77]. Named-graph security (off by default) [^sec81]. Property-level masking (off by default, "not production-ready") [^sec82] | Client TLS (`--enable-ssl`/`--require-ssl`) [^sec83]. Cluster TLS: "SSL for intra-cluster communication" since 7.3.1 (release notes only) [^vg3-13] | **None:** "Remove encryption at rest support" in 11.0.0; use disk encryption [^vg3-13] | Audit log, off by default (`logging.audit.enabled`); edition not stated [^vg3-14] | None documented; Java 21 since 12.0.0 [^vg3-13] (JVM: see note) | Cloud: SOC 2 **Type I** report [^sec84]. Trust center also lists SOC 2 Type 2 [^vg3-15]. ISO 27001 and HIPAA are not listed [^sec84][^vg3-15] |
| **GraphDB Free** (not benchmarked) | **Security off by default**; `admin`/`root` [^sec86]. Basic and GDB token auth [^sec87]. LDAP, OpenID/OAuth and Kerberos are **Enterprise only** [^sec88] | GDB tokens [^sec87]. X.509 client certs: Enterprise only [^sec88] | Per-repository read/write roles (ROLE_USER etc.) [^sec87]. FGAC: Enterprise [^sec88][^sec89] | HTTPS for client and cluster [^sec90] | Native AES-256-GCM per repository DEK [^sec90] (edition not stated) | Audit trail via `graphdb.audit.role` [^sec91] (edition not stated) | None documented; GraphDB 11 requires JDK 21 and "does not officially support Java versions above 21" [^vg3-1], so JDK 27 hybrid ML-KEM is not on a supported stack | n/a |
| **GraphDB Enterprise** | Local, LDAP, OpenID Connect/OAuth, Kerberos [^sec87][^sec88] | X.509 client certificates [^sec88]; GDB tokens [^sec87] | Hierarchical RBAC plus statement-level FGAC (subject/predicate/object/context). Default policy is allow; admins bypass [^sec89] | HTTPS for client and cluster [^sec90] | Native AES-256-GCM, chosen at repository creation [^sec90] | Audit trail [^sec91] | None documented; supported JDK is 21 only [^vg3-1] | Graphwise: SOC 2 Type 2, ISO/IEC 27001:2022 (scope not stated) [^sec92]. HIPAA: not listed on the trust center [^vg3-2] |
| **Amazon Neptune** (managed) | No native DB users found. IAM SigV4 when IAM DB auth is enabled; federation via IAM Identity Center [^sec56] | IAM roles (workload identity), SigV4 [^sec56]. mTLS: not documented (Neptune provides server certificates only; client auth is SigV4) [^vg3-3] | IAM actions `ReadDataViaQuery`, `WriteDataViaQuery`, `DeleteDataViaQuery` on the database resource [^sec57][^sec58]. No property level found | **TLS required** (HTTPS only), TLS ≥ 1.2, TLS 1.3 from engine 1.3.2.0 [^sec59] | KMS; you can supply your own key (default `aws/rds`). Fixed at creation [^sec60] | `neptune_enable_audit_log` (IAM ARN, payload) [^sec61] | **None documented.** AWS names hybrid ML-KEM for CloudFront, IAM, KMS, S3, ACM and Secrets Manager endpoints, not Neptune [^sec66]. Neptune's TLS page lists only classical ECDHE suites [^vg3-3] | SOC [^sec62], ISO 27001 [^sec63], HIPAA-eligible [^sec64], FedRAMP Moderate and High (GovCloud) [^sec65] |
| **Azure Cosmos DB for Apache Gremlin** (managed) | Account key used as password (username `/dbs/<db>/colls/<graph>`) [^sec68]. No per-user identities. Entra data-plane RBAC is documented for NoSQL only [^sec70]; **not supported for Gremlin** (only the NoSQL API supports data-plane RBAC [^vg6-22]) | Primary/secondary key rotation [^sec69]. Managed identities recommended [^sec67]. Disabling keys (`disableLocalAuth`) is documented for NoSQL only [^sec70] | Account-level keys. No property level | Minimum TLS 1.2. TLS 1.3 enabled since 31 March 2025 [^sec73] | AES-256 always on; customer-managed keys at account creation [^sec71][^sec72] | Resource (data-plane) logs to Log Analytics [^sec74] in the `GremlinRequests` category (`CDBGremlinRequests` table) [^vg3-6] | None documented for Cosmos DB. Microsoft targets early quantum-safe adoption by 2029 and completion by 2033 [^vg3-7] | FedRAMP High (Cosmos DB) [^sec75]. SOC 2, ISO 27001 and HIPAA BAA: the Learn pages do not list per-service scope. It is in Appendices A and B of the Azure Compliance Offerings PDF on the Service Trust Portal [^sec76][^vg3-8] |
| **Google Cloud Spanner Graph — managed** (Enterprise / Enterprise Plus; not benchmarked) | Google Cloud IAM principals; roles grantable "at the project, Spanner instance, and Spanner database levels"; backups have their own IAM policies [^sa-16]. No native database passwords, LDAP or Kerberos documented for managed Spanner | Clients use standard Google Cloud credentials (not verified on a Spanner page). Spanner-specific workload identity and client mTLS: not documented in the Spanner pages reviewed. VPC Service Controls listed as GA (summarised page; verbatim check pending) [^sa-22]. Private Service Connect for Google APIs exists; a Spanner-specific PSC page was not found [^sa-23] | IAM predefined roles (`databaseReader`, `databaseUser`, `fineGrainedAccessUser`, …) plus `roles/spanner.graphIntelligenceUser` for graph algorithms [^sa-16]. Fine-grained access control: SQL `CREATE ROLE` / `GRANT`, up to 100 roles per database, privileges on tables, **columns**, views and change streams [^sa-17][^sa-18]. **FGAC for property graphs or graph queries: not documented** [^sa-18] | Google "automatically manages and enforces TLS" [^sb-7]; client requests to Google Cloud services are TLS-protected and GFE-to-service traffic "is authenticated and encrypted" [^sa-20]. Intra-cluster: Google-internal ALTS [^sa-20] | On by default; CMEK through Cloud KMS, including Cloud EKM with Key Access Justification; must be chosen at database creation [^sa-19] | Admin Activity (`CreateDatabase`, `UpdateDatabaseDdl`, `SetIamPolicy`) and Data Access (`ExecuteSql`, `Read`, `Commit`) logs [^sa-21] | **Yes, at the Google API front end (not Spanner-specific).** Google states it protects data in transit with PQC "into cloud services (`google.com`, `*.googleapis.com`…)" and recommends hybrid `X25519MLKEM768`; Spanner clients connect to `spanner.googleapis.com`. Start date not documented; no Spanner-specific PQC statement [^sa-26]. ALTS uses a hybrid ML-KEM key exchange internally [^sa-20] | HIPAA (covered-services list) [^sa-24]. ISO 27001/27017/27018, SOC 1/2/3 and PCI DSS scope is published, but the Spanner row could not be extracted [^sa-25]. FedRAMP: not retrieved |
| **Google Cloud Spanner Graph — Spanner Omni** (self-managed; not benchmarked) | Password via the OPAQUE protocol (requires TLS) or client certificates signed by the deployment CA; access tokens expire after 60 minutes [^sa-29]. Default `admin`/`admin` user to be changed immediately [^sa-29]. No LDAP, SSO or Kerberos documented | Client certificates (mTLS) [^sa-29]; server-to-server mTLS is mandatory [^sa-7] | Internal "IAM-like role system … separate from IAM"; **custom roles not supported** [^sa-29] | "You must configure TLS 1.3 for client-server connections and mutual TLS (mTLS) for server-server connections" [^sa-7]; included in the Developer edition [^sa-2] | **"Built-in encryption at rest isn't provided"**; use disk or filesystem encryption; no built-in CMEK [^sa-7] | Listed under enterprise security in the GA announcement [^sa-3] | Not documented. Omni endpoints are not `*.googleapis.com`, so Google's front-end PQC statement does not apply; terminate PQC TLS in front of Omni (see 1.10) | n/a (self-managed) |
| **ehgraph** (Apache 2.0, pre-1.0) (benchmarked) | No user directory. `[auth] mode = "bearer"` or `"disabled"` [^sec97][^sec98]. Bolt `HELLO` basic/bearer maps to an ehgraph token [^sec99]. No LDAP, SSO or Kerberos documented | Static bearer tokens in `config.toml` grants [^sec98]. Rotation not documented. Backups to GCS via GKE Workload Identity or a service-account key [^sec101] | Per-namespace read and/or write grants. `namespace = "*"` is an operator grant. Health and metrics are unauthenticated [^sec97]. No roles, no property level | **No native TLS.** Bolt is "plaintext: loopback, or put TLS in front"; Bolt TLS is a ❌ TARGET [^sec99]. HTTP-listener TLS is not documented | Not documented | Not documented | n/a (no TLS) | n/a (no managed offering) |

#### What the Community/free editions lack (verified)

- **Neo4j Community.** No roles at all: every user has implied admin rights [^sec2]. RBAC, fine-grained privileges, LDAP and OIDC SSO are Enterprise [^sec1][^sec3][^sec4][^sec5]. `security.log` is Enterprise [^sec9]. Bolt TLS is off by default in every edition [^sec6].
- **Memgraph Community.** Has users and passwords [^sec14]. RBAC, LBAC/PBAC, LDAP/SSO and the audit log are Enterprise [^sec16][^sec19].
- **NebulaGraph 3.8 open source.** Authentication is off until `enable_authorize=true`; until then root with any password is accepted [^sec21]. Only five built-in per-space roles [^sec22]. LDAP and the audit log are Enterprise [^sec23][^sec25]. SSL is off by default [^sec24]. Property-level permissions exist only in Enterprise 5.x [^sec26].
- **TigerGraph Community.** No LDAP or SSO, built-in roles only, and no TLS in transit [^sec29][^sec34].
- **FalkorDB OSS.** The default Redis user has no password [^sec45]. ACLs work at command and graph level only [^sec40]. Redis TLS exists in the engine, [^sec46], and the OSS Docker image supports it. The image is built `FROM redis` [^vg3-10], whose `redis-server` is compiled with `BUILD_TLS=yes` [^vg3-12]. `TLS=1` (default 0) starts it on `--tls-port` with self-generated test certificates and `--tls-auth-clients no` [^vg3-11]. The FalkorDB docs do not document server TLS setup. On FalkorDB Cloud, TLS starts at the Startup tier [^sec42].
- **GraphDB Free.** Security is off by default [^sec86]. LDAP, OpenID/OAuth, Kerberos, X.509 and FGAC are Enterprise [^sec88].
- **Stardog Free.** No LDAP integration [^sec85]. Its licence allows evaluation only ("any business purpose other than evaluating … is expressly prohibited") [^85b].
- **JanusGraph and ArcadeDB.** No paid edition gates security [^sec52]. JanusGraph ships no authorizer [^sec54]. ArcadeDB has type-level, not property-level, permissions [^sec50].

#### Our benchmarks ran without authentication or TLS

Every engine was a single container bound to `127.0.0.1` (host network), with **no TLS on any connection** (`bolt://`, `ws://`, `http://`, plain Redis and Nebula Thrift) [^sec102].

| Engine | Auth state in our harness | Evidence |
|---|---|---|
| Neo4j Community 5.26.35 | Off: `NEO4J_AUTH=none` | `dbs/neo4j.sh` [^sec102] |
| ehgraph | Off: `[auth] mode = "disabled"` | `dbs/ehgraph.sh` [^sec102] |
| Memgraph 3.9 (MAGE) | Defaults; no users created. The adapter connects with `auth=None` | `dbs/memgraph.sh`, `adapters/cypher_bolt.py` [^sec102]. Memgraph has no users until one is created [^sec14] |
| FalkorDB v4.22.6 | Defaults; no `requirepass`, so the Redis default user is `nopass` | `dbs/falkordb.sh` [^sec102]; [^sec41][^sec45] |
| NebulaGraph v3.8.0 | Defaults; `enable_authorize` not set, so authentication is disabled. The adapter's `root`/`nebula` login is accepted with any password | `dbs/nebula.sh`, `adapters/nebula.py` [^sec102]; [^sec21] |
| JanusGraph 1.2.0 | Defaults; no authenticator configured. The adapter connects without credentials | `dbs/janusgraph.sh`, `adapters/janusgraph.py` [^sec102]. Gremlin Server default is `AllowAllAuthenticator` [^sec54]; the JanusGraph sample `gremlin-server.yaml` has no `authentication` or `ssl` block [^sec55] |
| ArcadeDB | **On**: root password required (`-Darcadedb.server.rootPassword`), HTTP Basic on every request | `dbs/arcadedb.sh`, `adapters/arcadedb.py` [^sec102]; [^sec48] |

Production deployments with TLS and authentication will be somewhat slower than our figures. We found no cited source that quantifies this overhead for any of these engines, so we do not estimate it.

#### Notes on post-quantum readiness

- **JVM engines** (Neo4j, ArcadeDB, JanusGraph, Stardog, GraphDB):
  - JEP 527 (hybrid X25519MLKEM768 key exchange for TLS 1.3, on by default) is "Closed / Delivered" in **JDK 27** [^sec93].
  - Neo4j says its non-Bolt interfaces wait for a backport to LTS JVMs [^sec6].
  - For the other JVM products, no vendor documents PQC or JDK 27 support. Documented Java baselines: GraphDB 11 supports JDK 21 only [^vg3-1], Stardog 12 runs on Java 21 [^vg3-13], and JanusGraph is tested on Java 11 to 25 [^vg3-5]. They are marked **none documented**; ArcadeDB's server configuration reference also has no PQC setting [^vg2-15].
- **Native stacks.**
  - OpenSSL 3.5 offers X25519MLKEM768 by default [^sec95]. Neo4j and TigerGraph rely on this, or on equivalent TLS 1.3 support [^sec7][^sec35].
  - Go 1.24 enables X25519MLKEM768 by default [^sec94]. No product here was verified to use it.
- **Cloud endpoints.**
  - AWS names CloudFront, IAM, KMS and S3 for hybrid ML-KEM, but not Neptune [^sec66].
  - We found no Microsoft statement for Cosmos DB.
  - Google states PQC protection for traffic into `*.googleapis.com`, which covers managed Spanner's API endpoint, and recommends hybrid `X25519MLKEM768` [^sa-26]. Cloud Load Balancing has had PQ key exchange on by default since October 2026 [^sa-27]. Cloud KMS made ML-DSA and SLH-DSA signatures GA on 2026-07-16; ML-KEM KEMs are in Preview [^sa-28]. Spanner CMEK keys are symmetric, so the PQ signature algorithms do not apply there. Spanner Omni documents TLS 1.3 and mTLS but no PQC key exchange [^sa-7].

#### Sources for 1.3

[^sec1]: https://neo4j.com/docs/operations-manual/current/authentication-authorization/
[^sec2]: https://neo4j.com/docs/operations-manual/current/authentication-authorization/manage-users/
[^sec3]: https://neo4j.com/docs/operations-manual/current/authentication-authorization/manage-privileges/
[^sec4]: https://neo4j.com/docs/operations-manual/current/authentication-authorization/ldap-integration/
[^sec5]: https://neo4j.com/docs/operations-manual/current/authentication-authorization/sso-integration/
[^sec6]: https://neo4j.com/docs/operations-manual/current/security/ssl-framework/
[^sec7]: https://neo4j.com/docs/operations-manual/current/security/ssl-post-quantum/
[^sec8]: https://neo4j.com/release-notes/database/neo4j-2026-05-0/
[^sec9]: https://neo4j.com/docs/operations-manual/current/monitoring/logging/
[^sec10]: https://neo4j.com/docs/operations-manual/current/security/checklist/
[^sec11]: https://neo4j.com/docs/aura/security/encryption/
[^sec12]: https://trust.neo4j.com/
[^sec14]: https://memgraph.com/docs/database-management/authentication-and-authorization/users
[^sec15]: https://memgraph.com/docs/database-management/authentication-and-authorization
[^sec16]: https://memgraph.com/docs/database-management/enabling-memgraph-enterprise
[^sec17]: https://memgraph.com/docs/database-management/authentication-and-authorization/auth-system-integrations
[^sec18]: https://memgraph.com/docs/database-management/ssl-encryption
[^sec19]: https://memgraph.com/docs/database-management/logs
[^sec20]: https://memgraph.com/docs/memgraph-cloud/
[^sec21]: https://docs.nebula-graph.io/3.8.0/7.data-security/1.authentication/1.authentication/
[^sec22]: https://docs.nebula-graph.io/3.8.0/7.data-security/1.authentication/3.role-list/
[^sec23]: https://docs.nebula-graph.io/3.5.0/7.data-security/1.authentication/4.ldap/
[^sec24]: https://docs.nebula-graph.io/3.8.0/7.data-security/4.ssl/
[^sec25]: https://www.download.nebula-graph.io/enterprise
[^sec26]: https://www.download.nebula-graph.io/posts/enterprise_5.0_GA_announcement
[^sec27]: https://www.nebula-graph.io/pricing
[^sec28]: https://github.com/vesoft-inc/nebula-operator
[^sec29]: https://www.tigergraph.com/docs/tigergraph-server/4.2/intro/comparison-of-editions
[^sec30]: https://www.tigergraph.com/docs/tigergraph-server/4.2/user-access/
[^sec31]: https://www.tigergraph.com/docs/tigergraph-server/4.2/user-access/enabling-user-authentication
[^sec32]: https://www.tigergraph.com/docs/tigergraph-server/4.2/user-access/ldap
[^sec33]: https://www.tigergraph.com/docs/tigergraph-server/4.2/user-access/sso-with-oidc
[^sec34]: https://www.tigergraph.com/docs/tigergraph-server/4.2/security/
[^sec35]: https://www.tigergraph.com/docs/tigergraph-server/4.2/security/encrypting-connections
[^sec36]: https://www.tigergraph.com/docs/tigergraph-server/4.2/security/encrypting-data-at-rest
[^sec37]: https://tigergraph.com/docs/tigergraph-server/4.2/troubleshooting/audit-log
[^sec38]: https://tigergraph.com/compliance/
[^sec39]: https://www.tigergraph.com/docs/tigergraph-server/4.2/user-access/rbac-row-policy/row-policy-overview
[^sec40]: https://docs.falkordb.com/commands/acl
[^sec41]: https://docs.falkordb.com/operations/docker.md
[^sec42]: https://www.falkordb.com/plans/
[^sec43]: https://www.falkordb.com/news-updates/soc2-type-2-certification/
[^sec44]: https://trust.falkordb.com/
[^sec45]: https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/
[^sec46]: https://redis.io/docs/latest/operate/oss_and_stack/management/security/encryption/
[^sec48]: https://docs.arcadedb.com/arcadedb/how-to/operations/users
[^sec49]: https://docs.arcadedb.com/arcadedb/how-to/operations/server
[^sec50]: https://docs.arcadedb.com/arcadedb/how-to/operations/groups
[^sec51]: https://docs.arcadedb.com/arcadedb/how-to/operations/ha
[^sec52]: https://arcadedb.com/pricing.html
[^sec53]: https://docs.janusgraph.org/operations/server/
[^sec54]: https://raw.githubusercontent.com/apache/tinkerpop/master/docs/src/reference/gremlin-applications.asciidoc (Gremlin Server "Security" section and configuration table)
[^sec55]: https://raw.githubusercontent.com/JanusGraph/janusgraph/v1.1.0/janusgraph-dist/src/assembly/static/conf/gremlin-server/gremlin-server.yaml
[^sec56]: https://docs.aws.amazon.com/neptune/latest/userguide/iam-auth.html
[^sec57]: https://docs.aws.amazon.com/neptune/latest/userguide/iam-data-access-policies.html
[^sec58]: https://docs.aws.amazon.com/neptune/latest/userguide/iam-dp-actions.html
[^sec59]: https://docs.aws.amazon.com/neptune/latest/userguide/security-ssl.html
[^sec60]: https://docs.aws.amazon.com/neptune/latest/userguide/encrypt.html
[^sec61]: https://docs.aws.amazon.com/neptune/latest/userguide/auditing.html
[^sec62]: https://aws.amazon.com/compliance/services-in-scope/SOC/
[^sec63]: https://aws.amazon.com/compliance/iso-certified/
[^sec64]: https://aws.amazon.com/compliance/hipaa-eligible-services-reference/
[^sec65]: https://aws.amazon.com/compliance/services-in-scope/FedRAMP/
[^sec66]: https://aws.amazon.com/security/post-quantum-cryptography/
[^sec67]: https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/security
[^sec68]: https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/quickstart-python
[^sec69]: https://learn.microsoft.com/en-us/azure/cosmos-db/secure-access-to-data
[^sec70]: https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-setup-rbac
[^sec71]: https://learn.microsoft.com/en-us/azure/cosmos-db/database-encryption-at-rest
[^sec72]: https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-setup-customer-managed-keys
[^sec73]: https://learn.microsoft.com/en-us/azure/cosmos-db/self-serve-minimum-tls-enforcement
[^sec74]: https://learn.microsoft.com/en-us/azure/cosmos-db/monitor-resource-logs
[^sec75]: https://learn.microsoft.com/en-us/azure/azure-government/compliance/azure-services-in-fedramp-auditscope
[^sec76]: https://learn.microsoft.com/en-us/azure/compliance/offerings/offering-soc-2
[^sec77]: https://docs.stardog.com/operating-stardog/security/security-model
[^sec78]: https://docs.stardog.com/operating-stardog/security/ldap-integration
[^sec79]: https://docs.stardog.com/operating-stardog/security/kerberos
[^sec80]: https://docs.stardog.com/operating-stardog/security/oauth-integration
[^sec81]: https://docs.stardog.com/operating-stardog/security/named-graph-security
[^sec82]: https://docs.stardog.com/operating-stardog/security/fine-grained-security
[^sec83]: https://docs.stardog.com/operating-stardog/security/encryption-in-transit
[^sec84]: https://www.stardog.com/trust-security-center/compliance/
[^sec85]: https://www.stardog.com/pricing/
[^85b]: https://www.stardog.com/legal/stardog-free/
[^sec86]: https://graphdb.ontotext.com/documentation/11.5/enabling-security.html
[^sec87]: https://graphdb.ontotext.com/documentation/11.5/access-control.html
[^sec88]: https://graphdb.ontotext.com/documentation/11.5/licensing.html
[^sec89]: https://graphdb.ontotext.com/documentation/11.5/fine-grained-access-control.html
[^sec90]: https://graphdb.ontotext.com/documentation/11.5/encryption.html
[^sec91]: https://graphdb.ontotext.com/documentation/11.5/security-auditing.html
[^sec92]: https://trust.graphwise.ai/ (redirect from https://graphwise.ai/trust-center/)
[^sec93]: https://openjdk.org/jeps/527
[^sec94]: https://go.dev/doc/go1.24
[^sec95]: https://openssl-library.org/news/openssl-3.5-notes/
[^sec97]: ehgraph wiki, Getting-Started (local checkout `~/projects/ehgraph-wiki-sync/Getting-Started.md`; public page https://github.com/noetl/ehgraph/wiki/Getting-Started), read 2026-12-10
[^sec98]: ehgraph repository `deploy/config.example.toml` (`[auth]`, `[[auth.grants]]`), read 2026-12-10
[^sec99]: ehgraph wiki, Cypher (Bolt listener and feature table; `~/projects/ehgraph-wiki-sync/Cypher.md`; https://github.com/noetl/ehgraph/wiki/Cypher), read 2026-12-10
[^sec101]: ehgraph wiki, Operations and Backups (`[backup] auth = "adc"`, Workload Identity; `~/projects/ehgraph-wiki-sync/Operations.md`, `Backups.md`), read 2026-12-10
[^sec102]: Benchmark harness `~/projects/ehgraph-bench/bench/graph-db-eval/dbs/{neo4j,ehgraph,memgraph,falkordb,nebula,janusgraph,arcadedb}.sh` and `adapters/{cypher_bolt,nebula,janusgraph,arcadedb}.py`, read 2026-12-10
[^sa-2]: Spanner Omni release notes — https://docs.cloud.google.com/spanner-omni/release-notes — accessed 2026-12-11
[^sa-3]: Spanner Omni, now GA (Google Cloud blog, 2026-09-30) — https://cloud.google.com/blog/products/databases/spanner-omni-deploy-anywhere-version-of-spanner-is-now-ga — accessed 2026-12-11
[^sa-20]: Encryption in transit for Google Cloud — https://docs.cloud.google.com/docs/security/encryption-in-transit — accessed 2026-12-11
[^sa-22]: VPC Service Controls supported products and limitations — https://docs.cloud.google.com/vpc-service-controls/docs/supported-products — accessed 2026-12-11
[^sa-23]: Private Service Connect overview — https://docs.cloud.google.com/vpc/docs/private-service-connect — accessed 2026-12-11
[^sa-24]: HIPAA compliance on Google Cloud (supported services) — https://docs.cloud.google.com/docs/security/compliance/hipaa — accessed 2026-12-11
[^sa-25]: Google Cloud services in scope (ISO/SOC/PCI) — https://cloud.google.com/security/compliance/services-in-scope — accessed 2026-12-11
[^sa-27]: Post-quantum TLS for Cloud Load Balancing — https://docs.cloud.google.com/load-balancing/docs/post-quantum-tls — accessed 2026-12-11
[^sa-28]: Cloud KMS release notes — https://docs.cloud.google.com/kms/docs/release-notes — accessed 2026-12-11


Scope note: we benchmarked only single-node containers of Community/free editions (ehgraph, Neo4j Community, Memgraph, FalkorDB, ArcadeDB, NebulaGraph OSS, JanusGraph on BerkeleyDB) on one amd64 and one arm64 host [^ops41]. TigerGraph, GraphDB and Stardog were not benchmarked. Neptune and Cosmos DB are managed-only. Spanner Graph was not benchmarked in either form (managed Spanner or Spanner Omni). Everything in this section about clustering, sharding, cloud services and sizing comes from vendor documentation. None of it was tested by us. "CE" = Community/free edition, "EE" = Enterprise/commercial edition.

### 1.4 Scaling comparison

| Product / edition | Scale-up model | Read scale-out (replicas) | Write scale-out / sharding | Online rebalancing | Documented or reported data sizes |
|---|---|---|---|---|---|
| **TigerGraph** CE / EE (TigerGraph DB) / Savanna | Single server in CE [^ops30] | HA replication: EE and Savanna only, not CE [^ops31] | Native distributed auto-partitioning: EE and Savanna only. In CE, "graphs run on a single server" [^ops30] | Cluster expansion, shrink and repartition are documented (EE) [^ops30] | CE capped at "up to 300 GB" of graph plus vector data. EE and Savanna: "Unlimited" [^ops31]. LDBC SNB BI audited at SF10000 (vendor-run, LDBC-audited) [^ops40] |
| **NebulaGraph** OSS 3.8 / Enterprise | Shared-nothing services (graphd, storaged, metad); scale by adding nodes | Raft group per partition; replica count set when the space is created; only the leader replica serves reads and writes [^vg4-4] | Native hash partitioning in OSS: static hash/modulo on vertex ID, partition count fixed at space creation [^vg4-4] | `BALANCE LEADER` is in OSS [^ops2][^ops47]. **`BALANCE DATA` is "Only available for the NebulaGraph Enterprise Edition"** (3.4.3 docs) [^ops1]. The 3.8 OSS docs list only `BALANCE LEADER` [^ops47]. `BALANCE DATA IN ZONE`: Enterprise only (3.5.0 docs) [^vg4-5]; absent from 3.8 CE docs [^ops47] | Vendor-reported: "hundreds of billions of vertices and trillions of edges" [^vg4-6] |
| **Neo4j** Community / Enterprise / Aura | Single instance; page cache sized to the store [^ops6] | Clustering (primaries plus secondaries) is EE only [^ops4] | No native write sharding in CE. Composite databases are EE only and "Not available on Aura" [^ops5]. Property sharding ("sharded property databases", introduced 2025.12) requires an Infinigraph subscription on top of EE [^vg4-13] | EE: `REALLOCATE DATABASES` re-balances databases across cluster servers (whether it is fully online is not stated) [^vg4-14] | Vendor docs: sharded property databases "up to 100TB" [^vg4-15]; no audited LDBC result found [^ops39][^ops40]) |
| **Memgraph** Community / Enterprise | In-memory, single instance; RAM bounds the graph [^ops14] | CE: replication with manual failover [^ops13]. EE: HA with automatic failover and Raft coordinators [^ops12] | No write sharding (main instance takes all writes [^ops12][^ops13]) | n/a | Vendor formula: about 110 B per node and 140 B per edge, excluding properties and indexes [^ops14] (partially verified, see note) |
| **FalkorDB** OSS / Cloud | In-memory, Redis module | Master/replica replication for read scaling [^ops18] | Cluster mode spreads *graphs* across shards: "Each graph resides on one shard". A single graph is not sharded [^ops18] | Adding a node triggers Redis Cluster hash-slot rebalancing; online behaviour not stated [^vg4-24] | No published maximum graph size; vendor size calculator only [^vg4-25] |
| **Stardog** (EE) | Single server | HA cluster [^ops35] | "There is no sharding or eventual consistency in Stardog Cluster" [^ops35] | n/a | Capacity-planning table covers up to 50 billion triples (512 GB system memory) [^vg4-16] |
| **JanusGraph** (Apache 2.0) | Stateless JVM layer on a pluggable store | Through the backend | Through the backend: Cassandra, ScyllaDB, HBase, Bigtable; BerkeleyDB JE is single-machine [^ops27] | Backend-native (Cassandra/Scylla/HBase tooling); not covered by JanusGraph docs | Vendor-reported: "hundreds of billions of vertices and edges" [^vg4-26] |
| **ArcadeDB** (Apache 2.0) | Single server | HA "Concepts" and "Setup" pages exist [^ops29]. Raft (Apache Ratis): one leader, replicas serve reads; default write quorum MAJORITY [^vg4-27] | No sharding documented; full replication scales reads only [^vg4-27] | n/a | No published maximum graph size |
| **Azure Cosmos DB for Apache Gremlin** | Managed, serverless/provisioned RU | Built-in global distribution: graph data replicated "across any Azure region"; multi-region writes can be enabled [^vg4-1][^vg4-2] | Automatic partitioning by partition key. 20 GB per logical partition; no limit on the number of logical partitions; up to 10,000 RU/s and 50 GB per physical partition [^ops24][^ops25] | Automatic (service-managed) [^ops25] | Vendor-reported: "graphs with billions of vertices and edges" [^ops26] |
| **Amazon Neptune** (Database) / Neptune Analytics | Instance class scale-up | "Up to 15 read-replica DB instances" [^ops22] | Single writer; storage auto-grows (no user sharding) | Service-managed storage | Cluster volume up to **128 TiB** [^ops21]. Neptune Analytics keeps "your entire graph in memory" [^ops23] |
| **Google Cloud Spanner Graph — managed** (Enterprise / Enterprise Plus) | Compute in nodes or processing units: 1 node = 1,000 PU; minimum 100 PU, in steps of 100 below one node [^sa-36] | Regional: 3 read-write replicas in 3 zones; optional read-only replicas (Enterprise) [^sa-35][^sb-1]. Dual-region and multi-region on Enterprise Plus only [^sa-35] | **Native write scale-out:** "Spanner automatically adds and removes split boundaries based on size and load", including load-based splitting of hot key ranges [^sa-33]. No user sharding | Automatic splits [^sa-33]; managed autoscaler on Enterprise editions (minimum ≥ 1 node, maximum ≤ 10× minimum) [^sa-38] | 10 TiB storage per node; **no single maximum database size published** [^sa-36]. Graph limits: 250 property graphs per database, 100 joins per graph query, quantified-path depth 100 [^sa-37]. Vendor claim: graph algorithms (Preview) scale to "tens of billions of edges" [^sb-4] |
| **Google Cloud Spanner Graph — Spanner Omni** (self-managed) | Servers sized at 4 GB RAM per vCPU [^sa-4]; same distributed engine as managed Spanner [^sb-7] | Single-zone (≥ 3 servers), multi-zone (≥ 3 zones, 3 servers per zone recommended) or multi-cluster topologies [^sa-1] | As managed (same engine) [^sb-7]; **no geo-partitioning or tiered storage** [^sa-7] | Scale-out deployments upgrade without downtime [^sb-7]; autoscaling not documented | 500 GB storage per vCPU sizing rule [^sa-4]. No published maximum. "Scale-up graph algorithms" not supported [^sa-7] |
| **GraphDB** Free / EE | Single server | Cluster: "requires a GraphDB Enterprise license" [^ops37] | No sharding documented; cluster nodes each hold a full replica (quorum replication) [^vg4-17] | n/a | LDBC SNB Interactive audited at SF30 [^ops39] |
| **ehgraph** 0.1.0 (Apache 2.0 [^ops46]) | Single process; whole graph resident in RAM [^ops43] | None: "There is no replica, no election, and no sharding" [^ops42] | None [^ops42] | n/a | Vendor-reported: about 670–1,660 B per element; 10^6 elements ≈ 1.6 GiB [^ops43] |

Notes:
- **Memgraph formula:** the per-node and per-edge figures came through a summarised page fetch, not verbatim text. Re-check them before quoting externally.
- **LDBC:** among the products in scope, only TigerGraph (BI, SF10000) and GraphDB (Interactive, SF30) have audited LDBC SNB results [^ops39][^ops40]. None was found for Spanner Graph.
- **Spanner Graph sizes** are architectural limits from Google's docs, not reported graph deployments.

### 1.5 Runtime environments

| Product | Self-managed on-prem | Kubernetes (official) | Managed cloud service (clouds) | CPU architectures | Hardware guidance for ~100M nodes / ~1B edges | Our measured footprint at M, amd64 / arm64 (RSS MiB; disk MiB) [^ops41] |
|---|---|---|---|---|---|---|
| TigerGraph | 64-bit Linux tarball installer (no RPM/DEB documented) [^vg4-7] | TigerGraph Kubernetes Operator [^ops33] | Savanna: AWS only per its FAQ (the same page also says "AWS, Azure, GCP") [^ops32] | x86_64 only ("runs on x86_64 CPUs"; ARM not listed) [^vg4-8] | CE cannot hold it if data exceeds 300 GB [^ops31]. Generic production spec: ≥32 cores, ≥64 GB RAM; no per-graph-size sizing [^vg4-8] | not benchmarked |
| NebulaGraph | Yes (OSS) | NebulaGraph Operator [^ops34] | NebulaGraph Cloud (trial offered) [^vg4-9]; AWS Marketplace listing [^vg4-10]; Azure Marketplace listing [^vg5-38]; GCP not found | Measured amd64 and arm64 [^ops41] | Production spec 48 cores, 256 GB RAM, 2 × 1.6 TB NVMe; memory ≈ (nodes+edges) × 16 B + RocksDB buffers/cache, × 120% [^vg4-11] | 313 / 331; 172 / 172 |
| Neo4j | Yes (CE and EE) | Official Neo4j Helm charts, "the recommended way to run Neo4j on Kubernetes" [^ops9] | AuraDB on AWS, Azure and Google Cloud, "over 60 global regions" [^ops10] | Measured amd64 and arm64 [^ops41] | Page cache ≈ 1.2 × (store plus index size) [^ops6]. Store size at this scale: not measured (we measured size M only; see last column) | 3,833 / 3,818; 900 / 900 |
| Memgraph | Yes | Official Helm charts (standalone, Lab, HA) [^ops15] | Memgraph Cloud on AWS, 6 regions [^ops16] | Measured amd64 and arm64 [^ops41] | Formula gives ≈ 11 GB (nodes) + 140 GB (edges) ≈ 151 GB RAM **before properties and indexes** [^ops14] | 800 / 770; 141 / 141 |
| FalkorDB | Yes (Redis module/container) | Bitnami Redis Helm chart with the FalkorDB module; no dedicated chart [^ops19] | FalkorDB Cloud [^ops20]: AWS and GCP; Azure on Enterprise [^vg4-28] | Measured amd64 and arm64 [^ops41] | In-memory: RAM ≥ dataset. No published per-node/edge sizing; vendor calculator gives 3,326 MB for 1M nodes / 50M edges [^vg4-25] | 153 / 543; 0.00 / 0.00 (no snapshot written yet; not a real footprint) |
| Stardog | Yes (EE) | Old Helm chart archived; replaced by kube-stardog-stack [^ops36] | Stardog Cloud on AWS (us-west-2, us-east-1, eu-central-1); Azure listed as planned [^vg4-18] | Docs: x86-64 only, ARM not supported [^vg4-19] (Docker Hub tags also list arm64) | Docs: 1B triples → 64 GB RAM; 10B → 128 GB; ≥8 CPUs for production [^vg4-16] | not benchmarked |
| JanusGraph | Yes (JVM, plus a backend cluster) | No official chart or K8s docs (third-party charts only) [^vg4-29] | None from the project | Measured amd64 and arm64 (BerkeleyDB backend) [^ops41] | Sized by the backend (Cassandra/Scylla/HBase); backend sizing at this scale not measured (we measured BerkeleyDB at size M only; see last column) | 5,528 / 5,639; 113 / 104 |
| ArcadeDB | Yes | Official Helm chart (repo helm.arcadedb.com, StatefulSet) [^vg4-30] | No managed service; self-run AWS/Azure Marketplace images [^vg4-31] | Measured amd64 and arm64 [^ops41] | Only profile baselines (default 800 MB RAM); no sizing by data volume [^vg4-32] | 133 / 135; 78.3 / 133 |
| Cosmos DB Gremlin | No (managed only) | n/a | Azure only [^ops26] | n/a | Throughput is RU-based; capacity via partitions [^ops25] | not benchmarked |
| Amazon Neptune | No (managed only) | n/a | AWS only [^ops22] | n/a | Instance sizing: AWS guidance, about two thirds of instance memory goes to the buffer-pool cache; scale up if cache hit rate stays below 99.9% [^vg4-3]. Storage up to 128 TiB [^ops21]; no limit on vertex/edge count [^vg4-12] | not benchmarked |
| Spanner Graph — managed | No (managed only) | n/a | Google Cloud only; graph needs the Enterprise or Enterprise Plus edition [^sb-2] | n/a | 10 TiB per node; keep CPU below 65% (regional) or 45% per region (multi-region) [^sa-36]. No graph-specific sizing published | not benchmarked |
| Spanner Graph — Spanner Omni | Yes: on-premises Linux (RHEL 9, Ubuntu 22, kernel ≥ 5.3) on VMs or containers [^sa-4][^sa-1] | Helm chart; no operator documented [^sa-1][^sb-6] | Not a managed service. Self-managed on Google Cloud (GKE, Compute Engine), AWS (EKS, EC2) and, since 2026-12-02, Azure (AKS, VMs) [^sb-6][^sb-11] | **x86-64 only** for Linux servers; Apple M1–M3 on macOS for development only; Linux arm64 server not documented [^sa-4] | 4 GB RAM and 500 GB storage per vCPU; 500 IOPS and 30 MB/s per vCPU; "Local disks aren't supported" [^sa-4][^sa-1] | not benchmarked |
| GraphDB | Yes | Official GraphDB Helm chart (12.7.3) [^ops38] | AWS Marketplace (AMIs and 12-core cluster SaaS) [^vg4-20]; vendor also states Azure Marketplace SaaS [^vg4-21] | amd64 and arm64 Docker images [^vg4-22]; Arm AMI [^vg4-20] | Docs: 1.5B statements → 43 GB RAM; 3B → 74 GB [^vg4-23] | not benchmarked |
| ehgraph | Container (multi-arch amd64/arm64 index on GHCR) [^ops44] | Plain StatefulSet template, 1 replica, ReadWriteOnce volume; no operator [^ops43] | None | amd64 and arm64 images [^ops44]; measured on both [^ops41] | ≈ 670 B/element bare to ≈ 1,660 B/element with properties, plus about 20% allocator overhead [^ops43]. For 1.1B elements that is ≈ 0.7–1.8 TB RAM on one node before allocator overhead (≈ 0.9–2.2 TB with it). Its design point is ~10^6 elements [^ops41] | 4,119 / 4,125; 297 / 297 |

Notes:
- The 100M/1B figures are arithmetic on vendor per-element numbers. They are not measurements.
- Our M dataset is 100,009 nodes and 999,954 edges. Its footprint does not extrapolate linearly to 1B edges.

### 1.6 Operations comparison

| Product | Who operates it (skills) | Operator/automation maturity | Backup/restore and upgrade tooling (edition) | Observability | PaaS / managed options | AWS / Azure / GCP Marketplace | Own team vs outsource |
|---|---|---|---|---|---|---|---|
| TigerGraph | SRE plus vendor-specific cluster admin | Official K8s operator [^ops33] | Backup/restore (full, incremental, PITR; local or S3) not in Community Edition [^vg5-25]; rolling (Preview), blue-green or standard upgrade, no rollback [^vg5-26] | OpenMetrics `/informant/metrics` [^vg5-27]; operator installs Prometheus/Grafana stack [^vg5-28] | Savanna (AWS only) [^ops32][^vg5-29]; Cloud Classic for Azure/GCP | AWS: Savanna and Cloud Classic SaaS [^vg5-30][^vg5-31]; Azure: Cloud Classic listing [^vg5-32]; no current GCP listing found | Outsource (Savanna) unless you have an EE contract and staff |
| NebulaGraph | SRE, plus Raft/partition knowledge | Official operator [^ops34] | BR is Community in 3.8 [^ops3]. Data rebalance is EE [^ops1] | `/stats` HTTP metrics per service [^vg5-33]; Dashboard (Community) uses Prometheus [^vg5-34] | NebulaGraph Cloud (pay-as-you-go; AWS confirmed) [^vg5-35][^vg5-36] | AWS: NebulaGraph Cloud and Enterprise [^vg5-36][^vg5-37]; Azure: Nebula Graph Cloud listing [^vg5-38]; no GCP listing found | Own team feasible for OSS single cluster; rebalancing needs EE |
| Neo4j | DBA/SRE, JVM heap/page-cache tuning [^ops6] | Official Helm [^ops9] | `dump/load` in all editions; online backup/restore and online dump are **EE** [^ops7] | Prometheus endpoint is **EE** [^ops8] | AuraDB (AWS, Azure, GCP) [^ops10] | Linked from Neo4j docs for AWS, Azure and GCP [^ops11]; listing pages not fetched | Own team on CE for small use; Aura or EE for HA |
| Memgraph | SRE; RAM capacity planning | Official Helm incl. HA [^ops15] | Snapshots + WAL; `CREATE SNAPSHOT` / `RECOVER SNAPSHOT` (local, S3, HTTP); multi-tenant backup is EE [^vg5-9] | HTTP metrics are EE [^ops17] | Memgraph Cloud (AWS) [^ops16] | AWS: Memgraph Enterprise AMI, BYOL [^vg5-10]; no Azure or GCP listing found | Own team feasible (single node); HA needs EE |
| FalkorDB | Redis ops skills | Via Bitnami Redis chart [^ops19] | Redis RDB/AOF (persistence was off by default in our run [^ops41]) | Redis-style exporter `/metrics` + Grafana dashboard via KubeBlocks [^vg5-11]; built-in Grafana dashboard on paid Cloud tiers [^vg5-12] | FalkorDB Cloud on AWS and GCP; Azure and BYOA (AWS) on Enterprise [^vg5-13] | AWS: FalkorDB Cloud and FalkorDB Enterprise SaaS [^vg5-14][^vg5-15]; Azure: FalkorDB listing [^vg5-16]; no official GCP listing found | Own team feasible if Redis skills exist |
| Stardog | DBA plus vendor support | Helm replaced by kube-stardog-stack [^ops36] | `stardog-admin server backup` / `db backup` (online; S3, GCS, Azure Blob) [^vg5-17][^vg5-18]; rolling minor upgrades from 11.2 [^vg5-19] | Prometheus endpoint `/admin/status/prometheus` [^vg5-20] | Stardog Cloud on AWS (us-east-1, us-west-2, eu-central-1); Azure announced, GA not confirmed; no GCP [^vg5-21] | AWS: AMI/CloudFormation, non-production only [^vg5-22][^vg5-23]; Azure: Container Apps listing [^vg5-24]; no GCP listing found | Vendor-assisted |
| JanusGraph | JVM tuning **and** distributed storage (Cassandra/Scylla/HBase) plus index backend ops [^ops27] | No official operator or Helm chart in the JanusGraph GitHub org (Docker repo archived) [^vg5-41] | Backend-native: no JanusGraph backup page; docs treat the storage backend as authoritative [^vg5-42] | Metrics reporters: JMX, Graphite, CSV, Slf4j; no Prometheus reporter listed [^ops28] | None | n/a | Heaviest own-team burden; outsource the backend (managed Cassandra/Bigtable) |
| ArcadeDB | JVM tuning | Official Helm chart (arcadedb-helm) [^vg5-43] | `BACKUP DATABASE` / Studio / auto-backup scheduler, full zip [^vg5-44]; upgrade converts on-disk format on open, downgrade via export [^vg5-45] | Prometheus metrics plugin (`/prometheus`) [^vg5-46] | No first-party managed service found | AWS: Community Edition AMIs (x86_64, arm64) [^vg5-47][^vg5-48]; no Azure or GCP listing found | Own team feasible for single node |
| Cosmos DB Gremlin | Cloud engineer (RU and partition-key design) [^ops24] | Fully managed | Service-managed: periodic backup by default (every 4 h, 2 copies kept); continuous backup with point-in-time restore (7/30/35 days) supports Gremlin [^vg5-3][^vg5-4] | Azure Monitor metrics by default; Gremlin metrics and CDBGremlinRequests logs via diagnostic settings [^vg5-5] | Native Azure service | n/a (first-party) | Outsourced by design |
| Amazon Neptune | Cloud engineer | Fully managed | Service-managed: continuous incremental backups, PITR within 1–35 days, manual snapshots [^vg5-6]; minor/patch engine updates in the weekly maintenance window [^vg5-7] | CloudWatch metrics (AWS/Neptune namespace) [^vg5-8] | Native AWS service | n/a (first-party) | Outsourced by design |
| Spanner Graph — managed | Cloud engineer; GoogleSQL / GQL skills [^sb-8] | Fully managed: "deployment, patching, backups, and maintenance"; updates without downtime [^sb-7]. Managed autoscaler (Enterprise editions) [^sa-38] | Backups retained up to 1 year; incremental backups (Enterprise editions); default daily backup with 7-day retention; copy across regions or projects [^sa-39]. PITR up to 7 days [^sa-40]. Edition change takes about 10 minutes with zero downtime; downgrading from Enterprise requires deleting all property graphs [^sb-1] | Cloud Monitoring, including an edition feature-usage metric that reports graph use [^sb-1]. Spanner Studio graph visualisation, Spanner Graph notebook; gdotv, Graphistry, Kineviz GraphXR, Linkurious integrations [^sb-16] | Native Google Cloud service | n/a (first-party) | Outsourced by design |
| Spanner Graph — Spanner Omni | Own SRE team: the operator installs, patches, backs up and maintains it [^sb-7] | Helm chart (v2.0.0 needs 2026.r4-lts.3 or later); no operator documented [^sb-11][^sa-1] | Manual upgrades, no downtime for scale-out deployments, downtime on a single server [^sb-7][^sb-6]. LTS release 2026.r4-lts gets security fixes for up to one year [^sa-2]. PITR up to 30 days; no incremental backups [^sa-7]. Backups to external storage, including Azure Blob [^sb-11]. Production needs a Commercial licence and a monthly usage report [^sa-6] | OpenTelemetry trace export (Jaeger in the Helm chart), metrics and health-check endpoints; Prometheus format not verified [^sb-11]. `spanner admin diagnostics create` [^sb-6] | None (self-managed); Cloud Customer Care support with the Commercial edition [^sb-5] | Not documented in the sources reviewed | Own team plus vendor support. **No SLA**: "Availability depends on your infrastructure and configuration" [^sa-7] |
| GraphDB | DBA; RDF skills | Official Helm [^ops38] | Backup/restore REST API incl. cloud backup to S3, Azure Blob, GCS [^vg5-49]; version-specific migration steps, no automatic revert [^vg5-50] | Prometheus-scrapable `/rest/monitor/*` endpoints [^vg5-51] | GraphDB Managed Evaluation (non-production SaaS) [^vg5-52] | AWS: Enterprise BYOL AMIs (x86, ARM) and Managed Evaluation [^vg5-53][^vg5-52]; Azure: Enterprise 12-core cluster listing [^vg5-54]; no GCP listing found | Vendor-assisted for EE cluster [^ops37] |
| ehgraph | Own team (Rust/K8s); single node | StatefulSet template plus NoETL lifecycle playbooks (deploy, backup, restore, status) [^ops43] | `ehgraph backup` / admin API to filesystem or GCS prefix; restore Job [^ops42][^ops43][^ops45]. Upgrade: `redeploy` lifecycle playbook (new image); no migration tool, on-disk files carry strict `format` markers so an older build refuses to open newer data (roll forward or restore a backup) [^vg5-1][^vg5-2] | Prometheus `/metrics` incl. backup lag [^ops43] | None | None | Own team only (no vendor) |

**Recommendations on operating model:**
- **HA, backup and metrics often need Enterprise.** Neo4j (online backup, Prometheus, clustering) [^ops4][^ops7][^ops8], Memgraph (HA, metrics) [^ops12][^ops17], NebulaGraph (data rebalance) [^ops1] and GraphDB (cluster) [^ops37] reserve these for paid editions. Budget an EE subscription, or a managed service, for any production HA requirement.
- **Graphs that fit one machine's RAM:** run a single self-managed node with the free edition and scheduled offline backups. This is a small own-team workload (Neo4j CE, Memgraph, FalkorDB, ArcadeDB, ehgraph).
- **About 1B edges or more with write scale-out:** only TigerGraph EE/Savanna [^ops30], NebulaGraph (static hash partitioning on vertex ID, `partition_num` fixed per space [^vg5-39][^vg5-40]; data rebalance is EE [^ops1]), JanusGraph on a distributed backend [^ops27], and Cosmos DB [^ops25] document native partitioning. Spanner (managed and Omni) splits data automatically by size and load [^sa-33]. Of these, JanusGraph carries the highest own-team burden. Neptune scales reads to 15 replicas and storage to 128 TiB with a single writer [^ops21][^ops22].
- **Spanner, like Neo4j (Aura / EE), comes as both a managed service and a self-managed build of the same engine** [^sb-7]. The self-managed build, Spanner Omni, runs on-premises, on AWS, on Azure or on Google Cloud [^sb-6][^sb-11]. It has no SLA, no built-in encryption at rest, and its production licence is by quote [^sa-7][^sa-5].
- **Default to managed** (AuraDB, Savanna, Memgraph Cloud, Neptune, Cosmos DB, managed Spanner) unless the team already runs JVM and distributed-storage operations. The cloud coverage differs: AuraDB runs on all three clouds; Memgraph Cloud on AWS only; Savanna on AWS only per its FAQ (GCP and Azure are listed as in progress) [^vg5-29]; the product page's "AWS, Azure, GCP" refers to cloud integrations, and Azure/GCP users are pointed to TigerGraph Cloud Classic [^ops10][^ops16][^ops32].
- **ehgraph is single-node and RAM-resident with no replication** [^ops42]. Its K8s/playbook tooling and Prometheus metrics suit an own-team, small-graph deployment. It is not a scale-out option today.
- **Before committing, confirm every marketplace listing above** with the vendor (listings were found by search on 2026-12-11; several Azure pages could not be opened, and no GCP Marketplace listing was found for any self-managed product here).

#### Sources for 1.4–1.6

[^ops1]: NebulaGraph 3.4.3, Load balance — https://docs.nebula-graph.io/3.4.3/8.service-tuning/load-balance/ (accessed 2026-12-10)
[^ops2]: NebulaGraph 3.8.0, Load balance — https://docs.nebula-graph.io/3.8.0/8.service-tuning/load-balance/ (accessed 2026-12-10)
[^ops3]: NebulaGraph 3.8.0, What is BR Community — https://docs.nebula-graph.io/3.8.0/backup-and-restore/nebula-br/1.what-is-br/ (accessed 2026-12-10)
[^ops4]: Neo4j Operations Manual, Clustering introduction — https://neo4j.com/docs/operations-manual/current/clustering/introduction/ (accessed 2026-12-10)
[^ops5]: Neo4j Operations Manual, Composite databases — https://neo4j.com/docs/operations-manual/current/database-administration/composite-databases/ (accessed 2026-12-10)
[^ops6]: Neo4j Operations Manual, Memory configuration — https://neo4j.com/docs/operations-manual/current/performance/memory-configuration/ (accessed 2026-12-10)
[^ops7]: Neo4j Operations Manual, Backup planning — https://neo4j.com/docs/operations-manual/current/backup-restore/planning/ (accessed 2026-12-10)
[^ops8]: Neo4j Operations Manual, Expose metrics — https://neo4j.com/docs/operations-manual/current/monitoring/metrics/expose/ (accessed 2026-12-10)
[^ops9]: Neo4j Operations Manual, Kubernetes — https://neo4j.com/docs/operations-manual/current/kubernetes/ (accessed 2026-12-10)
[^ops10]: Neo4j AuraDB — https://neo4j.com/cloud/platform/aura-graph-database/ (accessed 2026-12-10)
[^ops11]: Neo4j Operations Manual, Cloud deployments — https://neo4j.com/docs/operations-manual/current/cloud-deployments/ (accessed 2026-12-10)
[^ops12]: Memgraph, High availability — https://memgraph.com/docs/clustering/high-availability (accessed 2026-12-10)
[^ops13]: Memgraph, Replication — https://memgraph.com/docs/database-management/clustering/replication (accessed 2026-12-10)
[^ops14]: Memgraph, Storage memory usage — https://memgraph.com/docs/fundamentals/storage-memory-usage (accessed 2026-12-10)
[^ops15]: Memgraph Helm charts — https://github.com/memgraph/helm-charts (accessed 2026-12-10)
[^ops16]: Memgraph Cloud — https://memgraph.com/docs/memgraph-cloud (accessed 2026-12-10)
[^ops17]: Memgraph, Monitoring — https://memgraph.com/docs/database-management/monitoring (accessed 2026-12-10)
[^ops18]: FalkorDB, Operations — https://docs.falkordb.com/operations/ (accessed 2026-12-10)
[^ops19]: FalkorDB, Kubernetes support — https://docs.falkordb.com/operations/k8s-support.html (accessed 2026-12-10)
[^ops20]: FalkorDB home page — https://www.falkordb.com/ (accessed 2026-12-10)
[^ops21]: Amazon Neptune, Limits — https://docs.aws.amazon.com/neptune/latest/userguide/limits.html (accessed 2026-12-10)
[^ops22]: Amazon Neptune, DB clusters overview — https://docs.aws.amazon.com/neptune/latest/userguide/feature-overview-db-clusters.html (accessed 2026-12-10)
[^ops23]: Neptune Analytics, What is — https://docs.aws.amazon.com/neptune-analytics/latest/userguide/what-is-neptune-analytics.html (accessed 2026-12-10)
[^ops24]: Azure Cosmos DB for Apache Gremlin, Partitioning — https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/partitioning (accessed 2026-12-10)
[^ops25]: Azure Cosmos DB, Partitioning overview — https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning-overview (accessed 2026-12-10)
[^ops26]: Azure Cosmos DB for Apache Gremlin, Introduction — https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/introduction (accessed 2026-12-10)
[^ops27]: JanusGraph, Storage backends — https://docs.janusgraph.org/storage-backend/ (accessed 2026-12-10)
[^ops28]: JanusGraph, Monitoring — https://docs.janusgraph.org/operations/monitoring/ (accessed 2026-12-10)
[^ops29]: ArcadeDB documentation home — https://docs.arcadedb.com/ (accessed 2026-12-10)
[^ops30]: TigerGraph, Cluster and HA management — https://www.tigergraph.com/docs/tigergraph-server/current/cluster-and-ha-management/ (accessed 2026-12-10)
[^ops31]: TigerGraph, Comparison of editions — https://www.tigergraph.com/docs/tigergraph-server/current/intro/comparison-of-editions (accessed 2026-12-10)
[^ops32]: TigerGraph Savanna — https://www.tigergraph.com/savanna/ (accessed 2026-12-10)
[^ops33]: TigerGraph, Kubernetes — https://www.tigergraph.com/docs/tigergraph-server/current/kubernetes/ (accessed 2026-12-10)
[^ops34]: NebulaGraph Operator — https://github.com/vesoft-inc/nebula-operator (accessed 2026-12-10)
[^ops35]: Stardog, High Availability Cluster — https://docs.stardog.com/high-availability-cluster/ (accessed 2026-12-10)
[^ops36]: Stardog Helm charts (archived) — https://github.com/stardog-union/helm-charts (accessed 2026-12-10)
[^ops37]: GraphDB 11.0, Cluster basics — https://graphdb.ontotext.com/documentation/11.0/cluster-basics.html (accessed 2026-12-10)
[^ops38]: GraphDB Helm chart — https://github.com/Ontotext-AD/graphdb-helm (accessed 2026-12-10)
[^ops39]: LDBC SNB Interactive audited results — https://ldbcouncil.org/benchmarks/snb/interactive/ (accessed 2026-12-10)
[^ops40]: LDBC SNB BI audited results — https://ldbcouncil.org/benchmarks/snb/bi/ (accessed 2026-12-10)
[^ops41]: Our benchmark report, report-v1.md, Sections 1, 2.3, 3.1 and 3.3 (local file, accessed 2026-12-10)
[^ops42]: ehgraph wiki, Architecture.md (~/projects/ehgraph-wiki-sync, accessed 2026-12-10)
[^ops43]: ehgraph wiki, Operations.md (~/projects/ehgraph-wiki-sync, accessed 2026-12-10)
[^ops44]: ehgraph wiki, Images-and-Registry.md (~/projects/ehgraph-wiki-sync, accessed 2026-12-10)
[^ops45]: ehgraph wiki, Backups.md (~/projects/ehgraph-wiki-sync, accessed 2026-12-10)
[^ops46]: ehgraph LICENSE, Apache License 2.0 (~/projects/ehgraph-bench/LICENSE, accessed 2026-12-10)
[^ops47]: NebulaGraph 3.8.0, Job statements — https://docs.nebula-graph.io/3.8.0/3.ngql-guide/4.job-statements/ (accessed 2026-12-10)
[^sa-4]: Spanner Omni system requirements — https://docs.cloud.google.com/spanner-omni/system-requirements — accessed 2026-12-11
[^sb-5]: Spanner Omni editions overview — https://docs.cloud.google.com/spanner-omni/editions-overview — accessed 2026-12-11
[^sb-6]: Spanner Omni overview — https://docs.cloud.google.com/spanner-omni/overview — accessed 2026-12-11 (page last updated 2026-12-03)
[^sb-11]: Spanner Omni release notes — https://docs.cloud.google.com/spanner-omni/release-notes — accessed 2026-12-11 (page last updated 2026-12-03)
[^sb-16]: Work with Spanner Graph visualization tools and integrations — https://docs.cloud.google.com/spanner/docs/graph/visualization-integrations — accessed 2026-12-11


### 1.7 Illustrative 3-year TCO

> **ILLUSTRATIVE — NOT A QUOTE.** These figures are list prices fetched on 2026-12-10 (Spanner prices on 2026-12-11), multiplied by the stated assumptions. Real costs depend on workload sizing, negotiated discounts, reserved or committed-use pricing and support tiers. Every "by quote" licence has to be priced by the vendor. None of these numbers come from our benchmark, which tested only single-node Community/free editions, and no TigerGraph benchmark figures are used.

#### Reference deployments

| Ref | Graph | Raw size | Topology | Region | Availability target |
|---|---|---|---|---|---|
| **R1** Small HA production | ~50M nodes / 500M edges | ~200 GB | 3-node HA cluster or managed equivalent | 1 region (AWS us-east-1 / Azure East US / Google Cloud us-east1) | 99.9% |
| **R2** Large | ~1B edges | ~1–2 TB (1.5 TB used below) | Horizontal scale or large single nodes, HA | 1 region | 99.95% |

#### Assumptions (all are parameters, none are sourced facts)

| # | Assumption | Value |
|---|---|---|
| A1 | Hours | 730 h/month, 8,760 h/year, 36 months |
| A2 | Pricing basis | On-demand / pay-as-you-go list prices. No reserved instances, savings plans, committed-use or EDP discounts. No tax. |
| A3 | Egress / data transfer / cross-AZ traffic | Excluded |
| A4 | Stored size including indexes and overhead | 1.5 × raw: R1 = 300 GB, R2 = 2,250 GB |
| A5 | Backup / snapshot storage | Neptune and managed Spanner: 1 × stored size. Self-managed: 400 GB (R1) / 3,000 GB (R2) of EBS snapshots. Cosmos DB: default periodic backup (every 4 h, two copies kept) is free [^vg6-24] |
| A6 | Neptune Standard I/O rate (averaged over the year) | R1 2,000 I/O/s; R2 10,000 I/O/s |
| A7 | Cosmos DB provisioned throughput (standard, single-region write, manual) | R1 20,000 RU/s; R2 100,000 RU/s. Microsoft publishes no per-traversal RU cost (charges must be measured per request; `in()` traversals fan out across partitions), so adequacy is unproven [^vg6-23][^vg6-25] |
| A8 | Neo4j AuraDB Business Critical instance memory | R1 256 GB; R2 1,024 GB. The per-GB unit is instance memory: Aura compute is billed in GB-hours of RAM capacity, with a free storage quota of 2 × RAM and extra storage billed in GB-hours [^vg6-7]. R2's 2,250 GB stored exceeds the 2,048 GB quota; the overage is not modelled |
| A9 | Self-managed VM profiles | **S1** = 3 × r7i.4xlarge + 3 × 500 GB gp3. **S2a** (sharded: NebulaGraph, JanusGraph+Cassandra) = 6 × r7i.8xlarge + 6 × 1,200 GB gp3. **S2b** (full copy per node: ArcadeDB, Neo4j EE, Stardog, GraphDB) = 3 × r7i.16xlarge + 3 × 3,000 GB gp3. gp3 runs at baseline with no extra IOPS or throughput purchased. |
| A10 | Ops staffing (**ASSUMPTION, not sourced**) | Loaded cost $200,000 per SRE FTE per year. Self-managed (including Spanner Omni): 0.5 FTE (R1) and 1.0 FTE (R2). Managed services (including managed Spanner): 0.1 FTE (R1) and 0.2 FTE (R2). |
| A11 | Co-location | Control and query services (e.g. NebulaGraph metad/graphd, Cassandra for JanusGraph) run on the same VMs. No load balancer, monitoring or bastion costs. |
| A12 | Managed Spanner sizing (**ASSUMPTION, not sourced**) | R1 = 3 nodes (3,000 PU); R2 = 10 nodes (10,000 PU). Google publishes no graph-specific node sizing; storage is not the constraint (10 TiB per node [^sa-36]). Node price includes all replicas of the configuration [^sb-3]. Each extra node on Enterprise regional adds 1.23 × 8,760 = $10,775 per year ($32,324 over 3 years). Graph algorithms (Preview) are billed separately as Data Boost serverless processing units and are not modelled [^sb-4]. Inter-region replication charges fall under A3 and are excluded [^sb-3] |

#### Unit list prices used

| Item | Price | Region | Source (page date) |
|---|---|---|---|
| EC2 r7i.4xlarge / r7i.8xlarge / r7i.16xlarge (Linux, on-demand) | $1.0584 / $2.1168 / $4.2336 per hour (128 / 256 / 512 GiB) | us-east-1 | [^tco1] (published 2026-12-11T02:49Z) |
| EC2 r7g.4xlarge (Graviton alternative) | $0.8568 per hour | us-east-1 | [^tco1] |
| EBS gp3 storage / EBS snapshot | $0.08 / $0.05 per GB-month | us-east-1 | [^tco2] (published 2026-12-11) |
| Neptune Standard db.r8g.4xlarge / db.r8g.16xlarge | $2.208 / $8.832 per hour | us-east-1 | [^tco3] (published 2026-11-27) |
| Neptune I/O-Optimized db.r8g.4xlarge / db.r8g.16xlarge | $2.9808 / $11.9232 per hour | us-east-1 | [^tco3] |
| Neptune storage: Standard / I/O-Optimized | $0.10 / $0.225 per GB-month | us-east-1 | [^tco3] |
| Neptune I/O (Standard) | $0.20 per million requests ($0.0000002 each) | us-east-1 | [^tco3] |
| Neptune backup (snapshot) storage | $0.021 per GB-month | us-east-1 | [^tco3] |
| Cosmos DB provisioned throughput (standard) | $0.008 per 100 RU/s per hour | East US | [^tco4] (meter effective 2016-04-01) |
| Cosmos DB transactional storage | $0.25 per GB-month | East US | [^tco4] |
| Neo4j AuraDB Professional / Business Critical | $0.09 / $0.20 per GB-hour ($65 / $146 per GB-month). Storage, I/O, backup and data transfer are included. | Region not stated | [^tco5][^tco6] |
| TigerGraph Savanna Standard / Business Critical | $45 / $126 per GB-month, "US/Tier 1" | US / Tier 1 | [^tco9] |
| ArcadeDB support, Gold | $599 per server per month | n/a | [^tco13] |
| Managed Spanner compute, Enterprise / Enterprise Plus, regional | $1.23 / $1.71 per node-hour, all 3 replicas included | us-central1 / us-east1 (identical) | [^sb-3] (as served 2026-12-11) |
| Managed Spanner compute, Enterprise Plus, multi-region nam3 | $2.964 per node-hour | nam3 | [^sb-3] |
| Managed Spanner SSD storage: regional / nam3 | $0.30 / $0.42 per GiB-month | us-east1 / nam3 | [^sb-3] |
| Managed Spanner backup storage: regional / multi-region | ≈ $0.10 / ≈ $0.30 per GiB-month | us-east1 / nam3 | [^sb-3] |
| Managed Spanner committed use discounts (not applied, see A2) | 20% (1 year) / 40% (3 years) | all | [^sb-1] |
| Spanner Omni Commercial | Annual subscription per vCPU; no price list ("contact Google") | n/a | [^sa-5] |

#### R1 — Small HA production (~200 GB raw), per year and 3-year

| Option | Infra/service per year (arithmetic) | Licence per year | Ops staffing per year (A10) | 3-year total |
|---|---|---|---|---|
| Amazon Neptune Standard, 3 × db.r8g.4xlarge (1 writer + 2 replicas) | $71,076: instances 3 × 2.208 × 8,760 = 58,026 + storage 300 × 0.10 × 12 = 360 + I/O 2,000/s × 31.536M s / 1M × 0.20 = 12,614 + backup 300 × 0.021 × 12 = 76 [^tco3] | Included | 0.1 FTE = $20,000 | **$273,229** |
| Amazon Neptune I/O-Optimized, 3 × db.r8g.4xlarge | $79,221: 3 × 2.9808 × 8,760 = 78,335 + 300 × 0.225 × 12 = 810 + backup 76 [^tco3] | Included | $20,000 | **$297,663** |
| Azure Cosmos DB for Apache Gremlin, 20,000 RU/s | $14,916: 200 × 0.008 × 8,760 = 14,016 + 300 × 0.25 × 12 = 900 [^tco4]. Availability-zone or multi-region surcharges not modelled. | Included | $20,000 | **$104,748** (RU/s adequacy unproven, see A7) |
| Google Cloud Spanner Graph, managed Enterprise, regional us-east1, 3 nodes (A12) | $33,764: compute 3 × 1.23 × 8,760 = 32,324 + SSD storage 300 × 0.30 × 12 = 1,080 + backup 300 × 0.10 × 12 = 360 [^sb-3]. Regional 99.99% configuration [^sb-1] | Included | 0.1 FTE = $20,000 | **$161,293** (3-year CUD at $0.738/node-hour would cut compute to $19,395/yr [^sb-3]) |
| Google Cloud Spanner Graph, managed Enterprise Plus, multi-region nam3, 3 nodes (A12) | $80,486: 3 × 2.964 × 8,760 = 77,894 + 300 × 0.42 × 12 = 1,512 + backup 300 × 0.30 × 12 = 1,080 [^sb-3]. Adds cross-region DR, up to 99.999% [^sb-1] | Included | $20,000 | **$301,458** |
| Spanner Omni Commercial (self-managed) | Not costed. Omni's sizing rule (500 GB storage and 500 IOPS per vCPU, x86-64 only [^sa-4]) does not fit the S1 profile: 3 × 16 vCPU would need 24,000 GB of disk against S1's 1,500 GB, and the r7g variant is not a supported server CPU | By quote (annual per vCPU) [^sa-5] | 0.5 FTE = $100,000 | **By quote + infra (not costed) + $300,000** |
| Neo4j AuraDB Business Critical, 256 GB | $448,512: 256 × 0.20 × 8,760 [^tco5] (= 256 × 146 × 12 [^tco6]). Multi-zone, 99.95% SLA. | Included | $20,000 | **$1,405,536** |
| Neo4j AuraDB Professional | Does not meet R1: single-zone, no SLA, maximum 128 GB memory [^tco6] | — | — | n/a |
| TigerGraph Savanna Standard, 200 GB | $108,000: 200 × 45 × 12 [^tco9]. The pricing page does not define the GB basis and names this tier "Savanna" [^vg6-8]. The Savanna docs bill by workspace size per hour, with HA as an optional multiplier (2.8× for 3 replicas up to TG-8, 1.95× above) [^vg6-9]. Only Business Critical lists multi-zone and 99.95% uptime [^vg6-8]. | Included | $20,000 | **$384,000** |
| Self-managed OSS on S1: NebulaGraph CE, JanusGraph, ArcadeDB, FalkorDB (Sentinel), Memgraph CE (no automatic failover in CE [^tco14]) | $29,495: 3 × 1.0584 × 8,760 = 27,815 + gp3 1,500 × 0.08 × 12 = 1,440 + snapshots 400 × 0.05 × 12 = 240 [^tco1][^tco2] | $0 | 0.5 FTE = $100,000 | **$388,484** (r7g variant: infra $24,197/yr → $372,590) |
| ArcadeDB on S1 + Gold support | $29,495 (as above) | $21,564 support: 3 × 599 × 12 [^tco13] | $100,000 | **$453,176** |
| Neo4j EE (self-managed) on S1 | $29,495 | By quote [^tco5] | $100,000 | **By quote + $388,484** |
| Memgraph Enterprise on S1 | $29,495 | By quote ("price scales with memory capacity") [^tco7] | $100,000 | **By quote + $388,484** |
| NebulaGraph Enterprise on S1 | $29,495 | By quote [^tco8] | $100,000 | **By quote + $388,484** |
| TigerGraph Enterprise (self-managed) on S1 | $29,495 | By quote [^tco9] | $100,000 | **By quote + $388,484** |
| Stardog Enterprise on S1 | $29,495 | By quote [^tco10] | $100,000 | **By quote + $388,484** |
| GraphDB Enterprise on S1 | $29,495 | By quote [^tco11] | $100,000 | **By quote + $388,484** |

#### R2 — Large (~1B edges, 1.5 TB raw, 2,250 GB stored), per year and 3-year

| Option | Infra/service per year (arithmetic) | Licence per year | Ops staffing per year (A10) | 3-year total |
|---|---|---|---|---|
| Amazon Neptune Standard, 3 × db.r8g.16xlarge (single writer; scales reads only) | $298,444: 3 × 8.832 × 8,760 = 232,105 + 2,250 × 0.10 × 12 = 2,700 + I/O 10,000/s → 315,360M × 0.20 = 63,072 + backup 2,250 × 0.021 × 12 = 567 [^tco3] | Included | 0.2 FTE = $40,000 | **$1,015,332** |
| Amazon Neptune I/O-Optimized, 3 × db.r8g.16xlarge | $319,984: 3 × 11.9232 × 8,760 = 313,342 + 2,250 × 0.225 × 12 = 6,075 + 567 [^tco3] | Included | $40,000 | **$1,079,951** |
| Azure Cosmos DB for Apache Gremlin, 100,000 RU/s | $76,830: 1,000 × 0.008 × 8,760 = 70,080 + 2,250 × 0.25 × 12 = 6,750 [^tco4] | Included | $40,000 | **$350,490** (RU/s adequacy unproven, see A7) |
| Google Cloud Spanner Graph, managed Enterprise, regional us-east1, 10 nodes (A12; automatic splits scale writes [^sa-33]) | $118,548: 10 × 1.23 × 8,760 = 107,748 + 2,250 × 0.30 × 12 = 8,100 + backup 2,250 × 0.10 × 12 = 2,700 [^sb-3] | Included | 0.2 FTE = $40,000 | **$475,644** |
| Google Cloud Spanner Graph, managed Enterprise Plus, multi-region nam3, 10 nodes (A12) | $279,086: 10 × 2.964 × 8,760 = 259,646 + 2,250 × 0.42 × 12 = 11,340 + backup 2,250 × 0.30 × 12 = 8,100 [^sb-3] | Included | $40,000 | **$957,259** |
| Spanner Omni Commercial (self-managed) | Not costed (sizing rule as in R1 [^sa-4]) | By quote [^sa-5] | 1.0 FTE = $200,000 | **By quote + infra (not costed) + $600,000** |
| Neo4j AuraDB Business Critical, 1,024 GB (maximum 2 TB memory on AWS/GCP, 5 TB storage [^tco6]) | $1,794,048: 1,024 × 0.20 × 8,760 [^tco5] | Included | $40,000 | **$5,502,144** |
| TigerGraph Savanna Standard, 1,500 GB | $810,000: 1,500 × 45 × 12 [^tco9] (GB basis not defined on the pricing page; HA not included unless the docs' HA multiplier applies [^vg6-8][^vg6-9]) | Included | $40,000 | **$2,550,000** (Business Critical at $126: $6,924,000) |
| Self-managed sharded OSS on S2a: NebulaGraph CE, JanusGraph + Cassandra | $119,971: 6 × 2.1168 × 8,760 = 111,259 + gp3 7,200 × 0.08 × 12 = 6,912 + snapshots 3,000 × 0.05 × 12 = 1,800 [^tco1][^tco2] | $0 | 1.0 FTE = $200,000 | **$959,913** |
| ArcadeDB on S2b (full copy per node, Raft HA [^tco14]) | $121,699: 3 × 4.2336 × 8,760 = 111,259 + 9,000 × 0.08 × 12 = 8,640 + 1,800 | $0 ($21,564/yr with Gold support [^tco13]) | $200,000 | **$965,097** ($1,029,789 with Gold) |
| Memgraph CE / FalkorDB (in-memory) | Not costed. RAM must hold the 1.5–2 TB dataset, which is more than r7i.16xlarge (512 GiB) provides. No suitable instance was priced. No managed large-size list price exists: Memgraph Enterprise is by quote [^vg6-4] and FalkorDB Cloud above 8 GB is Enterprise tailored pricing [^vg6-5]. | $0 | $200,000 | not costed |
| Neo4j EE on S2b | $121,699 | By quote [^tco5] | $200,000 | **By quote + $965,097** |
| TigerGraph Enterprise on S2a | $119,971 | By quote [^tco9] | $200,000 | **By quote + $959,913** |
| NebulaGraph Enterprise on S2a | $119,971 | By quote [^tco8] | $200,000 | **By quote + $959,913** |
| Memgraph Enterprise | Infra not costed (see in-memory row) | By quote, priced on total memory [^tco7][^vg6-4] | $200,000 | **By quote + infra (not costed) + $600,000** |
| Stardog Enterprise on S2b | $121,699 | By quote [^tco10] | $200,000 | **By quote + $965,097** |
| GraphDB Enterprise on S2b | $121,699 | By quote [^tco11] | $200,000 | **By quote + $965,097** |

#### Notes

- **Staffing drives self-managed TCO.** At A10, staffing is 77% of the S1 3-year total ($300,000 of $388,484). Halving the FTE assumption changes the ranking against the managed services.
- **Community editions and HA.** Neo4j, Memgraph (automatic failover), GraphDB and Stardog put HA in paid editions. ArcadeDB and JanusGraph provide HA under Apache 2.0 [^tco14]. A $0-licence row therefore meets the R1/R2 HA requirement only for engines that ship free HA.
- **Published list prices.** Among the commercial products, only the managed tiers publish prices: Neo4j AuraDB [^tco5], TigerGraph Savanna [^tco9], managed Spanner [^sb-3] and FalkorDB Cloud ("from $350/8GB/month" Pro, Enterprise "tailored") [^tco12]. FalkorDB Cloud is not extrapolated to R1/R2: list prices stop at 8 GB (Startup from $73/1GB/month, Pro from $350/8GB/month) and larger deployments are Enterprise tailored pricing [^vg6-5]. Every self-managed enterprise licence is by quote [^tco5][^tco7][^tco8][^tco9][^tco10][^tco11], including Spanner Omni Commercial [^sa-5].
- **SLAs.** Neptune's SLA is 99.99% per month for Multi-AZ clusters (99.5% for single-AZ), so the multi-instance Neptune configurations meet both targets [^vg6-18]. Microsoft states 99.999% availability for multi-region Cosmos DB accounts [^vg6-19], but the single-region percentages that apply to the configurations above are published only in the downloadable Online Services SLA, which was not checked. Only AuraDB Business Critical's 99.95% was confirmed [^tco6]. Managed Spanner's documented percentages are 99.99% for regional configurations (Standard and Enterprise) and up to 99.999% for Enterprise Plus multi-region [^sb-1]; the SLA page itself could not be read [^sa-35]. Spanner Omni has no SLA [^sa-7].
- **Managed Spanner** is the lowest-cost managed option costed here that also passes F1 (Cosmos DB is lower but fails F1), but only under assumption A12. At R1 the Enterprise regional option ($161,293) is 59% of Neptune Standard ($273,229); at R2 ($475,644) it is 47% of Neptune Standard ($1,015,332). Because Spanner scales out writes [^sa-33], R2 is sized by node count, not by a larger single writer. If R2 needed 30 nodes rather than 10, compute alone would add 20 × $32,324 = $646,480 over 3 years. Validate node counts in the PoC (1.10).
- **ehgraph** is not costed. It is single-node with no HA [^tco14], so it does not meet R1/R2.

#### Sources for 1.7

[^tco1]: AWS EC2 on-demand price list (Linux, US East N. Virginia), JSON behind the EC2 pricing page: https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/US%20East%20(N.%20Virginia)/Linux/index.json
[^tco2]: AWS EBS price list JSON: https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ebs.json
[^tco3]: Amazon Neptune price list JSON (behind https://aws.amazon.com/neptune/pricing/): https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/neptune/USD/current/neptune.json
[^tco4]: Azure Retail Prices API, Azure Cosmos DB, eastus, Consumption: https://prices.azure.com/api/retail/prices?$filter=serviceName eq 'Azure Cosmos DB' and armRegionName eq 'eastus' and priceType eq 'Consumption'
[^tco5]: Neo4j pricing: https://neo4j.com/pricing/
[^tco6]: Neo4j AuraDB product page: https://neo4j.com/cloud/platform/aura-graph-database/
[^tco7]: Memgraph pricing: https://memgraph.com/pricing
[^tco8]: NebulaGraph pricing: https://www.nebula-graph.io/pricing
[^tco9]: TigerGraph pricing: https://www.tigergraph.com/pricing/
[^tco10]: Stardog pricing: https://www.stardog.com/pricing/
[^tco11]: GraphDB editions (redirected from ontotext.com): https://graphwise.ai/components/graphdb/
[^tco12]: FalkorDB pricing: https://www.falkordb.com/pricing/
[^tco13]: ArcadeDB pricing / support: https://arcadedb.com/pricing.html
[^tco14]: report-v1.md in this directory (HA and edition rows, with its own cited sources)


### 1.8 Engineering, extensibility and protocol comparison

**Key findings**

- **Languages and memory safety.** The candidates fall into three groups:
  - JVM: Neo4j, JanusGraph, ArcadeDB, Stardog and GraphDB. These are memory-safe, but heap, GC and page-cache tuning is the operator's job [^ea-1][^ea-3][^eb-45][^ec-1][^ec-20][^ec-43].
  - Native C++: Memgraph, NebulaGraph and the TigerGraph core. These have no GC and a small footprint, but no language-level memory safety [^ea-31][^ea-33][^eb-1][^eb-5][^eb-27].
  - Rust: ehgraph, and FalkorDB from 6.x. FalkorDB 6.x still links C libraries (GraphBLAS, LAGraph, RediSearch), and its C 4.x line is still released in parallel [^ed-2][^ea-58][^ea-61][^ea-63].
  
  Neptune, Cosmos DB and Spanner do not disclose their implementation [^ed-18][^ed-37]. For Spanner, Google states only that managed Spanner and Spanner Omni "share the same distributed database engine", with Paxos replication and TrueTime (hardware clocks when managed, a software-defined TrueTime API on Omni) [^sb-7][^sb-3].
- **Memory safety did not prevent serious flaws.** JVM engines still produced critical logic and authentication flaws:
  - ArcadeDB published 65 advisories in Apr–Dec 2026 (7 critical), so only ≥ 26.12.1 is acceptable [^ec-4][^ec-5].
  - GraphDB needs ≥ 11.5.2 for GDB-SA-2026-001 [^ec-41].
  
  Memgraph and FalkorDB publish no `SECURITY.md` and no GitHub advisories [^ea-34][^ea-63][^ea-65].
- **Engine health.**
  - Active, with releases since mid-November 2026: Neo4j, Memgraph, FalkorDB, TigerGraph, ArcadeDB, Stardog and GraphDB [^ea-6][^ea-37][^ea-61][^eb-28][^ec-2][^ec-19][^ec-41].
  - Stalled: open-source NebulaGraph. Its last release was 3.8.0 (2024-05-17), and its 3.x drivers last shipped in October 2024 [^eb-1][^eb-9].
  - Frozen: the Cosmos DB Gremlin surface. Its drivers are pinned to TinkerPop 3.4.13 (2022), against 3.8.3 upstream [^ed-37][^ed-39][^ed-20].
  - Slow: JanusGraph, which had a two-year gap between 1.1.0 and 1.2.0 [^eb-47].
  - New and moving fast: Spanner Omni went GA on 2026-09-30 and has had several releases and patches since, the latest in late November 2026. Spanner client libraries released in November and December 2026 [^sb-11][^sb-13].
- **Archived and deprecated parts to plan around:**
  - FalkorDB removed Bolt in 4.20.0 [^ea-84].
  - Memgraph's `mage` repository is archived; MAGE has been part of `memgraph/memgraph` since 3.8.0 [^ea-39][^ea-40].
  - Neo4j deprecated its HTTP API and archived `neo4j-streams` [^ea-20][^ea-19].
  - Stardog ML is to be removed in 13 [^ec-31].
  - GraphDB's Solr connector is to be removed in 12 [^ec-41].
  - Neptune's `gremlin-java-sigv4` is deprecated and archived [^ed-28].
  - Spanner's java-spanner, java-spanner-jdbc, python-spanner and nodejs-spanner repositories are archived. Java and Python moved to Google's monorepos; the Node location was not verified [^sb-13].
- **Algorithms: the open-source vs commercial split varies widely.**
  - Broad built-in sets with no paid tier: ArcadeDB (about 70 `algo.*` procedures) and FalkorDB [^ec-8][^ea-79].
  - Gated: Neo4j GDS Community is capped at 4 cores and 3 models [^ea-21]. Memgraph's dynamic algorithms are Enterprise-only [^ea-51]. NebulaGraph moves algorithms to Enterprise 5.x, and its open-source Spark library last released in 2024 [^eb-21][^eb-17].
  - Spark-only: Stardog and JanusGraph [^ec-28][^eb-56].
  - None: ehgraph and Cosmos DB [^ed-11][^ed-37].
  - Managed only and still Preview: Spanner Graph algorithms, run as `CALL` in GQL on Data Boost compute. Spanner Omni does not support them [^sb-4][^sb-7].
  - Roadmaps: only FalkorDB publishes an algorithm roadmap (Leiden/Louvain, A* and CCH being ported to 6.x) [^ea-58].
- **Extension isolation is weak almost everywhere.** User code runs in-process and unsandboxed in:
  - Neo4j procedures (allowlist default `*`) [^ea-24];
  - Memgraph native modules, which can crash the server [^ea-33];
  - NebulaGraph `.so` UDFs (`enable_udf=true` in the shipped config) [^eb-22];
  - JanusGraph Groovy scripts [^eb-58];
  - Stardog and GraphDB Java plugins [^ec-34][^ec-54].
  
  Bounded exceptions: ArcadeDB's locked-down GraalVM JavaScript [^ec-10], FalkorDB's read-only QuickJS UDFs [^ea-81] and Memgraph's out-of-process auth modules [^ea-55]. Neptune, Cosmos DB and ehgraph run no user code [^ed-32][^ed-37][^ed-11]. Only JanusGraph documents pluggable storage [^eb-48].
- **Client wire security: plaintext by default in every self-hosted product.**
  - Neo4j ships with Bolt TLS off and plain HTTP on [^ea-29][^ea-27].
  - Memgraph, NebulaGraph, JanusGraph and FalkorDB (nopass Redis default user) also start without authentication [^ea-43][^eb-24][^eb-59][^ea-82].
  - ArcadeDB's `OPTIONAL` TLS modes can send passwords in clear [^ec-11].
  - ehgraph has no TLS at all [^ed-11].
  
  Only the managed services are TLS-only (Neptune, Cosmos DB, managed Spanner) [^ed-36][^ed-48][^sb-7]. Spanner Omni's docs make TLS 1.3 for clients and mTLS between servers mandatory ("You must configure"), and Omni supports client-certificate authentication [^sa-7][^sa-29]. Client mTLS is available in Neo4j, JanusGraph, FalkorDB (via Redis) and GraphDB (Enterprise only) [^ea-29][^eb-58][^ea-86][^ec-58]. TigerGraph's mTLS arrives with 4.3.0, still at RC [^eb-44][^eb-30]. Client mTLS is absent or undocumented for Memgraph, NebulaGraph, Stardog, Neptune and Cosmos DB; ArcadeDB documents mTLS only for HA Raft, not client listeners [^ea-56][^eb-26][^ed-33][^ed-48][^ec-7].
- **Wire performance.** Binary protocols are available from most self-hosted engines: Bolt, RESP with pipelining, GraphBinary and gRPC [^ea-30][^ea-87][^eb-58][^ec-13]. TigerGraph, GraphDB and Neptune Analytics are HTTP-only; Stardog is too, apart from its optional BI Server (MySQL wire, off by default) [^eb-43][^ec-36][^ec-38][^ed-34]. Cosmos DB is text GraphSON v2 only [^ed-37]. Spanner uses gRPC (managed also offers REST; Omni is gRPC only) [^sb-7].
  - ehgraph's ~40 ms Bolt stall, measured in the 2026-12-09 runs, was a `TCP_NODELAY` bug fixed by PR #35. The revision 6 rerun on `e53f879` measured Bolt point reads at 0.12 ms p50 (amd64, size S), against 41.1 ms before the fix; the Bolt run at size M was OOM-killed (§3.9) [^ed-17][^ed-16][^r6-1].

**Languages, library health and algorithms**

| Product | Implementation language & runtime | Memory-safety profile | Engine & library health | Graph algorithms (OSS vs commercial) |
|---|---|---|---|---|
| **ehgraph** | Rust (native, Tokio async); Python/Shell for tooling only | Memory-safe Rust; unsafe seen only for libc::flock (partial check); 237 locked crates; no cargo-audit in CI; no advisories published | Active, pre-1.0: v0.1.0, no releases, not on crates.io; Bolt TCP_NODELAY fix merged 2026-12-10, write-path and conflict-check PRs #37–#41 merged 2026-12-12/13; uses official Neo4j drivers | None beyond shortestPath/allShortestPaths and variable-length paths; CALL procedures TODO; single Apache-2.0 edition; no algorithm roadmap [^ed-1][^ed-2][^ed-3][^ed-4][^ed-5][^ed-6][^ed-7][^ed-8][^ed-9][^ed-11][^ed-12][^ed-13][^ed-14][^ed-15][^ed-16][^ed-17][^r6-3][^r6-6] |
| **Neo4j** | Java + Scala (JVM); Enterprise components closed-source | Memory-safe JVM; large Maven dependency tree; Trust Center disclosure route; no GitHub advisories | Active: monthly 2026.x tags (2026.11.0), 5.26.35 LTS patched; all official drivers, APOC, GDS, Kafka/Spark connectors released Oct-Dec 2026; neo4j-streams archived; HTTP API deprecated (Query API replaces it) | Separate GDS plugin: centrality, community, similarity, path finding, embeddings, link prediction, ML pipelines; Community capped at 4 cores and 3 models, Enterprise unlimited (licence key); no public roadmap found [^ea-1][^ea-2][^ea-3][^ea-4][^ea-5][^ea-6][^ea-7][^ea-8][^ea-9][^ea-10][^ea-11][^ea-12][^ea-13][^ea-14][^ea-15][^ea-16][^ea-19][^ea-20][^ea-21][^ea-22][^ea-23][^ea-24][^ea-25][^ea-26][^ea-27][^ea-28][^ea-29][^ea-30] |
| **Memgraph** | C++ (native), Python and Rust for modules | Not memory-safe (C++); native modules can crash the server; no SECURITY.md, no GitHub advisories; FIPS image available | Active: v3.15.0 (2026-12-09), frequent releases; MAGE repo archived (merged into memgraph/memgraph from 3.8.0); mgcxx archived; pymgclient/mgclient/GQLAlchemy active; nodemgclient stale since 2023 | Built-in BFS/DFS/weighted and K shortest paths; MAGE modules: centrality, Louvain/Leiden, similarity, node2vec, GNN/TGN, cuGraph; dynamic (*_online) algorithms Enterprise-only; no public roadmap documented [^ea-31][^ea-32][^ea-33][^ea-34][^ea-35][^ea-36][^ea-37][^ea-38][^ea-39][^ea-40][^ea-41][^ea-42][^ea-43][^ea-44][^ea-50][^ea-51][^ea-52][^ea-53][^ea-54][^ea-55][^ea-56][^ea-57] |
| **FalkorDB** | Rust (6.x engine) with C deps (GraphBLAS, LAGraph, RediSearch); 4.x line is C; Redis/Valkey module | Rust core memory-safe outside unsafe/FFI; C dependencies and host Redis/Valkey process; fuzzing in repo; no SECURITY.md, no GitHub advisories | Very active: 6.2.1 (Rust, 2026-11-24) and 4.24.0 (C, 2026-12-10) in parallel; clients active, Java/Rust clients pre-1.0; falkordb-rs-next-gen archived | Built-in algo.*: BFS, SPpath, SSpath, MSF (A* is listed in the docs but has not shipped in a release), PageRank, betweenness, harmonic, WCC, CDLP, MaxFlow; no edition split; Leiden/Louvain, A*, CCH being ported to 6.x (release notes) [^ea-58][^ea-59][^ea-60][^ea-61][^ea-62][^ea-63][^ea-64][^ea-65][^ea-66][^ea-67][^ea-68][^ea-69][^ea-72][^ea-73][^ea-79][^ea-80][^ea-81][^ea-82][^ea-83][^ea-84][^ea-85][^ea-86][^ea-87] |
| **NebulaGraph** | C++ (native; fbthrift RPC) | C++: native memory control, no language-level memory safety; no published GitHub advisories | OSS stalled: last release 3.8.0 (2024-05-17), 5 commits since 2025; 3.x drivers last released Oct 2024; 5.x (Enterprise, gRPC) drivers active 2026; nebula-graph/nebula-storage archived | OSS: separate Spark GraphX nebula-algorithm (centrality, community, paths, Jaccard, Node2Vec), last release 2024; EE 5.x: built-in algorithms (not publicly inspectable) [^eb-1][^eb-3][^eb-4][^eb-5][^eb-6][^eb-7][^eb-9][^eb-10][^eb-11][^eb-12][^eb-19][^eb-20][^eb-21][^eb-22][^eb-23][^eb-24][^eb-25][^eb-26] |
| **TigerGraph** | C++ core (GSE/GPE) plus bundled Kafka, ZooKeeper, etcd, Go, NGINX | C++ core, not publicly inspectable; large bundled third-party footprint; CVEs listed inline in release notes; remediation SLAs 30/90/180 days | Active: 4.2.7 LTS (2026-12-07), 4.3.0-rc2 (2026-10-20); pyTigerGraph 2.0.5, MCP and GraphRAG active; algorithm repo last release v3.9 (2023) | Separate open GSQL GDS library (50+; centrality, community, paths, similarity, link prediction, classification, FastRP); vector search in all editions; edition split for algorithms not documented [^eb-27][^eb-28][^eb-29][^eb-30][^eb-31][^eb-32][^eb-33][^eb-34][^eb-35][^eb-36][^eb-37][^eb-38][^eb-39][^eb-40][^eb-41][^eb-42][^eb-43][^eb-44] |
| **JanusGraph** | Java (JVM; Gremlin Server) | Managed JVM (memory-safe language); large dependency tree (TinkerPop, Groovy, backend clients); no published GitHub advisories | Active but slow cadence: 1.2.0 (Oct 2026) after 1.1.0 (Nov 2024); TinkerPop 3.8.3 active; janusgraph-python/-dotnet last released Jan 2025; janusgraph-docker archived (moved into main repo) | No own library; TinkerPop OLAP vertex programs (PageRank, PeerPressure, ConnectedComponent, ShortestPath) via SparkGraphComputer; no similarity/embeddings/vector; no EE [^eb-5][^eb-45][^eb-46][^eb-47][^eb-48][^eb-49][^eb-50][^eb-51][^eb-52][^eb-53][^eb-54][^eb-56][^eb-57][^eb-58][^eb-59] |
| **ArcadeDB** | Java (JVM); embeddable or server | JVM memory-safe; 65 GitHub advisories in Apr-Dec 2026 (7 critical, logic/auth flaws incl. unauthenticated Redis/Mongo wire access, Gremlin Groovy RCE); fixed by 26.12.1 | Active: 26.12.1 (8 Dec 2026), roughly monthly releases, daily commits; Python driver, Helm, docs active; only legacy arcade-data archived | Built in, single Apache-2.0 edition (no EE): ~70 algo.* procedures (pathfinding, centrality incl. PageRank, community, similarity/link prediction, Node2Vec/FastRP/GraphSAGE/HashGNN) plus CSR Graph OLAP engine; no public feature roadmap [^ec-1][^ec-2][^ec-3][^ec-4][^ec-5][^ec-6][^ec-7][^ec-8][^ec-9][^ec-10][^ec-11][^ec-12][^ec-13][^ec-14][^ec-15][^ec-16][^ec-17][^ec-18] |
| **Stardog** | JVM (Java 21 since 12.0.0); closed source, internals not publicly inspectable | JVM memory-safe plus custom off-heap memory manager (not inspectable); large bundled dependency set (12.2.4 patched ZooKeeper, Netty, Undertow, Log4j, Jackson, Jena CVEs); no vendor advisory page found | Active: 12.2.4 (8 Dec 2026); pystardog 0.22.0 (Nov 2026), stardog.js v10.1.0 (Jul 2026), kube-stardog-stack v1.4.0 (Nov 2026); old helm-charts and graviton archived; ML deprecated (removal planned for 13) | In-engine SPARQL PATHS (shortest/all/cyclic); PageRank, label propagation, CC/SCC, triangle count only via separate Spark connector; similarity search deprecated; edition split not stated [^ec-19][^ec-20][^ec-21][^ec-22][^ec-23][^ec-24][^ec-25][^ec-26][^ec-27][^ec-28][^ec-29][^ec-30][^ec-31][^ec-32][^ec-33][^ec-34][^ec-35][^ec-36][^ec-37][^ec-38][^ec-39][^ec-40] |
| **GraphDB** | Java (JVM, JDK 21 only for GraphDB 11); closed-source engine; open Workbench (JS/TS) and RDF4J fork | JVM memory-safe; on-heap page cache/entity pool (GC-sensitive); vendor CVE page; GDB-SA-2026-001 critical auth-secret derivation fixed in 11.5.2, MCP security-context flaw fixed in 11.5.3 | Active: 11.5.3 (17 Nov 2026), monthly patch cadence; GraphDB 12 docs not yet published; graphdb-helm v12.7.3 (Nov 2026); graphdb.js last release v4.0.0 (Aug 2025) but repo active; Solr connector deprecated, RDF Priming removed | Built-in plugins: path search (shortest/all/distance/cycle), RDF Rank, Random-Indexing similarity, experimental vector Retrieval connector; no community/centrality suite; edition for these not stated (Free limited to single core / 2 queries) [^ec-41][^ec-42][^ec-43][^ec-44][^ec-45][^ec-46][^ec-47][^ec-48][^ec-49][^ec-50][^ec-51][^ec-52][^ec-53][^ec-54][^ec-55][^ec-56][^ec-57][^ec-58][^ec-59][^ec-60][^ec-61][^ec-62][^ec-63][^ec-64][^ec-65] |
| **Amazon Neptune (Database and Analytics)** | Not publicly disclosed (closed-source managed service) | Not publicly inspectable; AWS-patched, forced upgrades at engine EOL | Active: engine 1.5.0.1 (2026-11-12), TinkerPop 3.8 clients; neptune-gremlin-client v5.0.0 (2026-12-08), graph-explorer v3.3.2 (2026-11-10); gremlin-java-sigv4 archived/deprecated; JDBC driver stale since 2024-03 | Analytics: 25+ built-in (pathfinding, centrality, similarity, community, HNSW vector) as openCypher procedures; Database: none built in, Neptune ML (GNN, KG embeddings); managed only, no OSS/EE split [^ed-18][^ed-19][^ed-20][^ed-21][^ed-22][^ed-23][^ed-24][^ed-25][^ed-26][^ed-27][^ed-28][^ed-29][^ed-30][^ed-31][^ed-32][^ed-33][^ed-34][^ed-35][^ed-36] |
| **Azure Cosmos DB for Apache Gremlin** | Not publicly disclosed (closed-source managed service) | Not publicly inspectable; Microsoft-patched, no user-visible engine versions | Service live, Gremlin surface frozen: drivers pinned to TinkerPop 3.4.13 (2022-01) vs 3.8.3 (2026-11); docs steer to Fabric Graph/NoSQL; gremcos, graph bulk-executor sample and Spark 2.4 connector archived | None built in; 'computer methods' via Spark connector; Fabric Graph (GQL) for analytics; no OSS/EE split [^ed-20][^ed-37][^ed-38][^ed-39][^ed-40][^ed-41][^ed-42][^ed-43][^ed-44][^ed-45][^ed-46][^ed-47][^ed-48] |
| **Google Cloud Spanner Graph (managed and Spanner Omni)** | Not publicly disclosed (closed source). Managed and Omni "share the same distributed database engine"; Paxos replication; TrueTime from hardware clocks when managed, software-defined on Omni [^sb-7][^sb-3] | Not publicly inspectable. Managed: Google-patched, updates without downtime [^sb-7]. Omni: operator-patched; LTS 2026.r4-lts gets security fixes for up to one year [^sa-2] | Active: Omni GA 2026-09-30, 2026.r5 (2026-10-29), patches 2026.r4-lts.3 (2026-11-20) and 2026.r5.2 (2026-11-22) [^sb-11]. Clients: Python 3.72.3 (2026-12-10), Go 1.96.2 (2026-11-22), PGAdapter 0.57.1 (2026-12-11), spanner-graph-notebook 1.1.12 (2026-11-30); java-spanner, python-spanner and nodejs-spanner archived; Java and Python moved to monorepos, Node location not verified [^sb-13] | Managed: Spanner Graph algorithms, **Preview**, Enterprise editions, `CALL` in GQL (e.g. WeaklyConnectedComponents), billed as Data Boost SPUs [^sb-4]. Paths: quantified patterns, WALK/ACYCLIC/TRAIL modes, `ANY SHORTEST` [^sb-10]. Vector (KNN/ANN) and full-text search in graph queries, managed and Omni [^sb-8]. Omni: no scale-up graph algorithms [^sb-7] |

**Extensibility and client protocols**

| Product | Pluggability | Extension languages & isolation | Client protocols | Wire security | Wire performance |
|---|---|---|---|---|---|
| **ehgraph** | None: no UDF/procedures, fixed custom log storage, built-in bearer-token auth; embeddable as a Rust crate | No in-engine user code; embedded mode shares the host process | MCP JSON-RPC over HTTP; HTTP tools / POST /v1/cypher; Neo4j Query API v2 shape; Bolt 5.0/4.4 (optional) | No native TLS/mTLS on any listener; bearer tokens in plaintext; adequate only on loopback or behind a TLS proxy/mesh | Bolt binary and pipelined; HTTP/JSON request/response; Bolt ~40 ms stall (#33) fixed by PR #35; re-measured on `e53f879`: Bolt point read 0.12 ms p50 and single Cypher write 1.55 ms p50 (amd64, size S); Bolt at size M OOM-killed during single writes (§3.9) |
| **Neo4j** | Java/JVM procedures and functions (JAR in plugins); Enterprise auth-plugin SPI; no pluggable storage, index or protocol backends | In-process in the server JVM, no sandbox; allowlist (default *) and 'unrestricted' opt-in only | Bolt (TCP/WebSocket, 7687); HTTP/HTTPS Query API (JSON); HTTP transactional API (deprecated) | Adequate when tls_level=REQUIRED, HTTP disabled, client_auth=REQUIRE where possible; concern: Bolt TLS off and plain HTTP on by default; Community has no RBAC | Binary PackStream with lazy streaming and driver pooling; HTTP/JSON slower (not measured); report: 0.31 ms point p50, 38,918 ops/s at 32 clients (probably client-limited) |
| **Memgraph** | Query modules in C, C++, Python, Rust; external auth modules (Enterprise); three built-in storage modes; no pluggable storage or index backend | Query modules in-process, no sandbox (crash risk); auth modules out-of-process over pipes | Bolt 1/4.0/4.1/4.3/5.2 (TCP 7687); Bolt over WebSocket (plaintext only); Monitoring WebSocket (7444); Metrics HTTP (Enterprise) | Adequate when Bolt cert/key set (then plaintext refused), users created, monitoring port firewalled; concerns: plaintext and no auth by default, no Bolt mTLS, RBAC Enterprise-only | Binary Bolt, Neo4j drivers handle pooling/streaming; report: lowest arm64 point p50 (0.083 ms), 36,776 ops/s at 32 clients (amd64) |
| **FalkorDB** | JavaScript UDFs (QuickJS, read-only); no pluggable storage, index or auth; host can load other Redis modules | UDFs in-process (embedded QuickJS, heap/stack caps); no sandbox statement; gate GRAPH.UDF via ACL | RESP (Redis/Valkey); Bolt: removed in 4.20.0; BOLT_PORT unused in 6.x (docs still say experimental) | Adequate when host runs TLS-only with tls-auth-clients yes, default user disabled, graph-scoped ACLs; concerns: plaintext and nopass default user, no LDAP/SSO | RESP with client pipelining; RESULTSET_SIZE cap 10,000 default; report: highest 32-client throughput (71,205 ops/s amd64) |
| **NebulaGraph** | C++ .so UDFs (dlopen); fixed RocksDB storage; external Elasticsearch 7.x full-text; compiled-in auth types (password/ldap/cloud) | In-process, unsandboxed native UDFs in graphd (enable_udf default false in code, true in shipped conf) | fbthrift binary RPC (3.x); gRPC (5.x drivers); HTTP gateway (stale) | Adequate when enable_authorize=true and enable_ssl=true; defaults are plaintext and auth off; client-cert verification not documented on 3.8 SSL page | Binary RPC with session/connection pools; measured p99 at 32 clients highest of seven (63.6 ms amd64) |
| **TigerGraph** | C++ query UDFs (admin-only install, source scanned); storage/index not pluggable; no custom auth plugin API | UDF process placement not documented; native code, no sandbox beyond source scan | REST++/GSQL over HTTP(S) via NGINX (14240/443); JDBC (over REST++) | Adequate on Enterprise/Savanna with auth + Nginx TLS (TLS 1.3 default); mTLS from 4.3.0, still RC (pyTigerGraph unsupported); Community has no TLS | HTTP/JSON; pyTigerGraph may be slower than direct REST; async client class; not benchmarked |
| **JanusGraph** | Pluggable storage (Cassandra, ScyllaDB, HBase, Bigtable, BerkeleyDB JE) and index (Elasticsearch/OpenSearch, Solr, Lucene); TinkerPop Authenticator/Authorizer plugins; Groovy/Java extensions | In-process, unsandboxed by default: remote Groovy script execution; SimpleSandboxExtension optional and incomplete | Gremlin WebSocket (GraphBinary/GraphSON, 8182); Gremlin HTTP | Adequate with ssl.enabled=true (+needClientAuth), an authenticator, authorizer or sandbox; shipped config is plaintext, no auth, 0.0.0.0 | Binary GraphBinary over WebSocket with batched result streaming and client pools; measured 22,769 ops/s at 32 clients (amd64 M; 5,629 ops/s in the 2026-12-09 runs) |
| **ArcadeDB** | UDFs in SQL/JS/openCypher/Java; Java server plugins (all wire protocols are plugins); no pluggable storage/index or auth backends documented | JS in-process but GraalVM-locked (no IO, no polyglot, needs updateSecurity); Java functions/plugins in-process, unsandboxed | HTTP/JSON; gRPC; Bolt v3-5.4; PostgreSQL wire; MongoDB wire; Redis RESP; MCP | Adequate when configured: >=26.12.1, unused plugins off, ssl.enabled, bolt/postgres ssl=REQUIRED, grpc/redis TLS on, ha.tls for Raft; all listeners plaintext by default, OPTIONAL modes leak credentials | Binary gRPC (HTTP/2 streaming) and Bolt available; report measured via HTTP/JSON (shortest path 0.63 ms p50 amd64) |
| **Stardog** | Java SPARQL functions, aggregates, HTTP server services; SPARQL stored functions; JDBC drivers for virtual graphs; no pluggable storage/index/auth SPI documented | Java extensions loaded from server classpath, in-process, unsandboxed | HTTP (SPARQL protocol, admin, GraphQL; SNARL Java API over HTTP); BI Server MySQL wire protocol (off by default) | Adequate when configured: --require-ssl, BI server off or sslMode=REQUIRED, default admin/admin replaced; plaintext HTTP by default; client mTLS not documented | HTTP with streamed SPARQL results; no general-purpose binary protocol; not measured (licence) |
| **GraphDB** | Java Plugin API, JavaScript SPARQL functions, connectors (Lucene/ChatGPT all editions; Elasticsearch/OpenSearch/Kafka EE); no pluggable storage or auth SPI documented | Java plugins loaded via service discovery into server (in-process, no sandbox documented); JS functions JVM-hosted, no sandbox documented | RDF4J REST / SPARQL 1.1 over HTTP; GraphQL over HTTP; JDBC (Calcite) over HTTP, read-only; MCP streamable HTTP; cluster Raft RPC/gRPC (7300) | Adequate when configured: >=11.5.2 with explicit graphdb.auth.token.secret, HTTPS on, security on, MCP anonymous access off; plaintext by default; X.509/mTLS Enterprise-only | HTTP only for clients with streamed SPARQL results; Free concurrency cap dominates; not measured (licence) |
| **Amazon Neptune (Database and Analytics)** | None: no UDFs/procedures, no Gremlin lambdas or Groovy; storage, index and IAM auth fixed | No user code in engine (n/a) | Gremlin WebSocket (GraphBinary/GraphSON); Gremlin HTTPS REST; openCypher Bolt (TCP); openCypher HTTPS; SPARQL 1.1 HTTPS; Analytics ExecuteQuery HTTPS (openCypher only) | TLS-only (≥1.2, 1.3 from 1.3.2.0); adequate for production when IAM DB auth (SigV4) is enabled and access is VPC-restricted; no mTLS; IAM auth optional | Binary Bolt and GraphBinary over pooled long-lived connections; HTTPS/JSON per request; Bolt max 1,000 conns, 20-min idle close; Gremlin sessions 10 min; not measured |
| **Azure Cosmos DB for Apache Gremlin** | None for Gremlin: no lambdas, no bytecode, no stored procedures/UDFs documented; storage, indexing, auth fixed | No user code in engine (n/a) | Gremlin Server protocol over WSS :443 (GraphSON v2 JSON only) | TLS-only (min 1.2, 1.3 enabled since 2025-03-31); account-key auth inside TLS; no mTLS, no per-user identity; adequate when keys are vaulted and rotated and private endpoints are used | Text JSON (GraphSON v2), no GraphBinary/bytecode; breadth-first execution; 30-min idle close; RU-metered; not measured |
| **Google Cloud Spanner Graph (managed and Spanner Omni)** | Graphs defined over existing tables with `CREATE PROPERTY GRAPH`, no data migration; SQL views can back nodes and edges [^sb-9][^sb-8]. No pluggable storage, index or auth documented. ML functions and `MODEL` DDL are managed only [^sa-7] | No in-engine user code documented | GQL ("an extension of GoogleSQL that implements the ISO GQL standard") with SQL interoperability; openCypher not supported (mapping reference only) [^sb-8]. Graph is **GoogleSQL only, not the PostgreSQL dialect** [^sb-2]. Managed: gRPC and REST; Omni: gRPC only [^sb-7]. Client libraries in many languages (Omni: Java, Go, Python) [^sb-13][^sb-7]. PGAdapter (PostgreSQL wire) exists but not for graph [^sb-14]. LangChain graph store and Graph QA [^sb-12] | Managed: TLS enforced by Google, IAM auth [^sb-7]. Omni: TLS 1.3 client-server and mTLS server-server, password (OPAQUE) or client-certificate auth; TLS/mTLS in the Developer edition since 2026.r4-lts [^sb-7][^sb-11] | Binary gRPC; multiplexed sessions on by default, multiple gRPC channels with dynamic pooling [^sb-15]; not measured |

Full per-product detail, with sources, is in Section 4.2. All facts were checked against primary sources on 2026-12-11; closed-source internals are marked "not publicly inspectable". Spanner Graph rows were checked against primary sources on 2026-12-11.

#### Sources for 1.8

Footnotes for the other products in Section 1.8 are defined with Section 4.2. Spanner Graph sources first used here:

[^sb-9]: Spanner Graph overview — https://docs.cloud.google.com/spanner/docs/graph/overview — accessed 2026-12-11
[^sb-10]: Work with paths (Spanner Graph) — https://docs.cloud.google.com/spanner/docs/graph/work-with-paths — accessed 2026-12-11
[^sb-12]: Build LLM-powered applications using LangChain (Spanner) — https://docs.cloud.google.com/spanner/docs/langchain — accessed 2026-12-11
[^sb-14]: PGAdapter overview — https://docs.cloud.google.com/spanner/docs/pgadapter — accessed 2026-12-11
[^sb-15]: Sessions (Spanner) — https://docs.cloud.google.com/spanner/docs/sessions — accessed 2026-12-11

### 1.9 Overall findings, recommendations and headline measured results

**Bottom line.** No single graph database is "best" across all workloads. The candidates divide into clear groups:

- **Distributed native graph engines:** TigerGraph and NebulaGraph.
- **Single-writer clustered property-graph engines:** Neo4j, Memgraph, ArcadeDB and FalkorDB.
- **RDF/semantic stores:** Stardog and GraphDB.
- **A graph layer on a distributed key-value store:** JanusGraph.
- **Cloud-managed services:** Amazon Neptune and Azure Cosmos DB for Apache Gremlin.
- **A graph layer on a distributed relational database, managed or self-managed:** Google Cloud Spanner Graph. It is managed on Google Cloud, and Spanner Omni runs the same engine on-premises, on AWS, on Azure or on Google Cloud [^sb-7][^sb-6][^sb-11].
- **A purpose-built single-node topology store:** ehgraph.

The right choice depends on four things:

- the dominant workload (OLTP traversal, deep-link analytics, semantic reasoning, GraphRAG);
- the data size relative to one machine's memory;
- the hosting model (self-hosted or managed, and which cloud);
- which edition the organisation is prepared to license. HA, RBAC, online backup and metrics are paid features for most vendors.

#### Key recommendations

1. **Select by workload, then validate with the organisation's own data.** Shortlist two or three engines per use case (Section 7.2) and run a proof of concept on real data and real queries before committing. Published benchmarks for nearly every product here are vendor-published, use differing datasets and versions, and are not comparable across vendors. The exception is TigerGraph's LDBC-audited SNB BI results [8], summarised in Section 5.1.1 as published audited results that we did not measure.

2. **Budget for the Enterprise tier wherever HA or security matters.** Free or Community editions lack one or more of the following:
   - clustering and HA: Neo4j [48], TigerGraph [3], Memgraph automatic failover [75], GraphDB [130], Stardog [113];
   - fine-grained RBAC and SSO/LDAP: Neo4j [57], Memgraph [75], NebulaGraph [38], TigerGraph [3], GraphDB [130];
   - online backup: Neo4j [53], TigerGraph [12], Stardog [113].
   - graph at all: managed Spanner Graph needs the Enterprise or Enterprise Plus edition, and multi-region DR needs Enterprise Plus [^sb-2][^sb-1]. Spanner Omni needs a Commercial licence for production [^sa-5].

   Notable exceptions are ArcadeDB, whose Raft-based HA is free under Apache 2.0 with no separate enterprise edition [157][164], and JanusGraph, which is Apache 2.0 throughout [149].

3. **Default shortlists by use case.**

   | Use case | Default shortlist |
   |---|---|
   | Real-time OLTP traversal and fraud | Neo4j Enterprise, Memgraph Enterprise, TigerGraph |
   | Deep-link analytics on very large graphs | TigerGraph, with NebulaGraph Enterprise as an alternative |
   | Semantic and knowledge graphs (RDF, reasoning) | GraphDB, Stardog |
   | AWS-native, low-operations | Amazon Neptune (Database and Analytics) |
   | Google Cloud-native, low-operations, horizontal write scale-out | Spanner Graph (managed, Enterprise / Enterprise Plus) |
   | One engine across on-premises, AWS, Azure and Google Cloud (vendor-supported) | Spanner Omni (Commercial), Neo4j Enterprise |
   | GraphRAG / AI | Neo4j, FalkorDB, Memgraph, Neptune Analytics, Spanner Graph (LangChain graph store, vector and full-text search [^sb-12][^sb-8]) |
   | Fully open source with HA | ArcadeDB, JanusGraph |

4. **Do not start new projects on Azure Cosmos DB for Apache Gremlin without explicit vendor confirmation of its roadmap.** Microsoft's Gremlin documentation now opens with a banner steering readers to Cosmos DB for NoSQL for high-scale workloads, and to Graph in Microsoft Fabric for OLAP graphs and for migrating existing Gremlin applications [168]. The service also has notable functional limits:
   - a Gremlin subset with no transactions and no bytecode traversals [170];
   - `repeat()` limited to 32 iterations;
   - a 30-second traversal timeout [173].

5. **Treat NebulaGraph's open-source core as frozen.** The open-source line's latest release is still v3.8.0, whose source archive is dated May 2024 [25]. New capabilities ship in the closed Enterprise/Cloud 5.x line: ISO GQL, vector search, fine-grained permissions [29][26][30].

6. **Separate the system of record from the graph serving layer.** Sync the graph through change data capture (CDC) or events, and keep OLTP and heavy analytics on separate compute (Section 7.1). This one decision does most to de-risk scaling, upgrades and vendor lock-in.

7. **Position ehgraph narrowly and honestly.** ehgraph is an Apache-2.0, pre-1.0 (0.1.0) single-node topology store [209][210]:
   - Its design point is graphs of about 10^6 elements held fully in memory [216].
   - It has one primary per instance; read replicas are planned but not built, and sharding is deferred [210][216].
   - It has no TLS on its listeners [212].

   It is a candidate only for embedded or bounded topology workloads (for example cluster or network topology inside a platform). It is not a general-purpose replacement for any of the ranked products. Our own runs surfaced three findings on its Bolt interface:
   - in the 2026-12-09 build (`e709836`), its Bolt path added about 40 ms per request because TCP_NODELAY was not set (noetl/ehgraph#33 [235]). PR #35 fixed this on 2026-12-10, and the revision 6 rerun on `e53f879` confirms it: Bolt point-read p50 fell from 41.1 ms to 0.12 ms (amd64, size S). No release contains the fix yet [^r6-1][^r6-2][^ed-8];
   - single Cypher writes, which were much slower than the `graph.upsert` tool endpoint in that build (250 ms p50 over Bolt at size S on amd64), took 1.55 ms p50 on `e53f879`, about as fast as `graph.upsert` (1.54 ms), after PRs #37 and #41 [^r6-3][^r6-6] (Section 3.9);
   - at size M, the Bolt run was OOM-killed on both hosts under the 8 GiB container limit during single Cypher writes, while the HTTP run of the same build survived, so Bolt at M is unmeasured (Section 3.9).

8. **Treat Spanner Graph as the leading desk-scored option, and prove it before committing.** It ranks first in the weighted scoring (78) and stays first under both sensitivity weightings (1.2). That lead comes from documented HA/DR (99.99% regional, up to 99.999% on Enterprise Plus) and automatic write scale-out, not from measurement [^sb-1][^sa-33]. Three caveats come with it:
   - **Hosting.** Managed Spanner runs only on Google Cloud. Spanner Omni covers other clouds and on-premises, but has no SLA, no built-in encryption at rest, fewer graph features (no scale-up graph algorithms) and Commercial pricing by quote [^sa-7][^sa-5].
   - **Graph maturity.** Graph algorithms are Preview [^sb-4], graph is GoogleSQL-only [^sb-2], openCypher is not supported [^sb-8], and how fine-grained access control applies to property graphs is not documented [^sa-18].
   - **Benchmark terms.** The account holder must run managed-Spanner benchmarks itself, and publishing them grants Google a reciprocal benchmarking right [^sa-10].

#### Headline measured results

**Measured set:** ehgraph (HTTP tools/Cypher endpoint, with Bolt reported separately), Neo4j Community, Memgraph (MAGE), FalkorDB, ArcadeDB, NebulaGraph and JanusGraph. All ran single-node in containers on amd64 and arm64 hosts (Section 2.3).

- **Not measured:** TigerGraph, GraphDB and Stardog, for licence reasons (Section 2.4); Cosmos DB and Neptune, which are managed-only; and Spanner Graph (managed and Spanner Omni), added in revision 5 as desk research only.
- **Durability defaults differ.** ehgraph, Neo4j and JanusGraph (BerkeleyDB JE default SYNC) make each commit durable before acknowledging it; Memgraph, FalkorDB, NebulaGraph and ArcadeDB do not sync every write to disk by default. Write-latency results are therefore not like-for-like (see the callout in Section 3.3).
- **TigerGraph's audited LDBC figures** appear only in Section 5.1.1. They are not part of these charts and tables, and they are not comparable with them.

All figures below are **our own measurements** from the revision 6 rerun of 2026-12-13 (Section 3; Section 3.12 compares them with the 2026-12-09 runs). Each cell shows **amd64 / arm64**, for the M dataset (100,009 nodes, 999,954 edges). Latencies are client-side medians in milliseconds, measured through a Python client and including the driver and loopback network. Throughput is 1-hop queries per second from 32 concurrent client processes. MiB = 2^20 bytes. Every engine in this table passed every correctness check on both hosts and at both sizes.

| Engine (size M) | Bulk load (elements/s) | Single write p50 (ms) † | Point read p50 (ms) | 1-hop p50 (ms) | 3-hop p50 (ms) | Shortest path p50 (ms) | 1-hop ops/s, 32 clients | RSS after load (MiB) | Disk after load (MiB) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ehgraph (HTTP) | 91,709 / 45,179 | 1.55 / 12.0 | 0.23 / 0.90 | 0.27 / 0.96 | 9.10 / 12.6 | 20.8 / 23.9 | 37,378 / 33,221 | 4,119 / 4,125 | 297 / 297 |
| Neo4j CE | 53,208 / 42,898 | 0.80 / 4.77 | 0.31 / 1.69 | 0.37 / 1.79 | 1.19 / 2.88 | 0.57 / 1.82 | 38,918 / 29,257 | 3,833 / 3,818 | 900 / 900 |
| Memgraph | 90,215 / 65,419 | 0.12 / 0.21 | 0.11 / 0.083 | 0.16 / 0.58 | 1.47 / 2.57 | 96.6 / 121 | 36,776 / 43,430 | 800 / 770 | 141 / 141 |
| FalkorDB | 35,295 / 27,970 | 0.10 / 0.99 | 0.067 / 0.85 | 0.097 / 0.99 | 0.96 / 2.26 | 5.70 / 7.61 | 71,205 / 52,524 | 153 / 543 | 0.00 / 0.00 |
| ArcadeDB | 83,031 / 82,324 | 0.50 / 1.51 | 0.31 / 1.28 | 0.51 / 1.51 | 1.70 / 3.08 | 0.63 / 1.44 | 35,109 / 29,861 | 133 / 135 | 78.3 / 133 |
| NebulaGraph | 200,383 / 131,292 | 0.29 / 3.43 | 0.27 / 2.12 | 0.35 / 2.25 | 5.45 / 13.2 | 2.58 / 6.91 | 15,222 / 14,500 | 313 / 331 | 172 / 172 |
| JanusGraph | 27,925 / 23,764 | 0.97 / 7.98 | 0.35 / 2.79 | 0.51 / 2.79 | 10.4 / 19.1 | 2,913 / 3,513 | 22,769 / 13,662 | 5,528 / 5,639 | 113 / 104 |

† **Write latency is not like-for-like.** ehgraph and Neo4j make each commit durable before acknowledging it. JanusGraph's BerkeleyDB JE backend keeps JE's default SYNC policy (log flushed on commit) [^vg1-16][^vg1-17]. Memgraph, FalkorDB, NebulaGraph and ArcadeDB (`arcadedb.txWalFlush` defaults to 0, no flush at commit) [^vg1-15] do not sync each write to disk by default. See the callout in Section 3.3.

FalkorDB's disk figure is 0.00 MiB because no persistence snapshot had been written when the footprint was measured. It is not a real footprint.

ehgraph was measured through its HTTP tools / Cypher endpoint; single writes use the `graph.upsert` tool. ehgraph over Bolt is reported separately in Section 3.9.

At the smaller S dataset (10,009 nodes, 99,954 edges), same layout (amd64 / arm64):

| Engine (size S) | Bulk load (elements/s) | Point read p50 (ms) | 1-hop p50 (ms) | 3-hop p50 (ms) | Shortest path p50 (ms) | 1-hop ops/s, 32 clients | RSS after load (MiB) |
|---|---:|---:|---:|---:|---:|---:|---:|
| ehgraph (HTTP) | 112,201 / 44,161 | 0.22 / 0.92 | 0.24 / 1.04 | 5.62 / 8.81 | 1.53 / 3.08 | 37,460 / 33,041 | 413 / 416 |
| Neo4j CE | 37,280 / 35,153 | 0.40 / 1.55 | 0.37 / 1.84 | 0.65 / 2.55 | 0.49 / 1.84 | 39,028 / 29,289 | 3,707 / 3,700 |
| Memgraph | 90,600 / 83,315 | 0.11 / 0.087 | 0.15 / 0.43 | 0.75 / 1.49 | 4.67 / 6.86 | 38,872 / 43,937 | 727 / 647 |
| FalkorDB | 38,588 / 30,732 | 0.063 / 0.94 | 0.092 / 1.08 | 0.75 / 2.25 | 1.30 / 2.83 | 73,976 / 54,543 | 163 / 158 |
| ArcadeDB | 55,298 / 53,823 | 0.44 / 0.89 | 0.45 / 1.08 | 1.77 / 3.03 | 0.46 / 1.31 | 35,577 / 30,076 | 133 / 124 |
| NebulaGraph | 20,045 / 63,447 | 0.24 / 2.06 | 0.24 / 2.20 | 3.51 / 10.0 | 0.91 / 3.77 | 15,932 / 15,099 | 120 / 158 |
| JanusGraph | 20,388 / 18,044 | 0.34 / 2.50 | 0.50 / 2.86 | 6.95 / 14.2 | 195 / 268 | 26,102 / 15,057 | 5,376 / 5,530 |

**Takeaways:**

1. **Every engine returned correct answers.** All seven engines passed every check through their main interface: exact counts, id sets, path lengths and PageRank scores, on both hosts and at both sizes, in both the 2026-12-09 runs and the rerun. The only incomplete or failed runs are ehgraph over Bolt: at size S, 8 shortest-path queries failed; at size M, the container was OOM-killed during the single-write workload on both hosts (Section 3.9).
2. **FalkorDB and Memgraph lead on simple reads; Neo4j and ArcadeDB lead on shortest path.**
   - On amd64 at size M, FalkorDB had the lowest point-read and 1-hop medians (0.067 ms and 0.097 ms), and in the rerun also the lowest 3-hop median (0.96 ms, against 1.19 ms for Neo4j). It also had the highest 32-client throughput on both hosts (71,205 and 52,524 ops/s).
   - Neo4j and ArcadeDB answered shortest-path queries in well under a millisecond at the median on amd64 (0.57 ms and 0.63 ms). Memgraph took 96.6 ms and JanusGraph 2,913 ms for the same queries.
   - NebulaGraph loaded fastest on both hosts (200,383 and 131,292 elements/s). Its 1-hop throughput fell from 8 to 32 clients on amd64 (19,580 to 15,222 ops/s).
3. **ehgraph is competitive on point reads, 1-hop reads and 32-client throughput. It is weak on deep traversals, single writes and memory.**
   - Point-read and 1-hop medians placed it third of seven on amd64. On arm64 its 1-hop median was second and its point-read median third (0.90 ms, behind Memgraph and FalkorDB).
   - Its 32-client 1-hop throughput was third on both hosts (37,378 and 33,221 ops/s).
   - Its 3-hop and shortest-path medians were well behind Neo4j and ArcadeDB (at M on amd64: 9.10 ms and 20.8 ms, against 1.19 ms and 0.57 ms for Neo4j).
   - It had the slowest single writes of the seven (1.55 ms amd64, 12.0 ms arm64). It fsyncs every write; Neo4j and JanusGraph also make every commit durable and took 0.80 / 4.77 ms and 0.97 / 7.98 ms.
   - It held 4,119 MiB resident after loading M, against 800 MiB for Memgraph and 153 MiB for FalkorDB.
   - Over Bolt, the `e53f879` build fixed the earlier ~40 ms stall: at size S on amd64, point reads took 0.12 ms and single Cypher writes 1.55 ms (41.1 ms and 250 ms on the 2026-12-09 build). At size M the Bolt run was OOM-killed (Section 3.9).
4. **The arm64 host was slower for single-client work.** The 1-hop median was higher on arm64 than on amd64 for every engine. The gap narrows at 32 clients, where Memgraph was faster on arm64 (JanusGraph was too in the 2026-12-09 runs, but not in the rerun). Because the effect appears for every engine, it reflects the host and client setup rather than any one engine; our data does not isolate its cause (Section 3.7).
5. **Some numbers need context before use.** Write latencies reflect different durability guarantees. PageRank times reflect different stopping rules. Throughput at 32 clients is close to the client's own CPU limit for several engines (Section 3.10). Some engines with unchanged images moved materially between the 2026-12-09 runs and the rerun (for example FalkorDB's amd64 M shortest path, 28.2 → 5.70 ms), so treat single-run differences with caution (Section 3.12).

![Size M, amd64 versus arm64: load throughput, 1-hop p50, 3-hop p50 and 32-client 1-hop throughput per engine](images/graph-db-eval/compare-M-amd64-vs-arm64.png)

![amd64, size M: read latency per workload, p50 bar and p99 tick, log scale](images/graph-db-eval/amd64-M-read_latency.png)

### 1.10 Final conclusion and architecture recommendation

**Target workload.** An operational graph of network topology, devices, events, dependencies and issues. It serves low-latency blast-radius and root-cause traversals, ingests events continuously, needs in-region HA and cross-region DR, and must meet post-quantum (PQC) requirements on the wire. This is the 1.2 baseline (P1, P2, S1, R1, R2, SEC1, SEC2) with PQC added as a security requirement.

**Conclusion.** No shortlisted database provides DB-native PQC, HA, horizontal write scale-out and hosting freedom all at once. The recommended architecture therefore has three parts:

- a managed, HA graph serving layer, chosen by hosting gate;
- a separate system of record that feeds it through CDC or events;
- PQC enforced at a TLS-terminating boundary wherever the database lacks it.

On scores, managed Spanner Graph leads (78), followed by Neptune (72) and Neo4j Enterprise / Aura (71) (1.2). Treat those three as one tier and let the hosting and PQC constraints decide between them.

#### Shortlist comparison

| Option | Hosting | PQC readiness (on the wire) | HA / DR | Scaling | Illustrative 3-yr TCO, R1 / R2 (1.7) | Score (1.2) | Main risk |
|---|---|---|---|---|---|---:|---|
| **Spanner Graph, managed** (Enterprise / Enterprise Plus) | Google Cloud only [^sb-2] | Google states PQC (hybrid X25519MLKEM768) for traffic into `*.googleapis.com`, which includes the Spanner endpoint; start date not documented; no Spanner-specific statement [^sa-26] | 99.99% regional (3 zones); Enterprise Plus dual-region (zero RPO) or multi-region, up to 99.999% [^sa-35][^sb-1]; PITR up to 7 days [^sa-40] | Automatic load-based splits, horizontal write scale-out [^sa-33]; autoscaler [^sa-38] | $161k / $476k (Enterprise regional); $301k / $957k (Enterprise Plus nam3); node counts assumed (A12) | 78 | Not measured; graph algorithms Preview [^sb-4]; FGAC on graphs not documented [^sa-18]; GoogleSQL-only graph, no openCypher [^sb-2][^sb-8] |
| **Spanner Omni** (Commercial) | On-premises, AWS, Azure, Google Cloud [^sb-6][^sb-11]; x86-64 Linux servers only [^sa-4] | TLS 1.3 (clients) and mTLS (servers) mandatory; PQC not documented, so a PQC proxy is needed [^sa-7] | **No SLA** [^sa-7]; multi-zone and multi-cluster topologies [^sa-1]; PITR up to 30 days [^sa-7] | Same engine as managed [^sb-7]; no geo-partitioning or scale-up graph algorithms [^sa-7] | By quote + infra + $300k / $600k staffing | 55 (indicative) | GA only since 2026-09-30 [^sa-2]; no built-in encryption at rest [^sa-7]; licence terms not public [^sa-5] |
| **Amazon Neptune** | AWS only [^ops22] | **None documented**; TLS page lists classical suites only [^sec66][^vg3-3]. Needs a PQC proxy in the VPC | 99.99% Multi-AZ SLA [^vg6-18]; PITR 1–35 days [^vg5-6] | Single writer; up to 15 read replicas; 128 TiB [^ops22][^ops21] | $273k / $1.02M (Standard) [^tco3] | 72 | Single-writer ceiling for event ingest; AWS lock-in |
| **Neo4j Enterprise / Aura** | EE anywhere; Aura on AWS, Azure, Google Cloud [^ops10] | **EE: DB-native hybrid X25519MLKEM768 on Bolt** since 2026.05 (OpenSSL ≥ 3.5); HTTP not yet [^sec7][^sec8][^sec6]. Aura: none documented (TLS 1.2/1.3) [^vg2-8] | EE clustering [^ops4]; Aura Business Critical 99.95% [^tco6] | No native write sharding [^ops5]; property sharding needs an Infinigraph subscription [^vg4-13] | EE: by quote + $388k / $965k; Aura BC: $1.41M / $5.50M [^tco5] | 71 | Cost; EE by quote; Community is GPL-3.0 without RBAC [^lic2][^sec2] |
| **ArcadeDB** (only if Apache-2.0 with HA is a hard gate) | Self-managed anywhere; AWS Marketplace AMIs [^vg5-47] | None documented [^vg2-15]; SSL off by default [^sec49]. Needs a PQC proxy | Free Raft HA, majority write quorum [^vg4-27] | Full copy per node, no sharding [^vg4-27] | $388k / $965k self-managed; $453k / $1.03M with Gold support [^tco13] | 62 | 65 advisories in Apr–Dec 2026, use ≥ 26.12.1 [^ec-4][^ec-5]; smaller ecosystem |

#### Decision table

| If your constraint is… | Choose | Why |
|---|---|---|
| The platform is Google Cloud | **Managed Spanner Graph**: Enterprise for single-region, Enterprise Plus for multi-region DR | Top score, write scale-out, PQC at Google's API front end [^sa-33][^sa-26][^sb-1] |
| The platform is AWS and low operations matter most | **Amazon Neptune**, with a PQC-terminating proxy in the VPC | 99.99% managed HA [^vg6-18]; no native PQC [^sec66] |
| The platform is AWS, but event ingest will outgrow one writer | **Spanner Omni on EKS** (Commercial), if self-managing without an SLA is acceptable; otherwise Neptune plus write batching through the CDC layer | Omni supports EKS/EC2 and splits writes automatically [^sb-6][^sa-33]; Neptune has a single writer [^ops22] |
| On-premises, or several clouds, with one vendor-supported engine | **Neo4j Enterprise** if DB-native PQC is required now; **Spanner Omni** if write scale-out and strong consistency matter more | Neo4j Bolt PQC [^sec7]; Omni deploys anywhere, same engine as managed [^sb-6][^sb-7] |
| PQC must terminate inside the database, not at a proxy | **Neo4j Enterprise ≥ 2026.05**, Bolt only, HTTP disabled | Only shortlisted engine with documented DB-native PQC [^sec7][^sec6] |
| Apache-2.0 with free HA is a hard gate | **ArcadeDB ≥ 26.12.1**, TLS on, behind a PQC proxy | Apache-2.0, Raft HA with no paid tier [^lic38][^vg4-27][^ec-5] |
| Lowest published-price managed option that passes F1 (transactions) | **Managed Spanner Enterprise regional**, after PoC sizing | $161k R1 / $476k R2, under assumption A12 (1.7) |
| An embedded or local control-plane topology store inside a platform | **ehgraph** behind a TLS/mTLS (PQC-capable) proxy | Single node, no native TLS [^ops42][^sec99] |

**ehgraph positioning.** ehgraph fits as an embedded or local control-plane topology store, for example cluster or network topology inside a platform component. Its design point is about 10^6 elements held in memory [^ops43]. It has no replica, election or sharding [^ops42] and no native TLS [^sec99]. Use it only on loopback or behind a TLS/mTLS proxy, and feed it from the same CDC/event projection as the primary graph. It is not a primary enterprise HA store, and it fails R1/S1 in the 1.2 scoring. The revision 6 rerun does not change this: its Bolt interface, fixed by PR #35, was fast at size S, but at size M the Bolt run was OOM-killed under the 8 GiB container limit during single Cypher writes (Section 3.9), so memory headroom and write behaviour at the target size must be validated before relying on it.

#### Core architecture principles

1. **Separate the system of record from the graph serving layer.**
   - Keep inventory, CMDB and event systems authoritative. Project them into the graph through CDC or events, so the graph can be rebuilt and replaced ([^req1] §7.1).
   - Spanner exposes change streams as a governed object for onward projection [^sa-18].
   - This keeps the choice of graph engine reversible, which matters while Spanner Graph algorithms are Preview [^sb-4] and Omni is new [^sa-2].
2. **Enforce PQC at the transport boundary where the database does not.**
   - Terminate client connections on a PQC-capable TLS proxy or service mesh. OpenSSL 3.5 offers X25519MLKEM768 by default [^sec95], Go 1.24 enables it by default [^sec94], and JDK 27 delivers it for TLS 1.3 [^sec93].
   - On Google Cloud, Cloud Load Balancing has had PQ key exchange on by default since October 2026 [^sa-27].
   - Keep the proxy-to-database hop on a private network with TLS or mTLS, and record that hop as classical in the PQC inventory. Neptune, Aura, ArcadeDB and Spanner Omni document no PQC key exchange [^sec66][^vg2-8][^vg2-15][^sa-7].
3. **Turn on TLS and authentication in every environment, PoC included.** Our benchmarks ran with neither [^sec102], and most self-hosted engines start plaintext by default (1.8).

#### What to avoid

- **Azure Cosmos DB for Apache Gremlin.** It fails F1 (no transactions) ([^req1] §1), its drivers are pinned to TinkerPop 3.4.13 [^ed-37], and it has no data-plane RBAC for Gremlin [^vg6-22].
- **NebulaGraph open source.** The last release was 3.8.0 (2024-05-17), and the 3.x drivers stopped in October 2024 [^eb-1][^eb-9].
- **Copyleft or BSL community editions in enterprise production without a commercial licence.** This covers Neo4j Community (GPL-3.0, no roles) [^lic2][^sec2], FalkorDB (SSPL-1.0/AGPL-3.0) [^lic34] and Memgraph Community (BSL 1.1) [^lic9]. Note also that the Neo4j EE addendum bars running GPL/AGPL versions during the term plus 36 months [^lic5].
- **Spanner Omni Developer edition in production.** It is non-production only; larger deployments stop accepting writes after 90 days, and the perpetual key has no backup or restore [^sa-5].
- **ehgraph as the primary HA store** (see above).

#### Proof-of-concept plan (4–6 weeks, TLS and authentication on)

- **Candidates.** Pick two or three from the decision table for the chosen hosting gate:
  - managed Spanner Graph (Enterprise; a 90-day free trial instance exists [^sb-3]);
  - Spanner Omni on its 90-day Commercial proof-of-concept licence [^sa-5];
  - Neptune;
  - Neo4j Enterprise or Aura Business Critical;
  - ArcadeDB, only if the Apache-2.0 gate applies.
- **Datasets.**
  - (1) A synthetic topology at R1 scale (about 50M nodes and 500M edges), shaped as sites → devices → interfaces → links, with service dependencies and events and issues attached to devices.
  - (2) An anonymised slice of real inventory plus a replayed event stream, loaded through the CDC/event projection.
  - (3) The S and M datasets from Section 3, for continuity.
  - Add a 2× step towards R2 in week 5.
- **Queries.**
  - Device point lookup and 1-hop neighbours.
  - Blast radius: downstream dependents at 3–6 hops.
  - Shortest path between two devices.
  - Root cause: open issues on upstream dependencies within a time window.
  - Link-down topology change as one transaction.
  - Event upserts at the target rate.
  - WCC/PageRank where the edition provides them.
- **Success metrics.**
  - P1: 1-hop p99 ≤ 10 ms and 3-hop p99 ≤ 50 ms.
  - P2: durable write p99 ≤ 20 ms.
  - P3: sustained event ingest at ≤ 70% CPU.
  - R1: failover drill with RTO ≤ 60 s and RPO 0.
  - R2: point-in-time restore within RPO ≤ 15 min and RTO ≤ 4 h.
  - PQC: hybrid key exchange (X25519MLKEM768) negotiated on every client hop, shown in handshake logs, with the classical hops listed.
  - SEC1/SEC2 controls configured.
  - Cost: measured node or instance counts fed back into 1.7, replacing A12.
- **Schedule.**
  - Week 1: environments, TLS, authentication and the PQC proxy.
  - Week 2: loading and the CDC projection.
  - Week 3: latency and throughput.
  - Week 4: failover, backup and restore drills.
  - Week 5: the scale step (Spanner nodes, Neptune instance class, Neo4j cluster).
  - Week 6 (optional): TCO recalculation and decision.
- **Terms.** Under Google's SST the account holder must run managed-Spanner benchmarks itself [^sa-10]. Neo4j's online trial bars publishing benchmark results [^lic6]. Keep results internal unless the terms are cleared.

---

## 2. Scope and method

### 2.0 Independence disclosure

The benchmark harness lives in, and was written by, the ehgraph project (https://github.com/noetl/ehgraph, directory `bench/graph-db-eval`) [236][210]. ehgraph is also one of the measured candidates, so Section 3 is in effect an **ehgraph-project benchmark**, not an independent third-party test. Mitigations:

- **Open harness.** The adapters, queries, container definitions and run scripts are public and can be inspected (Appendix A) [236].
- **Per-operation correctness checks.** Every engine's answers are checked for exact counts, id sets, path lengths and PageRank scores (Section 3.4).
- **Published raw summaries.** Per-run JSON files with queries, image digests, versions, host details, limits and percentiles are published (Appendix A) [236].
- **Community/free editions with default settings** for every engine, apart from the documented changes the benchmark needed (Section 3.1).
- **Invitation to rerun.** We invite reviewers to rerun or extend the benchmark, ideally with their own data and queries, on their own hardware.

### 2.1 Candidates

The evaluation scope included an initial shortlist ranking with two scores per product ("v2" and "now"). The scoring methodology was not provided, and this report does not assume one.

| Rank | Product | "v2" | "now" |
|---|---|---|---|
| 1 | TigerGraph | 78 | 78 |
| 2 | NebulaGraph | 73 | 75 |
| 3 | Neo4j | 59 | 61 |
| 4 | Memgraph | 56 | 61 |
| 5 | FalkorDB | 52 | 55 |
| 6 | Stardog | 49 | 54 |
| 7 | JanusGraph | 51 | 51 |
| 8 | ArcadeDB | 45 | 50 |
| 9 | Azure Cosmos DB for Apache Gremlin | 50 | 50 |
| 10 | Amazon Neptune | 47 | 47 |
| 11 | GraphDB (Graphwise, formerly Ontotext) | 41 | 46 |
| — | Google Cloud Spanner Graph (managed Spanner and Spanner Omni) — added in revision 5 when the evaluation scope was extended; not part of the initial shortlist ranking | — | — |

We also included **ehgraph** ("Event Horizon Graph"), an open-source Rust labeled-property-graph "topology database" [209]. All facts about ehgraph come from its source repository and project wiki [209]–[219].

Revision 5 added **Google Cloud Spanner Graph** (managed on Google Cloud, and self-managed as Spanner Omni) when the evaluation scope was extended. It is not part of the initial shortlist ranking. With it, the report covers 13 products: 12 candidates plus ehgraph. Spanner Graph is covered by desk research only (Section 5.13).

### 2.2 Versions reviewed

These were the latest versions identified during desk research (December 2026):

| Product | Version reviewed |
|---|---|
| TigerGraph | 4.2.7 LTS (4.3 in release-candidate) [1][2] |
| NebulaGraph | 3.8.0 open source; Enterprise 5.2 [25][26] |
| Neo4j | 2026.10.x, with 5.26 LTS [46][48]; 2026.11.0 released 10 Dec 2026 [^vg1-20] |
| Memgraph | 3.15.0 [70] |
| FalkorDB | 6.2.1 (4.x line still patched; 4.24.0 released 10 Dec 2026) [89][^vg1-23] |
| Stardog | 12.2.4 [105] |
| JanusGraph | 1.2.0 [137] |
| ArcadeDB | 26.12.1 [153] |
| GraphDB | 11.5.3 (GraphDB 12 announced 2 December 2026; documentation not yet published) [121][122] |
| Amazon Neptune | engine 1.5.0.1 [186] |
| ehgraph | 0.1.0 [209] |
| Google Cloud Spanner Graph | Spanner Omni LTS `2026.r4-lts` (GA 2026-09-30), latest LTS patch `2026.r4-lts.3` (2026-11-20); newest release `2026.r5.2` (2026-11-22) [^sa-2][^sb-11]. Managed Spanner: service as of 2026-12-11 (graph algorithms in Preview) [^sb-4] |

### 2.3 Tested versus desk-researched

| Category | Products | Treatment |
|---|---|---|
| Measured (free or Community edition, licence permits benchmarking) | ehgraph, Neo4j Community, Memgraph Community (MAGE image), FalkorDB, ArcadeDB, NebulaGraph (OSS), JanusGraph | Containerized single-node benchmark **plus** desk research |
| Free edition's licence prohibits benchmarking or publishing results | TigerGraph Community, GraphDB Free | **Desk research only; not run.** See Section 2.4. For TigerGraph we report LDBC-audited results published by LDBC (Section 5.1.1); we did not measure them. |
| Free licence is evaluation-only and registration-gated | Stardog | **Desk research only; not run.** See Section 2.4. |
| Managed-only services | Azure Cosmos DB for Apache Gremlin, Amazon Neptune | **Desk research only.** There is no self-hostable build. AWS documents Neptune only as a "fully managed" service, with no downloadable or local version [^vg1-18]. The Cosmos DB emulator supports Gremlin only in its Windows version (`/EnableGremlinEndpoint`); the Docker (Linux or Windows) emulator does not [^vg1-19][182]. |
| Added in revision 5 when the evaluation scope was extended | Google Cloud Spanner Graph (managed Spanner and Spanner Omni) | **Desk research only; no cloud deploys and no Omni install.** Managed Spanner Graph requires a paid Enterprise or Enterprise Plus instance on Google Cloud [^sb-2]. Publishing managed results is conditional under Service Specific Terms §7 [^sa-10]. Whether that clause applies to Omni is not documented [^sa-10]. Omni Linux servers are documented on x86-64 only [^sa-4]. |

**Measured versions:**

| Product | Version run |
|---|---|
| ehgraph | 0.1.0 [209], image `e53f879` in the revision 6 rerun (`e709836` in the 2026-12-09 runs). HTTP tools / Cypher endpoint measured; Bolt listener measured and reported separately (its size-M run was OOM-killed) |
| Neo4j Community | 5.26.35 (5.26 LTS line) |
| Memgraph (MAGE image) | 3.9.0 |
| FalkorDB | v4.22.6 |
| ArcadeDB | 26.12.1 |
| NebulaGraph (OSS) | v3.8.0 |
| JanusGraph | 1.2.0, BerkeleyDB JE storage backend |

The measured Neo4j, Memgraph and FalkorDB versions are older than the latest versions listed in Section 2.2. JanusGraph's BerkeleyDB backend is single-machine and intended mainly for testing [140], so it does not represent a Cassandra or ScyllaDB deployment.

**Test environment for measured results (single node, containerized, Community/free editions only):**

- **amd64:** AMD Ryzen 9 9955HX, 32 hardware threads, 60 GiB RAM.
- **arm64:** NVIDIA DGX Spark, 20 cores (Arm Cortex-X925 and Cortex-A725), 121 GiB RAM.
- **Containers:** rootless podman, each database limited to 8 CPUs and 8 GiB of memory.
- **Datasets:** a generated power-law social graph at two sizes:
  - **S:** 10,009 nodes, 99,954 edges;
  - **M:** 100,009 nodes, 999,954 edges.

  Both include a 9-node probe chain used for shortest-path depth-cap and no-path checks. Full details are in Section 3.1.
- **Durability caveat:** each engine ran with its default durability settings, and those defaults differ:
  - ehgraph, Neo4j and JanusGraph (BerkeleyDB JE default SYNC) make every commit durable before acknowledging it;
  - Memgraph, FalkorDB, NebulaGraph and ArcadeDB do not sync every write to disk by default.

  Section 3.3 gives the sources for each engine.

  Write latencies therefore compare different durability guarantees. They are not like-for-like.

Single-node Community editions do not exercise clustering, replication, HA failover or enterprise security features. Those dimensions are evaluated from documentation only in this report.

### 2.4 License review for benchmarking

Before running anything, we read the licence that governs each free or Community edition. We looked for clauses on benchmarking and on publishing evaluation or performance results. Three products were excluded from measurement on that basis.

| Product (edition) | Licence | Benchmark / publication clause | Treatment |
|---|---|---|---|
| TigerGraph Community Edition | TigerGraph licence agreement (updated 5 March 2026) [10] | **Prohibits benchmarking.** Section 3, item 8 ("Benchmark Testing"; referred to here as §3.8) says the licensee is "not permitted to run, share or publish benchmark or comparison tests for the Licensed Software". The Community Edition grant in the same section also excludes "benchmarking purposes" [10]. | Not run. Desk research plus published LDBC audits (Section 5.1.1). |
| GraphDB Free | GraphDB Free licence agreement [229] | **Prohibits publishing results.** Article 15.3: the licensee "is not allowed to publish evaluation results obtained through the use of the Licensed Software without the written permission of the Licensor" [229]. | Not run or published. Desk research only. |
| Stardog Free | Stardog Free licence agreement [118] | **Restricts use.** It allows use "for the sole purpose of evaluating Stardog" (Section 1). It prohibits evaluating the software "for the purpose of competing with Stardog" (Section 3(b)(iv)). The key is issued only after sign-up [119][120]. | Desk research only. |
| Neo4j Community | GPL-3.0 [227] | None found | Measured |
| Memgraph Community | BSL 1.1 [85] | None found | Measured |
| Memgraph Enterprise (*not used*) | Memgraph Enterprise Licence Agreement [228] | Section 3.2(v) bars the licensee from publishing or sharing "any results of any technical evaluation or tests performed on the Software" without prior written consent [228]. | Not used; Community only. |
| FalkorDB | SSPL-1.0 or AGPL-3.0, at the user's option [102] | None found | Measured |
| NebulaGraph (OSS) | Apache-2.0 [42] | None found | Measured |
| ArcadeDB | Apache-2.0 [166] | None found | Measured |
| JanusGraph | Apache-2.0 (code); CC-BY-4.0 (documentation) [149] | None found | Measured |
| ehgraph | Apache-2.0 [209] | None (standard Apache-2.0 text) | Measured |
| Spanner Omni Developer edition (and managed Spanner) | Google Cloud Terms of Service and Service Specific Terms; Omni is "Software" under SST §3; no Omni licence page found [^sa-9][^sa-10][^sa-5] | **Conditional publication (managed).** SST §7: the account holder "may itself (but may not permit a third party to)" run benchmarks; publication requires "all necessary information to replicate the Tests" and a reciprocal right for Google to benchmark the publisher's own public products; tests "on behalf of a hyperscale public cloud provider" need prior written consent [^sa-10]. **Omni: not documented** (§7 is written for "Services"; "Software does not constitute Services") [^sa-10]. | Not run (added in revision 5; desk research only). |

"None found" means the licence text contains no benchmarking or result-publication clause. It is not legal advice. Commercial agreements and cloud terms of service were not reviewed, except the Memgraph Enterprise licence noted above.

### 2.5 Method for desk research

- Every factual claim is linked to an official source (documentation, licence text, pricing page, release notes, or audited benchmark listing) in Section 9.
- Vendor-published performance figures are labelled **vendor-published**.
- Anything we could not confirm from a current primary source is marked **not verified**.

### 2.6 Not covered — consider

The following graph products were **not evaluated** (no desk research, no measurement). They may be worth a look depending on the target platform:

| Product | What it is (per the vendor/project page) | Status |
|---|---|---|
| Microsoft Fabric Graph | Graph service in Microsoft Fabric that models and analyses relationships in data kept in OneLake, queried with GQL [246] | not evaluated |
| Apache AGE | PostgreSQL extension adding graph database functionality to an existing relational database [248] | not evaluated |
| Dgraph | Open-source, distributed, horizontally scalable graph database [249] | not evaluated |
| Aerospike Graph | Distributed graph database built on Apache TinkerPop, queried with Gremlin [250] | not evaluated |
| PuppyGraph | Graph query engine (not a database) running openCypher and Gremlin over existing tables in place, without ETL [251] | not evaluated |

---

## 3. Measured results

This section reports our own benchmark runs. Every number comes from the per-run result files produced by the benchmark harness [236][^r6-8]. TigerGraph's published, audited LDBC results are a separate thing: they are in Section 5.1.1, were not measured by us, and are not comparable with anything in this section.

**When the measurements ran.** Revision 6 reports a fresh rerun of the full benchmark on 2026-12-13, from 22:48 to 23:33 PST (2026-12-14 06:48–07:33 UTC): amd64 from 22:48 to 23:25 PST and arm64 from 22:50 to 23:33 PST. The result folder is named by the local date, `results-2026-12-13` [^r6-8]. The harness is unchanged since the commit of the previous result set. Hosts, limits, client image, driver versions and the pinned image digests of every engine except ehgraph are identical to the previous runs, which took place on 2026-12-09 from 22:13 to 23:03 PST (2026-12-10 06:13–07:03 UTC; folder `results-2026-12-09`) [236] and were used by revisions 1–5.1. Section 3.12 compares the two runs. Dates elsewhere in this report that refer to 10 or 14 December 2026 in connection with a run use UTC.

### 3.1 Test environment and method

**Hosts.** Both hosts ran Linux on bare metal; `systemd-detect-virt` reported `none` on both.

| Host | CPU | Threads / cores | RAM | OS and kernel | Container runtime |
|---|---|---|---|---|---|
| amd64 | AMD Ryzen 9 9955HX | 32 threads | 60 GiB | Linux Mint 22.3, kernel 7.0.0-44-generic | rootless podman 4.9.3 |
| arm64 | NVIDIA DGX Spark (Arm Cortex-X925 and Cortex-A725) | 20 cores | 121 GiB | Ubuntu 24.04.5 LTS, kernel 7.0.0-1025-nvidia | rootless podman 4.9.3 |

**Isolation and limits.**

- Databases ran one at a time, each in rootless podman with a limit of **8 CPUs and 8 GiB of memory** and no swap. The CPU limit is a CFS quota, so engines that size thread pools from the visible core count still see every host core [236].
- The benchmark client ran in a Python 3.12.16 container on the **same host**, with host networking. Driver versions: neo4j 5.28.8, FalkorDB 1.8.2, redis 8.2.0, nebula3-python 3.8.3, gremlinpython 3.8.2, requests 2.34.2, aiohttp 3.14.5.
- In the revision 6 rerun, the amd64 runs ran under `nice -n 10`.
- Each engine kept its default settings except ports, listen addresses, memory sizing, and what the benchmark needed (for example FalkorDB's 1-second query timeout and 10,000-row result cap were lifted). The full list is in the harness README [236].

**Datasets.** A generated power-law social graph (preferential attachment, seed 42). `Person {id, name, age, city}` nodes and `KNOWS {since}` edges. Each size includes a 9-node probe chain used to test the shortest-path depth cap and "no path" cases.

| Size | Nodes | Edges | Max out-degree |
|---|---:|---:|---:|
| S | 10,009 | 99,954 | 240 |
| M | 100,009 | 999,954 | 678 |

**Workloads.** Each read workload had 50 warm-up operations. Every answer was checked against ground truth computed by the generator.

| Workload | Operations | Correctness check |
|---|---|---|
| Bulk load through the client protocol (batches of 1,000 nodes / 2,000 edges) | all | node and edge counts |
| Single write: new Person plus one KNOWS edge, one commit each | 1,000 | counts grow by exactly 1,000 / 1,000 |
| Point read by id | 1,000 | properties equal |
| 1-hop out-neighbours | 1,000 | exact id set |
| 2-hop distinct-node count | 500 | exact count |
| 3-hop distinct-node count (30 s timeout) | 100 | exact count |
| Shortest directed path, max depth 6 (incl. depth-6, beyond-cap and unreachable pairs) | 100 | exact length or "no path" |
| PageRank, where built in | 1 | top-10 overlap ≥ 8 and L1 error ≤ 0.05 |
| Concurrency: 1, 8 and 32 client processes running 1-hop, 3 s warm-up + 20 s each | – | result size per op |
| Footprint after load: cgroup anonymous RSS and data-volume size | – | – |

3-hop and shortest path run 100 operations each, so their p99 is in effect the maximum. Timed-out operations would be counted at the timeout value; none occurred in the runs reported here (the failed ehgraph-over-Bolt runs at size M recorded connection errors, not timeouts; Section 3.9).

**Interfaces.**

- ehgraph: HTTP JSON tools (`graph.upsert`, `graph.node`, `graph.path`, and `graph.cypher` for 1-hop and k-hop).
- Neo4j and Memgraph: Cypher over Bolt.
- FalkorDB: Cypher over RESP.
- ArcadeDB: HTTP JSON, Cypher for writes and SQL for reads.
- NebulaGraph: nGQL over Thrift.
- JanusGraph: Gremlin with the BerkeleyDB JE backend.

The exact query text for every engine is stored in each result file [236].

### 3.2 Versions and image digests

| Engine | Version reported by the database | Image (pinned tag) | Digest(s) as resolved on the host |
|---|---|---|---|
| ehgraph (HTTP) | ehgraph (ehgraph-gdbe) [ehgraph 0.1.0] | `ghcr.io/noetl/ehgraph:e53f879` | Recorded by the harness: amd64 `sha256:8c3eefab311802f3f2f6445af15ecbde43267cd706f3fc9cfe179a1bb6b6bec7`<br>arm64 `sha256:33e78283cea10eea26c48a91f8aaa2baea303ed7911f00cc4ff33fa41ce95195` (the multi-arch index)<br>Registry: index `sha256:33e78283cea10eea26c48a91f8aaa2baea303ed7911f00cc4ff33fa41ce95195`; amd64 child manifest `sha256:b264b98d7e904af3f45f7025d7d465b953297835b3fcf686d4b12dddb6ff8447` (local image id 783ab624435f); arm64 child manifest `sha256:ee7f76e32ee3f6fbf22a6e7c61c0a8785a685757ea7bcbab6bddf8c59086e334` (local image id 5cf7bad92883) |
| Neo4j CE | Neo4j Kernel 5.26.35 community | `docker.io/library/neo4j:5.26.35-community` | `sha256:11840c0d05d796e092205eea604aec64d447e3f259fb7bde105d0adc14c8dd4f` (both hosts) |
| Memgraph | Memgraph 3.9.0 | `docker.io/memgraph/memgraph-mage:3.9.0` | `sha256:23a7c9080ce311a477c47ddee43759560f0a0154bee344c8ade1f1c1963a0c4a` (both hosts) |
| FalkorDB | FalkorDB 4.22.6 | `docker.io/falkordb/falkordb:v4.22.6` | `sha256:b5aa1d93245caaa5cf084b087b07718a681d8d47f87f99a4bf63838c0fdf06f4` (both hosts) |
| ArcadeDB | ArcadeDB 26.12.1 (build c55540759ba455cde88f8232567779a6142e9984/1796770409715/UNKNOWN) | `docker.io/arcadedata/arcadedb:26.12.1` | `sha256:6d1f66511614d59c8d696963eefb6be176bc65d23986df2c66d99871c02f4892` (both hosts) |
| NebulaGraph | nebula-graphd version 3.8.0 (Git 7458486) | `docker.io/vesoft/nebula-metad:v3.8.0`<br>`docker.io/vesoft/nebula-storaged:v3.8.0`<br>`docker.io/vesoft/nebula-graphd:v3.8.0` | `sha256:ab687bd32d3e441d436842b41427ba0961a5e169c46997ef03fa4dcfd5388b35` (both hosts)<br>`sha256:7142642ee69001a5b5c50520196538d58bb2ec3930707c067cb4c4e2be3890f9` (both hosts)<br>`sha256:1040573cc684ea6cc5e673b667422e9abab607c9d553c2c17c7bac6ad8a74e05` (both hosts) |
| JanusGraph | JanusGraph 1.2.0 / TinkerPop 3.8.2 | `docker.io/janusgraph/janusgraph:1.2.0` | `sha256:de20eecf766f639ed31c5c3d6c18e0f82669b83d9ec91f477935643eb7ea2b65` (both hosts) |

The ehgraph image is multi-architecture, so its platform-specific digest differs by host; the harness records the digest as resolved locally, which on arm64 is the index digest. ehgraph's Bolt runs (Section 3.9) used the same image as its HTTP runs. The digests of the six other engines are identical to the 2026-12-09 runs (checked in the result files). The 2026-12-09 runs used `ghcr.io/noetl/ehgraph:e709836` (amd64 `sha256:eb82430ada8aeb716acb6eab5253d8fc1a420c39434aa07a9d75510aa7991f41`, arm64 `sha256:ca6e4a78859ffbcb6ab20a1e624e4df31c635a64cc25e8d6dedb4e6371157b76`). Both builds report version 0.1.0; the ehgraph changes between them are listed in Section 0.

### 3.3 Durability defaults

> ### ⚠️ Durability defaults differ
>
> Each engine ran with its **default** durability setting, and the defaults are not the same. **Single-write latencies therefore compare different guarantees and are not like-for-like.**
>
> **Sync every commit by default:**
>
> - **ehgraph.** A write is acknowledged only after its log frame is fsynced and the head pointer is published [211][236].
> - **Neo4j.** The harness README records that Neo4j flushes the transaction log on commit [236]. Neo4j's documentation states that the database "uses a write-ahead transaction log to ensure durability" and "can always recover the results of a committed transaction" [237]. We did not find explicit fsync wording in Neo4j's operations manual.
>
> **Do not sync every write by default:**
>
> - **Memgraph.** The write-ahead log is enabled by default [238]. However, `--storage-wal-file-flush-every-n-tx` defaults to 100000: "Issue a 'fsync' call after this amount of transactions are written to the WAL file. Set to 1 for fully synchronous operation" [239].
> - **FalkorDB.** FalkorDB runs inside Redis. Redis's shipped configuration has `appendonly no`, with point-in-time RDB snapshots saved on a time-and-change-count schedule [240][241]. Even with AOF turned on, the default `appendfsync` policy is `everysec`, not every write [240][96]. FalkorDB's Docker documentation does not state a different default for its image [242]. The harness used the image's defaults [236].
> - **NebulaGraph 3.8.0.** In the v3.8.0 source, `wal_sync` ("Whether fsync needs to be called every write") and `rocksdb_wal_sync` both default to `false` [243][244]. These flags are not in the 3.8.0 configuration documentation.
>
> **Checked after the runs:** ArcadeDB and JanusGraph (BerkeleyDB JE) also ran with their defaults [236]. ArcadeDB's `arcadedb.txWalFlush` defaults to 0 (no WAL flush at commit) [^vg1-15]. JanusGraph sets no BerkeleyDB JE durability, so JE's default SYNC policy (log flushed on commit) applies [^vg1-16][^vg1-17].
>
> **FalkorDB disk = 0 MiB.** The FalkorDB data volume measured 0.00 MiB after load at both sizes on both hosts, in both the 2026-12-09 runs and the rerun. No RDB snapshot had been written at measurement time, and AOF was off. The figure is **not** FalkorDB's on-disk footprint, and FalkorDB had no durable copy of the data at that point.
>
> Before using any write figure for sizing or SLOs, re-measure with the durability and replication settings you will run in production.

### 3.4 Correctness

| Engine | amd64 S | amd64 M | arm64 S | arm64 M |
|---|---|---|---|---|
| ehgraph (HTTP), Neo4j CE, Memgraph, FalkorDB, ArcadeDB, NebulaGraph, JanusGraph | pass | pass | pass | pass |
| ehgraph over Bolt | incomplete: 8 shortest-path errors | failed: container OOM-killed during the single-write workload | incomplete: 8 shortest-path errors | failed: container OOM-killed during the single-write workload |

"Pass" means every planned operation ran with no error, timeout or budget abort, and every answer matched the ground truth. The ehgraph-over-Bolt M runs are marked FAIL/incomplete by the harness; their partial results (the single-write latencies and every later workload) are not used in any table, chart or text of this report; only the bulk load and the RSS after load, which completed before the writes began, are shown (Section 3.9).

### 3.5 Per-workload results

Latency cells show **p50 / p99 in ms**. Throughput is in elements or operations per second. ‡ ehgraph over Bolt is reported separately (Section 3.9). It ran on the same `e53f879` image, which includes the Bolt `TCP_NODELAY` fix. At size M its container was OOM-killed on both hosts during the single-write workload, so no M result is reported ("OOM-killed").

**Bulk load (elements/s, higher is better)**

| Engine | amd64 M | arm64 M | amd64 S | arm64 S |
|---|---:|---:|---:|---:|
| ehgraph (HTTP) | 91,709 | 45,179 | 112,201 | 44,161 |
| Neo4j CE | 53,208 | 42,898 | 37,280 | 35,153 |
| Memgraph | 90,215 | 65,419 | 90,600 | 83,315 |
| FalkorDB | 35,295 | 27,970 | 38,588 | 30,732 |
| ArcadeDB | 83,031 | 82,324 | 55,298 | 53,823 |
| NebulaGraph | 200,383 | 131,292 | 20,045 | 63,447 |
| JanusGraph | 27,925 | 23,764 | 20,388 | 18,044 |
| ehgraph over Bolt ‡ | OOM-killed | OOM-killed | 114,534 | 48,941 |

**Single write (ms, p50 / p99, lower is better). Default durability differs (Section 3.3).**

| Engine | amd64 M | arm64 M | amd64 S | arm64 S |
|---|---:|---:|---:|---:|
| ehgraph (HTTP) | 1.55 / 2.19 | 12.0 / 15.9 | 1.54 / 2.21 | 16.4 / 19.8 |
| Neo4j CE | 0.80 / 1.53 | 4.77 / 9.59 | 0.99 / 2.96 | 6.33 / 11.5 |
| Memgraph | 0.12 / 0.37 | 0.21 / 0.89 | 0.12 / 0.80 | 0.10 / 0.81 |
| FalkorDB | 0.10 / 0.32 | 0.99 / 2.20 | 0.093 / 0.32 | 0.95 / 2.09 |
| ArcadeDB | 0.50 / 1.04 | 1.51 / 3.17 | 0.66 / 1.15 | 1.57 / 2.61 |
| NebulaGraph | 0.29 / 0.59 | 3.43 / 5.63 | 0.29 / 0.52 | 3.54 / 5.81 |
| JanusGraph | 0.97 / 2.07 | 7.98 / 10.3 | 1.26 / 2.95 | 7.82 / 10.6 |
| ehgraph over Bolt ‡ | OOM-killed | OOM-killed | 1.55 / 2.79 | 12.9 / 17.9 |

ehgraph (HTTP) writes go through the `graph.upsert` tool. ehgraph over Bolt sends a Cypher `MATCH … CREATE`.

**Point read by id (ms, p50 / p99)**

| Engine | amd64 M | arm64 M | amd64 S | arm64 S |
|---|---:|---:|---:|---:|
| ehgraph (HTTP) | 0.23 / 0.35 | 0.90 / 1.82 | 0.22 / 0.31 | 0.92 / 1.57 |
| Neo4j CE | 0.31 / 0.73 | 1.69 / 3.53 | 0.40 / 1.03 | 1.55 / 2.57 |
| Memgraph | 0.11 / 0.19 | 0.083 / 0.51 | 0.11 / 0.18 | 0.087 / 0.75 |
| FalkorDB | 0.067 / 0.14 | 0.85 / 2.04 | 0.063 / 0.14 | 0.94 / 2.12 |
| ArcadeDB | 0.31 / 0.68 | 1.28 / 2.43 | 0.44 / 0.63 | 0.89 / 1.65 |
| NebulaGraph | 0.27 / 0.39 | 2.12 / 3.58 | 0.24 / 0.37 | 2.06 / 3.92 |
| JanusGraph | 0.35 / 0.97 | 2.79 / 4.29 | 0.34 / 1.32 | 2.50 / 4.04 |
| ehgraph over Bolt ‡ | OOM-killed | OOM-killed | 0.12 / 0.19 | 0.60 / 1.30 |

**1-hop out-neighbours (ms, p50 / p99)**

| Engine | amd64 M | arm64 M | amd64 S | arm64 S |
|---|---:|---:|---:|---:|
| ehgraph (HTTP) | 0.27 / 0.42 | 0.96 / 1.85 | 0.24 / 0.39 | 1.04 / 1.88 |
| Neo4j CE | 0.37 / 1.08 | 1.79 / 3.72 | 0.37 / 1.03 | 1.84 / 2.90 |
| Memgraph | 0.16 / 0.43 | 0.58 / 1.19 | 0.15 / 0.48 | 0.43 / 1.23 |
| FalkorDB | 0.097 / 0.28 | 0.99 / 2.19 | 0.092 / 0.23 | 1.08 / 2.17 |
| ArcadeDB | 0.51 / 0.99 | 1.51 / 2.93 | 0.45 / 0.98 | 1.08 / 2.03 |
| NebulaGraph | 0.35 / 0.67 | 2.25 / 3.92 | 0.24 / 0.44 | 2.20 / 3.81 |
| JanusGraph | 0.51 / 1.19 | 2.79 / 5.09 | 0.50 / 1.14 | 2.86 / 4.95 |
| ehgraph over Bolt ‡ | OOM-killed | OOM-killed | 0.18 / 0.50 | 0.71 / 1.48 |

**2-hop distinct-node count (ms, p50 / p99)**

| Engine | amd64 M | arm64 M | amd64 S | arm64 S |
|---|---:|---:|---:|---:|
| ehgraph (HTTP) | 0.54 / 3.02 | 1.73 / 5.40 | 0.50 / 1.70 | 1.67 / 3.60 |
| Neo4j CE | 0.31 / 0.88 | 1.79 / 3.84 | 0.33 / 0.58 | 1.62 / 2.74 |
| Memgraph | 0.15 / 0.55 | 0.56 / 1.49 | 0.15 / 0.45 | 0.54 / 1.07 |
| FalkorDB | 0.10 / 0.44 | 1.00 / 2.22 | 0.10 / 0.26 | 1.48 / 2.68 |
| ArcadeDB | 0.56 / 1.04 | 1.45 / 2.50 | 0.47 / 1.00 | 1.23 / 2.17 |
| NebulaGraph | 0.81 / 2.56 | 4.31 / 7.28 | 0.59 / 1.41 | 4.07 / 6.30 |
| JanusGraph | 1.20 / 4.89 | 3.71 / 9.26 | 1.07 / 3.31 | 3.54 / 7.79 |
| ehgraph over Bolt ‡ | OOM-killed | OOM-killed | 0.37 / 1.74 | 1.29 / 3.53 |

**3-hop distinct-node count (ms, p50 / p99; 100 ops, so p99 ≈ maximum)**

| Engine | amd64 M | arm64 M | amd64 S | arm64 S |
|---|---:|---:|---:|---:|
| ehgraph (HTTP) | 9.10 / 53.6 | 12.6 / 60.2 | 5.62 / 38.4 | 8.81 / 46.8 |
| Neo4j CE | 1.19 / 6.00 | 2.88 / 7.13 | 0.65 / 1.69 | 2.55 / 4.26 |
| Memgraph | 1.47 / 6.58 | 2.57 / 10.8 | 0.75 / 2.12 | 1.49 / 4.19 |
| FalkorDB | 0.96 / 3.78 | 2.26 / 5.68 | 0.75 / 2.64 | 2.25 / 5.07 |
| ArcadeDB | 1.70 / 6.89 | 3.08 / 8.34 | 1.77 / 5.08 | 3.03 / 7.64 |
| NebulaGraph | 5.45 / 22.6 | 13.2 / 48.5 | 3.51 / 13.8 | 10.0 / 30.6 |
| JanusGraph | 10.4 / 53.1 | 19.1 / 83.3 | 6.95 / 26.6 | 14.2 / 37.2 |
| ehgraph over Bolt ‡ | OOM-killed | OOM-killed | 5.99 / 38.3 | 8.26 / 49.3 |

**Shortest directed path, max depth 6 (ms, p50 / p99; 100 ops, so p99 ≈ maximum)**

| Engine | amd64 M | arm64 M | amd64 S | arm64 S |
|---|---:|---:|---:|---:|
| ehgraph (HTTP) | 20.8 / 164 | 23.9 / 161 | 1.53 / 8.23 | 3.08 / 10.7 |
| Neo4j CE | 0.57 / 0.78 | 1.82 / 2.68 | 0.49 / 0.64 | 1.84 / 2.82 |
| Memgraph | 96.6 / 107 | 121 / 134 | 4.67 / 5.08 | 6.86 / 12.7 |
| FalkorDB | 5.70 / 8.09 | 7.61 / 13.2 | 1.30 / 2.42 | 2.83 / 4.64 |
| ArcadeDB | 0.63 / 3.34 | 1.44 / 4.02 | 0.46 / 2.85 | 1.31 / 4.00 |
| NebulaGraph | 2.58 / 14.4 | 6.91 / 22.8 | 0.91 / 10.5 | 3.77 / 18.4 |
| JanusGraph | 2,913 / 3,188 | 3,513 / 3,961 | 195 / 244 | 268 / 337 |
| ehgraph over Bolt ‡ | OOM-killed | OOM-killed | 21.5 / 138 [err 8] | 20.3 / 130 [err 8] |

**PageRank, whole graph (wall time in s), where the engine ships it.** Every engine was asked for damping 0.85, at most 50 iterations and tolerance 1e-6. The APIs accept different subsets of these parameters, so **the times measure different amounts of work and are not directly comparable**. All three engines' scores passed the accuracy check.

| Engine | amd64 M (s) | arm64 M (s) | amd64 S (s) | arm64 S (s) | Parameters the API accepted |
|---|---:|---:|---:|---:|---|
| ehgraph (HTTP) | n/a | n/a | n/a | n/a | n/a — ehgraph has no built-in PageRank |
| Neo4j CE | n/a | n/a | n/a | n/a | n/a — Neo4j Community ships no graph algorithms (GDS is a separate plugin) |
| Memgraph | 0.91 | 1.00 | 0.10 | 0.13 | damping 0.85; max_iterations 50; tolerance 1e-06 |
| FalkorDB | 0.55 | 0.50 | 0.064 | 0.081 | note algo.pageRank accepts no damping/iteration/tolerance arguments; FalkorDB defaults used |
| ArcadeDB | n/a | n/a | n/a | n/a | n/a — not benchmarked; PageRank is available as `CALL algo.pagerank` [^ec-8][^ec-16] |
| NebulaGraph | n/a | n/a | n/a | n/a | n/a — NebulaGraph PageRank needs the separate Spark-based nebula-algorithm |
| JanusGraph | 86.2 | 143 | 11.9 | 17.6 | damping 0.85; iterations 50; tolerance n/a (fixed iteration count) |

### 3.6 Charts

The charts are generated by the harness from the same result files of the 2026-12-13 rerun. A grey bar marks an incomplete or incorrect result, and "not run / failed" marks a workload with no usable result. Both apply only to ehgraph over Bolt: its shortest-path workload at size S, and its size-M runs, which failed (Section 3.9). In the published harness output, the size-M write-latency charts draw the partial ehgraph-bolt writes from the runs that were OOM-killed as grey bars (1.82 ms p50 on amd64, 16.7 ms on arm64, from 590 and 406 of 1,000 writes). Those partial figures are not results. In this report, those two charts were redrawn with the harness's own chart code (`report.py`), unchanged except that the ehgraph-bolt M write row is shown as "not run / failed"; every other chart is the published harness output, unchanged. The size-M load, footprint and host-comparison charts show the ehgraph-bolt bulk load and RSS after load. The load runs through the HTTP `graph.upsert` tool and completed with correct counts before the writes began; it is not a Bolt measurement (Section 3.9).

**Host comparison**

![Size M, amd64 versus arm64](images/graph-db-eval/compare-M-amd64-vs-arm64.png)

![Size S, amd64 versus arm64](images/graph-db-eval/compare-S-amd64-vs-arm64.png)

**amd64, size M**

![amd64, size M: Bulk load throughput](images/graph-db-eval/amd64-M-load.png)

![amd64, size M: Single-write latency (default durability — not like-for-like)](images/graph-db-eval/amd64-M-write_latency.png)

![amd64, size M: Read latency, p50 bar and p99 tick](images/graph-db-eval/amd64-M-read_latency.png)

![amd64, size M: 1-hop throughput at 1, 8 and 32 clients](images/graph-db-eval/amd64-M-concurrency.png)

![amd64, size M: Memory and disk after load](images/graph-db-eval/amd64-M-footprint.png)

**arm64, size M**

![arm64, size M: Bulk load throughput](images/graph-db-eval/arm64-M-load.png)

![arm64, size M: Single-write latency (default durability — not like-for-like)](images/graph-db-eval/arm64-M-write_latency.png)

![arm64, size M: Read latency, p50 bar and p99 tick](images/graph-db-eval/arm64-M-read_latency.png)

![arm64, size M: 1-hop throughput at 1, 8 and 32 clients](images/graph-db-eval/arm64-M-concurrency.png)

![arm64, size M: Memory and disk after load](images/graph-db-eval/arm64-M-footprint.png)

**amd64, size S**

![amd64, size S: Bulk load throughput](images/graph-db-eval/amd64-S-load.png)

![amd64, size S: Single-write latency (default durability — not like-for-like)](images/graph-db-eval/amd64-S-write_latency.png)

![amd64, size S: Read latency, p50 bar and p99 tick](images/graph-db-eval/amd64-S-read_latency.png)

![amd64, size S: 1-hop throughput at 1, 8 and 32 clients](images/graph-db-eval/amd64-S-concurrency.png)

![amd64, size S: Memory and disk after load](images/graph-db-eval/amd64-S-footprint.png)

**arm64, size S**

![arm64, size S: Bulk load throughput](images/graph-db-eval/arm64-S-load.png)

![arm64, size S: Single-write latency (default durability — not like-for-like)](images/graph-db-eval/arm64-S-write_latency.png)

![arm64, size S: Read latency, p50 bar and p99 tick](images/graph-db-eval/arm64-S-read_latency.png)

![arm64, size S: 1-hop throughput at 1, 8 and 32 clients](images/graph-db-eval/arm64-S-concurrency.png)

![arm64, size S: Memory and disk after load](images/graph-db-eval/arm64-S-footprint.png)

### 3.7 Concurrency scaling

Closed-loop clients run 1-hop queries; each client process sends its next request when the previous one returns. "Client CPU" is the CPU the client processes used during the measured window. Where it approaches the cores left over on the host, the client, not the database, is the limit.

**Size M** (ehgraph over Bolt has no M row: its container was OOM-killed before the concurrency workloads; Section 3.9)

| Engine | Host | ops/s @1 | ops/s @8 | ops/s @32 | p50 @32 (ms) | p99 @32 (ms) | Client CPU @32 (cores) |
|---|---|---:|---:|---:|---:|---:|---:|
| ehgraph (HTTP) | amd64 | 3,843 | 20,338 | 37,378 | 0.77 | 1.66 | 21.8 |
| ehgraph (HTTP) | arm64 | 874 | 10,123 | 33,221 | 0.89 | 2.10 | 15.0 |
| Neo4j CE | amd64 | 4,318 | 26,565 | 38,918 | 0.75 | 1.89 | 18.4 |
| Neo4j CE | arm64 | 626 | 7,978 | 29,257 | 0.99 | 2.71 | 11.4 |
| Memgraph | amd64 | 5,776 | 33,124 | 36,776 | 0.56 | 6.73 | 13.6 |
| Memgraph | arm64 | 2,735 | 34,093 | 43,430 | 0.63 | 2.52 | 12.8 |
| FalkorDB | amd64 | 9,787 | 59,162 | 71,205 | 0.36 | 1.12 | 8.63 |
| FalkorDB | arm64 | 1,142 | 21,008 | 52,524 | 0.59 | 1.20 | 6.97 |
| ArcadeDB | amd64 | 3,760 | 23,524 | 35,109 | 0.81 | 1.84 | 20.7 |
| ArcadeDB | arm64 | 1,336 | 11,154 | 29,861 | 0.98 | 2.59 | 13.6 |
| NebulaGraph | amd64 | 3,820 | 19,580 | 15,222 | 0.73 | 63.6 | 2.79 |
| NebulaGraph | arm64 | 430 | 11,232 | 14,500 | 1.10 | 46.9 | 2.47 |
| JanusGraph | amd64 | 2,998 | 15,308 | 22,769 | 1.23 | 6.64 | 7.87 |
| JanusGraph | arm64 | 339 | 5,908 | 13,662 | 2.23 | 4.27 | 5.79 |

**Size S**

| Engine | Host | ops/s @1 | ops/s @8 | ops/s @32 | p50 @32 (ms) | p99 @32 (ms) | Client CPU @32 (cores) |
|---|---|---:|---:|---:|---:|---:|---:|
| ehgraph (HTTP) | amd64 | 3,908 | 20,380 | 37,460 | 0.77 | 1.68 | 21.8 |
| ehgraph (HTTP) | arm64 | 961 | 10,107 | 33,041 | 0.89 | 2.12 | 15.0 |
| Neo4j CE | amd64 | 4,345 | 25,889 | 39,028 | 0.74 | 1.96 | 18.3 |
| Neo4j CE | arm64 | 822 | 8,024 | 29,289 | 0.99 | 2.74 | 11.4 |
| Memgraph | amd64 | 5,731 | 32,960 | 38,872 | 0.53 | 6.32 | 14.5 |
| Memgraph | arm64 | 2,359 | 34,936 | 43,937 | 0.61 | 2.50 | 12.8 |
| FalkorDB | amd64 | 10,094 | 60,705 | 73,976 | 0.35 | 1.05 | 8.97 |
| FalkorDB | arm64 | 858 | 22,454 | 54,543 | 0.57 | 1.13 | 7.16 |
| ArcadeDB | amd64 | 3,846 | 24,832 | 35,577 | 0.79 | 1.85 | 20.9 |
| ArcadeDB | arm64 | 1,266 | 10,913 | 30,076 | 0.98 | 2.58 | 13.7 |
| NebulaGraph | amd64 | 3,841 | 20,289 | 15,932 | 0.71 | 62.9 | 2.89 |
| NebulaGraph | arm64 | 437 | 11,723 | 15,099 | 1.06 | 46.6 | 2.52 |
| JanusGraph | amd64 | 3,211 | 16,087 | 26,102 | 1.06 | 8.09 | 9.16 |
| JanusGraph | arm64 | 330 | 6,129 | 15,057 | 2.05 | 3.57 | 6.30 |
| ehgraph over Bolt ‡ | amd64 | 4,808 | 27,293 | 46,499 | 0.62 | 1.63 | 19.7 |
| ehgraph over Bolt ‡ | arm64 | 990 | 11,821 | 39,298 | 0.73 | 2.05 | 13.5 |

**Observations (size M):**

- **Single client.** Every engine served fewer single-client 1-hop operations per second on arm64 than on amd64.
  - For example: FalkorDB 9,787 against 1,142 ops/s; Neo4j 4,318 against 626 ops/s; ehgraph 3,843 against 874 ops/s.
  - The 1-hop median was also higher on arm64 for every engine.
  - Not every single-operation figure was worse on arm64: Memgraph's point-read median was lower on arm64 (0.083 against 0.11 ms). In the 2026-12-09 runs FalkorDB's shortest-path median was also lower on arm64; in the rerun it was not (7.61 against 5.70 ms; Section 3.12).
  - The data shows a host and client effect common to all engines. It does not show which part of the arm64 setup causes it.
- **32 clients.** The gap narrows at 32 clients.
  - Memgraph was faster on arm64 (43,430 against 36,776 ops/s). JanusGraph, which was also faster on arm64 in the 2026-12-09 runs, was not in the rerun (13,662 against 22,769 ops/s).
  - FalkorDB stayed highest on both hosts (71,205 and 52,524 ops/s).
- **Client-limited results.** After the database's 8-CPU quota, about 24 cores remain for the client on amd64 and about 12 on arm64 [236].
  - On amd64 at 32 clients, the client used 20.7 cores for ArcadeDB, 21.8 for ehgraph, 18.4 for Neo4j and 13.6 for Memgraph. Those four engines form a cluster at 35,109–38,918 ops/s.
  - On arm64 the client used 11.4–15.0 cores for the same four engines, close to or above the free cores.
  - **These 32-client figures are client-limited, and the ranking within the cluster should not be read as an engine ranking.** The same applies to ehgraph over Bolt at S (19.7 cores on amd64, 13.5 on arm64).
- **Server-side limits.**
  - NebulaGraph's throughput fell from 8 to 32 clients at both sizes on amd64 (M: 19,580 to 15,222 ops/s), with the client using under 3 cores. Its p99 at 32 clients was 63.6 ms (amd64) and 46.9 ms (arm64), the highest of the seven.
  - JanusGraph's 32-client throughput on amd64 at M was 22,769 ops/s in the rerun, against 5,629 ops/s in the 2026-12-09 runs with the same image. The server-side drop from S to M reported in revision 5.1 did not recur (Section 3.12).

### 3.8 Footprint

Memory is cgroup anonymous RSS. The peak column is the cgroup's peak memory during load and includes page cache. Disk is the size of the database's data volume after load.

**Size M**

| Engine | Host | RSS idle, before load (MiB) | RSS after load (MiB) | RSS after benchmark (MiB) | cgroup memory peak during load, incl. page cache (MiB) | Data volume after load (MiB) |
|---|---|---:|---:|---:|---:|---:|
| ehgraph (HTTP) | amd64 | – | 4,119 | 7,137 | 4,667 | 297 |
| ehgraph (HTTP) | arm64 | 1 | 4,125 | 7,151 | 4,661 | 297 |
| Neo4j CE | amd64 | 3,632 | 3,833 | 4,016 | 4,294 | 900 |
| Neo4j CE | arm64 | 3,626 | 3,818 | 3,973 | 4,280 | 900 |
| Memgraph | amd64 | 526 | 800 | 788 | 1,142 | 141 |
| Memgraph | arm64 | 516 | 770 | 745 | 1,029 | 141 |
| FalkorDB | amd64 | 7 | 153 | 128 | 677 | 0.00 |
| FalkorDB | arm64 | 7 | 543 | 160 | 744 | 0.00 |
| ArcadeDB | amd64 | 86 | 133 | 255 | 6,226 | 78.3 |
| ArcadeDB | arm64 | 90 | 135 | 243 | 6,262 | 133 |
| NebulaGraph | amd64 | 55 | 313 | 285 | 655 | 172 |
| NebulaGraph | arm64 | 56 | 331 | 396 | 647 | 172 |
| JanusGraph | amd64 | 5,301 | 5,528 | 5,671 | 5,663 | 113 |
| JanusGraph | arm64 | 5,361 | 5,639 | 5,734 | 5,773 | 104 |

**Size S**

| Engine | Host | RSS idle, before load (MiB) | RSS after load (MiB) | RSS after benchmark (MiB) | cgroup memory peak during load, incl. page cache (MiB) | Data volume after load (MiB) |
|---|---|---:|---:|---:|---:|---:|
| ehgraph (HTTP) | amd64 | 1 | 413 | 760 | 472 | 29.0 |
| ehgraph (HTTP) | arm64 | 1 | 416 | 769 | 470 | 29.0 |
| Neo4j CE | amd64 | 3,631 | 3,707 | 3,896 | 4,169 | 516 |
| Neo4j CE | arm64 | 3,613 | 3,700 | 3,867 | 4,118 | 516 |
| Memgraph | amd64 | 528 | 727 | 641 | 1,323 | 14.2 |
| Memgraph | arm64 | 525 | 647 | 604 | 1,158 | 14.2 |
| FalkorDB | amd64 | 7 | 163 | 42 | 201 | 0.00 |
| FalkorDB | arm64 | 8 | 158 | 64 | 195 | 0.00 |
| ArcadeDB | amd64 | 89 | 133 | 260 | 1,602 | 67.5 |
| ArcadeDB | arm64 | 85 | 124 | 231 | 1,579 | 67.5 |
| NebulaGraph | amd64 | 55 | 120 | 178 | 323 | 23.1 |
| NebulaGraph | arm64 | 56 | 158 | 269 | 320 | 23.1 |
| JanusGraph | amd64 | 5,298 | 5,376 | 5,474 | 5,570 | 28.6 |
| JanusGraph | arm64 | 5,363 | 5,530 | 5,651 | 5,645 | 28.6 |

**Reading the footprint:**

- **Neo4j and JanusGraph.** Their RSS is dominated by memory they reserve at start-up, before any data is loaded. Neo4j had 3,632 MiB resident when idle on amd64 at M (heap set to 40% and page cache to 30% of the limit). JanusGraph had 5,301 MiB (heap set to 60%). Their RSS mostly reflects that configuration, not data size. Neo4j's volume already held 516 MiB before load.
- **ehgraph grows with the data.**
  - Its RSS after load went from 413 MiB at S to 4,119 MiB at M on amd64.
  - It grew further during the benchmark, to 7,137 MiB at M on amd64 (7,151 MiB on arm64), against an 8 GiB limit.
  - The harness gave its cached head view up to 40% of the memory limit [236].
  - It was the highest data-driven memory use in the test.
  - The ehgraph-over-Bolt M runs, which load through the same HTTP path, had the same RSS after load (4,101 MiB amd64, 4,099 MiB arm64) and were then OOM-killed during single Cypher writes (Section 3.9).
- **Smallest after-load RSS.** ArcadeDB (133 MiB at M on amd64), FalkorDB (153 MiB amd64) and NebulaGraph (313 MiB amd64). ArcadeDB's cgroup peak during load was much higher: 6,226 MiB on amd64.
- **FalkorDB disk** is 0.00 MiB for the reason given in Section 3.3.

### 3.9 ehgraph over Bolt (reported separately)

ehgraph's optional Bolt listener was measured using the official Neo4j Python driver and the same Cypher text as Neo4j.

**Before and after the `TCP_NODELAY` fix.** In the 2026-12-09 runs (image `e709836`, size S only) the results reflected a **defect in the measured build**: the listener did not set `TCP_NODELAY` and wrote each Bolt message separately, so the client's delayed ACK stalled responses by about 40 ms (noetl/ehgraph#33 [235][^r6-2]). PR #35, `fix(bolt): set TCP_NODELAY on accepted sockets (#33)`, merged on 2026-12-10 at 09:20 PST and fixed it; #33 was closed the same day [^r6-1][^r6-2]. The rerun image `e53f879` contains that fix and four later merged PRs that touch the Cypher write path and the transaction conflict check (#37, #38, #40, #41; Section 0) [^r6-3][^r6-4][^r6-5][^r6-6]. We did not measure the PRs one at a time, so the changes below are attributed to the `e53f879` build as a whole.

| Workload, size S (ms, p50 / p99, unless noted) | amd64, `e709836` (2026-12-09) | amd64, `e53f879` (2026-12-13) | arm64, `e709836` (2026-12-09) | arm64, `e53f879` (2026-12-13) |
|---|---:|---:|---:|---:|
| Single write (Cypher `MATCH … CREATE`) | 250 / 715 | 1.55 / 2.79 | 271 / 282 | 12.9 / 17.9 |
| Point read | 41.1 / 45.0 | 0.12 / 0.19 | 41.9 / 43.2 | 0.60 / 1.30 |
| 1-hop | 41.2 / 44.8 | 0.18 / 0.50 | 42.1 / 43.6 | 0.71 / 1.48 |
| 2-hop | 42.0 / 44.0 | 0.37 / 1.74 | 43.0 / 45.7 | 1.29 / 3.53 |
| 3-hop | 48.1 / 85.1 | 5.99 / 38.3 | 50.8 / 90.8 | 8.26 / 49.3 |
| Shortest path | 60.1 / 167 [err 8] | 21.5 / 138 [err 8] | 59.1 / 137 [err 8] | 20.3 / 130 [err 8] |
| 1-hop ops/s at 1 / 8 / 32 clients | 23.6 / 192 / 769 | 4,808 / 27,293 / 46,499 | 23.8 / 190 / 763 | 990 / 11,821 / 39,298 |
| Client CPU at 32 clients (cores) | 0.51 | 19.7 | 0.51 | 13.5 |

**Size S on `e53f879`:**

- **Read latency.** The ~40 ms per-request stall is gone. Point, 1-hop and 2-hop medians over Bolt were 0.12, 0.18 and 0.37 ms on amd64, lower than ehgraph's own HTTP endpoint at the same size (0.22, 0.24 and 0.50 ms). On arm64 they were 0.60, 0.71 and 1.29 ms (HTTP: 0.92, 1.04 and 1.67 ms). 3-hop medians were close to HTTP (5.99 against 5.62 ms on amd64; 8.26 against 8.81 ms on arm64).
- **Throughput.** 32-client 1-hop throughput was 46,499 ops/s (amd64) and 39,298 ops/s (arm64), against 769 and 763 ops/s before the fix and 37,460 and 33,041 ops/s through HTTP. The client used 19.7 and 13.5 cores, so these figures are probably client-limited (Section 3.7).
- **Writes.** Single Cypher writes had a median of 1.55 ms (amd64) and 12.9 ms (arm64), against 250 ms and 271 ms on `e709836`. The HTTP `graph.upsert` path took 1.54 ms and 16.4 ms at the same size. **At size S, single Cypher writes over Bolt are no longer slower than the tool endpoint.**
- **Shortest path is still incomplete** on both hosts: 8 of 100 queries failed with "pattern expansion budget exhausted" from ehgraph's Cypher engine. The completed queries' median (21.5 ms amd64, 20.3 ms arm64) is well above the HTTP `graph.path` tool (1.53 and 3.08 ms).
- Bulk load went through the HTTP `graph.upsert` tool and is not a Bolt measurement.

**Size M: attempted, container OOM-killed on both hosts.** ehgraph over Bolt was run at size M for the first time. On both hosts the ehgraph container was killed by the memory-cgroup OOM killer during the single-write workload (1,000 Cypher `MATCH … CREATE` writes) and exited with code 137. On amd64 the kernel logged at 22:54:46 PST "Memory cgroup out of memory: Killed process … (ehgraph) … anon-rss:8370964kB"; arm64 showed the same exit code and pattern. 590 of 1,000 writes (amd64) and 406 (arm64) completed before the kill; the rest failed with "connection refused", and every later workload failed because the server was gone. The harness marks both runs FAIL/incomplete, and **we report no Bolt latencies at size M**: the partial write latencies are not usable results. RSS after load was about 4.1 GiB on both hosts (4,101 and 4,099 MiB), the same as the HTTP M runs (4,119 and 4,125 MiB). The HTTP M runs, whose single writes use `graph.upsert`, survived; on amd64 the container's memory after the benchmark was 7.48 GB of 8.59 GB. The run was not repeated with a larger memory limit (limits were kept identical for comparability), and the cause was not investigated further; this is reported as observed.

### 3.10 Caveats

- **Single node, Community/free editions.** Each engine ran as one instance with near-default settings. Clustering, replication, HA failover, enterprise security and production tuning were not exercised. Neo4j is Community 5.26.35, which has no GDS. JanusGraph used BerkeleyDB JE, which does not represent a Cassandra or ScyllaDB deployment.
- **Small graphs.** M (about 1.1 million elements) fits easily in memory for every engine. Results at production scale, or for graphs larger than RAM, may differ materially.
- **Python client overhead.** Every operation goes through a Python driver, which adds per-call cost and compresses differences below one millisecond. Client and database share the host.
  - At 32 clients, the client used up to 21.8 cores on amd64 and 15.0 cores on arm64.
  - Several 32-client results are therefore close to client-bound (Section 3.7).
  - The clients are closed-loop, which understates latency under load compared with an open arrival rate.
- **arm64 single-client latency was higher across all engines.** On arm64, the 1-hop median was higher, and single-client 1-hop throughput lower, for every engine through its main interface. This is a host and client effect common to all engines. Our data does not isolate its cause, and it should not be read as an engine-specific arm64 weakness.
- **Durability defaults differ** (Section 3.3), so write latencies are not like-for-like.
- **PageRank stopping rules differ.**
  - Memgraph honoured damping, a 50-iteration cap and a 1e-6 tolerance.
  - JanusGraph's TinkerPop `pageRank()` ran a fixed 50 iterations.
  - FalkorDB's `algo.pageRank` accepts no parameters and used its own defaults.
  - The wall times measure different amounts of work. ehgraph, Neo4j CE and NebulaGraph have no built-in PageRank. ArcadeDB has one (`CALL algo.pagerank`), but it was not benchmarked [^ec-8][^ec-16].
- **Per-query timeouts are enforced differently.**
  - Neo4j, Memgraph, FalkorDB and JanusGraph cancel a timed-out query on the server.
  - ehgraph and NebulaGraph rely on the client giving up, so the server may keep working on an abandoned query.
  - ArcadeDB has a server setting applied, but its enforcement was not tested in this evaluation.
  - No query timed out in the runs reported here.
- **Memgraph and ArcadeDB had a global 30-second server timeout.** It also applied to load batches and, for Memgraph, to PageRank. No failures resulted.
- **Idiomatic queries differ.** Semantics were fixed, but each engine used its normal syntax: Cypher `WITH DISTINCT`, Memgraph `*BFS`, nGQL `GO … STEPS`, ArcadeDB `TRAVERSE`, Gremlin `repeat()`. The correctness checks confirm that all returned the same answers.
- **ehgraph over Bolt** was measured separately on `e53f879`, which includes the `TCP_NODELAY` fix for noetl/ehgraph#33 (PR #35) [235][^r6-1]. At size S its shortest-path workload was incomplete (8 errors per host). At size M the container was OOM-killed during the single-write workload on both hosts, so there is no M result (Section 3.9).
- **Run-to-run variation is material.** Revision 6 is one fresh run per configuration. Compared with the 2026-12-09 runs, several metrics of engines with identical images moved by up to about 5× (Section 3.12). Treat small differences as ties, and confirm any difference that matters for a decision with repeated runs.

### 3.11 Limitations and next steps

**Limitations.**

- **Single node only.** No cluster, replication or HA failover was tested.
- **Durability not normalised.** ehgraph, Neo4j and JanusGraph sync on every commit by default; Memgraph, FalkorDB, NebulaGraph and ArcadeDB do not (Section 3.3). Write results compare different guarantees.
- **Some engine versions are older than the latest.** NebulaGraph 3.8.0 dates from May 2024; it is still the release marked "Latest" on the project's GitHub releases page [245]. Versions used for the others: Neo4j CE 5.26.35, Memgraph 3.9.0, FalkorDB 4.22.6, ArcadeDB 26.12.1, JanusGraph 1.2.0, ehgraph 0.1.0 (image `e53f879`; `e709836` in the 2026-12-09 runs) (Section 3.2). Latest releases as of 11 Dec 2026: Neo4j 2026.11.0 (10 Dec) and 5.26.35 LTS (8 Dec) [^vg1-20][^vg1-21]; Memgraph 3.15.0 (9 Dec) [^vg1-22]; FalkorDB 6.2.1 marked Latest, with 4.24.0 (10 Dec) on the 4.x line [^vg1-23]; ArcadeDB 26.12.1 [^vg1-24]; JanusGraph 1.2.0 [^vg1-25]. Neo4j (on the 5.26 LTS line), ArcadeDB and JanusGraph were current; Memgraph and FalkorDB were not. The rerun deliberately kept the same pinned images for comparability.
- **32-client results are client-bound for the fastest engines** (Sections 3.7 and 3.10).
- **Two runs, no repeats within a run.** One run per configuration on 2026-12-09 and one on 2026-12-13; no confidence intervals. The comparison in Section 3.12 shows material run-to-run variation.
- **ehgraph over Bolt at size M has no result.** The container was OOM-killed on both hosts during single Cypher writes (Section 3.9).
- **Unexplained FalkorDB host differences.** In the 2026-12-09 runs FalkorDB's M shortest-path median was lower on arm64 than on amd64 (7.38 against 28.2 ms); in the rerun it was not (7.61 against 5.70 ms). Its RSS after load at M was again higher on arm64 (543 against 153 MiB). We have no explanation for either.
- **No TLS or authentication.** All benchmarks ran without TLS and without authentication.

**Next steps.**

1. Proof of concept on the organisation's own workload and data.
2. Cluster and HA tests (replication, failover, read scaling) for the shortlisted engines.
3. Durability-normalised write tests (sync every commit on every engine, then the production setting).
4. Repeated runs with confidence intervals.
5. For ehgraph: a Bolt run at size M once the OOM during single Cypher writes is understood, first with the same 8 GiB limit.

### 3.12 Rerun vs 2026-12-09

Both result sets used the same harness, hosts, limits, client image, driver versions and, for every engine except ehgraph, the same image digests. Differences for the six other engines are therefore **run-to-run variation**; the data does not show their causes. Differences for ehgraph mix the code changes listed in Section 0 with the same variation, and the two cannot be separated from one run each, except where the change is far larger than any variation seen elsewhere (Bolt, Section 3.9).

**Size M, 2026-12-09 → 2026-12-13** (p50 in ms unless noted)

| Engine | Host | Bulk load (elements/s) | Single write | Point read | 3-hop | Shortest path | 1-hop ops/s, 32 clients |
|---|---|---:|---:|---:|---:|---:|---:|
| ehgraph (HTTP) | amd64 | 81,209 → 91,709 | 1.47 → 1.55 | 0.23 → 0.23 | 9.63 → 9.10 | 21.2 → 20.8 | 37,299 → 37,378 |
| ehgraph (HTTP) | arm64 | 39,552 → 45,179 | 14.5 → 12.0 | 0.89 → 0.90 | 13.1 → 12.6 | 25.0 → 23.9 | 33,165 → 33,221 |
| Neo4j CE | amd64 | 52,676 → 53,208 | 0.80 → 0.80 | 0.30 → 0.31 | 1.21 → 1.19 | 0.54 → 0.57 | 36,043 → 38,918 |
| Neo4j CE | arm64 | 34,688 → 42,898 | 3.62 → 4.77 | 1.59 → 1.69 | 4.40 → 2.88 | 2.54 → 1.82 | 29,224 → 29,257 |
| Memgraph | amd64 | 88,160 → 90,215 | 0.12 → 0.12 | 0.11 → 0.11 | 1.41 → 1.47 | 96.2 → 96.6 | 36,903 → 36,776 |
| Memgraph | arm64 | 69,614 → 65,419 | 0.34 → 0.21 | 0.084 → 0.083 | 2.32 → 2.57 | 143 → 121 | 43,494 → 43,430 |
| FalkorDB | amd64 | 35,091 → 35,295 | 0.11 → 0.10 | 0.068 → 0.067 | 2.00 → 0.96 | 28.2 → 5.70 | 75,501 → 71,205 |
| FalkorDB | arm64 | 28,353 → 27,970 | 1.50 → 0.99 | 0.95 → 0.85 | 2.31 → 2.26 | 7.38 → 7.61 | 52,737 → 52,524 |
| ArcadeDB | amd64 | 83,060 → 83,031 | 0.49 → 0.50 | 0.32 → 0.31 | 1.75 → 1.70 | 0.53 → 0.63 | 34,334 → 35,109 |
| ArcadeDB | arm64 | 84,098 → 82,324 | 1.31 → 1.51 | 1.06 → 1.28 | 2.95 → 3.08 | 1.40 → 1.44 | 29,493 → 29,861 |
| NebulaGraph | amd64 | 208,408 → 200,383 | 0.30 → 0.29 | 0.25 → 0.27 | 5.05 → 5.45 | 2.59 → 2.58 | 15,764 → 15,222 |
| NebulaGraph | arm64 | 133,415 → 131,292 | 3.48 → 3.43 | 2.04 → 2.12 | 12.9 → 13.2 | 6.67 → 6.91 | 14,524 → 14,500 |
| JanusGraph | amd64 | 27,687 → 27,925 | 0.91 → 0.97 | 0.39 → 0.35 | 11.3 → 10.4 | 3,987 → 2,913 | 5,629 → 22,769 |
| JanusGraph | arm64 | 23,760 → 23,764 | 7.51 → 7.98 | 2.58 → 2.79 | 19.2 → 19.1 | 3,678 → 3,513 | 13,828 → 13,662 |

**Per engine:**

- **ehgraph (HTTP).** Point, 1-hop, 3-hop and shortest-path medians and 32-client throughput at M were within 6% of the earlier run on both hosts. Bulk load was higher on amd64 (M 81,209 → 91,709 and S 67,707 → 112,201 elements/s), and so was 32-client throughput at S on amd64 (30,726 → 37,460 ops/s). arm64 single writes moved in both directions (M 14.5 → 12.0 ms, S 14.1 → 16.4 ms). These changes cannot be attributed to code or to variation from one run each. ehgraph remained the slowest engine on single writes, at both sizes and on both hosts.
- **ehgraph over Bolt.** At size S, read medians fell from about 41 ms to 0.12 ms (amd64 point read) and single Cypher writes from 250 ms to 1.55 ms (amd64), far beyond any variation seen for the other engines; this is the effect of the `e53f879` build (Section 3.9). Size M, not run before, failed with an OOM kill.
- **FalkorDB (unchanged image).** amd64 M shortest-path median 28.2 → 5.70 ms, 3-hop median 2.00 → 0.96 ms and PageRank 1.56 → 0.55 s; amd64 S 32-client throughput 50,962 → 73,976 ops/s.
- **JanusGraph (unchanged image).** amd64 M 32-client throughput 5,629 → 22,769 ops/s (8 clients: 4,878 → 15,308 ops/s); amd64 M shortest path 3,987 → 2,913 ms p50 and 9,534 → 3,188 ms p99; PageRank 93.2 → 86.2 s.
- **NebulaGraph (unchanged image).** amd64 S bulk load 74,416 → 20,045 elements/s, while amd64 M load stayed close (208,408 → 200,383).
- **Neo4j CE (unchanged image).** arm64 M: bulk load 34,688 → 42,898 elements/s, 3-hop 4.40 → 2.88 ms, shortest path 2.54 → 1.82 ms, single write 3.62 → 4.77 ms. arm64 S bulk load 28,806 → 35,153 elements/s.
- **Memgraph (unchanged image).** arm64 M shortest path 143 → 121 ms and single write 0.34 → 0.21 ms; the other amd64 M figures in the table above changed by less than 5%, but 8-client throughput at M rose from 24,409 to 33,124 ops/s.
- **ArcadeDB (unchanged image).** amd64 S bulk load 48,431 → 55,298 elements/s; arm64 M point read 1.06 → 1.28 ms; arm64 M data volume after load 95.9 → 133 MiB.

**What held in both runs.** FalkorDB had the highest 32-client throughput on both hosts at M. NebulaGraph loaded fastest at M on both hosts. Neo4j and ArcadeDB had the two lowest shortest-path medians at M on amd64 (their order swapped), and ArcadeDB the lowest on arm64. JanusGraph had the slowest shortest path. ehgraph (HTTP) had the slowest single writes and the highest data-driven memory. Every engine except ehgraph over Bolt passed every correctness check. These are the findings the rest of this report relies on.

---

## 4. Comparison matrix

### 4.1 Architecture, scaling and licensing matrix

Key: **EE** = Enterprise/commercial edition, **CE** = Community/free edition, **OSS** = open source.

| Product | Model & query languages | Architecture | Sharding / partitioning | Replication / HA | Licence | Managed offering | Kubernetes |
|---|---|---|---|---|---|---|---|
| **TigerGraph** | Property graph; GSQL, openCypher, GQL-style pattern matching; native vector type [1][3] | Native MPP, distributed (GPE/GSE, C++) [5] | Hash partitioning across nodes; can expand, shrink and repartition [6][7] | Replication factor; HA failover typically within 30 s; cross-region replication to a read-only DR cluster. All EE only [11][14][3] | Proprietary. CE free for internal use up to 300 GB, single server per editions page [10][3]; EE commercial | TigerGraph Savanna (AWS) [20] | Official Operator (Helm or kubectl plugin) [19] |
| **NebulaGraph** | Property graph; nGQL (partly openCypher-compatible) in OSS; ISO GQL in EE 5.x [28][29] | Distributed; graphd / metad / storaged; RocksDB storage [31][32] | Static hash on vertex ID; partition count fixed at space creation [32][33] | Multi-group Raft per partition; automatic leader election [32] | Apache 2.0 (OSS 3.x) [42]; EE 5.x commercial | NebulaGraph Cloud (AWS) [44] | NebulaGraph Operator (Apache 2.0) [40] |
| **Neo4j** | Labeled property graph; Cypher 25, broad GQL conformance; vector index [47][65] | Single instance (CE); Raft clusters with primaries and secondaries (EE) [48][50] | Composite databases (EE) [51]; property sharding via separately licensed Infinigraph [52] | Raft primaries, async secondaries (up to 20) [50] | GPLv3 (CE), commercial (EE) [55] | AuraDB (AWS, Azure, Google Cloud) [55] | Official Helm charts [61] |
| **Memgraph** | Property graph; openCypher dialect; MAGE algorithms [71][72] | In-memory C++; experimental on-disk mode [73] | None documented [74] | MAIN/REPLICA replication in CE; Raft coordinators with automatic failover in EE [74][78][79] | BSL 1.1 (CE; becomes Apache 2.0 on a change date in 2030 (2030-09-12 on the current master branch; the v3.9.0 tag carries a malformed date) [^vg1-1][^vg1-2][^vg1-3]); commercial EE [85] | Memgraph Cloud (AWS) [87] | Helm charts; Operator (work in progress) [83][79] |
| **FalkorDB** | Property graph on sparse matrices (GraphBLAS); openCypher; Redis/Valkey module [90] | Single process inside Redis/Valkey [92] | No single-graph sharding; a cluster spreads *different* graphs [93] | Async Redis replication; failover via Sentinel or Cluster [92][96] | SSPLv1 or AGPLv3 [102] | FalkorDB Cloud [98] | Redis Helm charts; KubeBlocks operator [100][101] |
| **Stardog** | RDF; SPARQL, GraphQL; virtual graphs; reasoning [106][107] | HA cluster (Coordinator and Participants plus ZooKeeper) [109] | None ("no sharding") [109] | Synchronous full replication; geo replicas (EE) [109][110][113] | Proprietary; free tier restricted [113][118] | Stardog Cloud [119] | Helm chart (`kube-stardog-stack`) [116] |
| **JanusGraph** | Property graph; Gremlin (Apache TinkerPop) [139] | Graph layer over Cassandra, ScyllaDB, HBase, Bigtable or BerkeleyDB, plus Elasticsearch, OpenSearch, Solr or Lucene index [140] | Inherited from the storage backend; random partitioning by default [141] | Inherited from the backend (e.g. Cassandra replication factor) [143] | Apache 2.0 [149] | None first-party; self-run on managed backends [151] | Docker image; no official Helm chart or operator found |
| **ArcadeDB** | Multi-model; SQL, Cypher, Gremlin, GraphQL, MongoDB, Redis; Bolt, PostgreSQL, MongoDB and Redis RESP wire protocols [154][155][^ec-7] | Embedded or server; HA via Apache Ratis (Raft) [157] | None for graph data (full copy per node) [158] | Raft leader plus replicas; automatic failover [157] | Apache 2.0, no enterprise edition [164] | None (AWS Marketplace machine image) [156] | Official Helm chart [162] |
| **Cosmos DB Gremlin** | Property graph; Gremlin subset (TinkerPop 3.4-era drivers) [170] | Managed; RU-based partitioned containers [171] | Partition key required; 20 GB per logical partition [171][172] | Multi-region including multi-region writes [176] | Commercial (consumption) [175] | Managed only | n/a |
| **Amazon Neptune** | Property graph (Gremlin, openCypher) and RDF (SPARQL); Analytics: openCypher, algorithms, vectors [185][188] | Managed; one writer plus up to 15 read replicas on shared storage [185] | None (storage up to 128 TiB) [190] | Multi-AZ failover; Global Database (up to 5 secondary regions) [194][191] | Commercial (consumption) [203] | Managed only | n/a |
| **GraphDB** | RDF 1.1, SPARQL 1.1, RDF-star; reasoning; GraphQL [123][136] | Single node (Free); Raft cluster (EE) [124] | None documented (replication only) [124] | Raft leader/followers; multi-region secondary clusters (EE) [124][125] | Proprietary: Free and Enterprise [130] | SaaS on AWS and Azure marketplaces [123] | Official Helm chart [133] |
| **ehgraph** | Labeled property graph (one label per node); openCypher subset; MCP/HTTP tools; optional Bolt [212][219] | Single process; append-only log, in-memory graph; also embeddable [211][218] | Deferred by design [216] | None today; replicas and warm standby not built [210][216] | Apache 2.0 [209] | None | Plain StatefulSet manifests, `replicas: 1`; no Helm chart [211][214] |
| **Google Cloud Spanner Graph** | Property graph defined over relational tables (`CREATE PROPERTY GRAPH`, no data migration); ISO GQL as a GoogleSQL extension, interoperable with SQL; no openCypher, no PostgreSQL dialect; vector (KNN/ANN) and full-text search [^sb-8][^sb-9][^sb-2] | Distributed Spanner engine; Paxos replication; TrueTime external consistency. Managed and Omni share the engine; Omni uses a software-defined TrueTime [^sb-7][^sa-34] | Automatic size- and load-based splits [^sa-33]; storage scales with nodes (10 TiB per node), no single maximum database size published [^sa-37] | Managed: regional 3 replicas in 3 zones (99.99%); dual-/multi-region up to 99.999% (Enterprise Plus) [^sa-35][^sb-1]. Omni: single-zone (≥3 servers), multi-zone, multi-cluster topologies; no SLA [^sa-1][^sa-7] | Commercial. Managed: consumption, graph needs Enterprise or Enterprise Plus [^sb-2]. Omni: free Developer edition (non-production), Commercial per-vCPU subscription by quote [^sa-5] | Managed Spanner (Google Cloud only); Omni self-managed on-premises, Google Cloud, AWS, Azure [^sb-6][^sb-11] | Managed: n/a. Omni: Helm chart (StatefulSets); no operator documented [^sa-1][^sa-2] |


### 4.2 Engineering, extensibility and client protocols (per product)

For each product: implementation language and runtime (with performance and security trade-offs), library and feature health, graph algorithms (available and planned), extensibility (plug-in points and isolation), and client protocols (security and performance). Sources accessed 2026-12-11.

#### ehgraph

**Language and runtime.** GitHub reports the repository as Rust (980,791 bytes), Python (125,491), Shell (105,260) and Dockerfile (3,403) [^ed-1]. The Python and Shell code is benchmark and operations tooling; the engine is a Rust workspace of eight crates (edition 2021, `rust-version = "1.83"`) on the Tokio async runtime with the axum HTTP stack [^ed-2]. It runs as one native process or embedded in a host process [^ed-3]. There is no garbage collector and no JIT warm-up. The trade-off sits elsewhere: the whole graph of every namespace is kept in memory, and the report measured the highest data-driven RSS of the seven engines (Section 3.8; §5.12). Memory safety: safe Rust by default. `unsafe` appears in `lock.rs` for the `libc::flock` data-directory lock [^ed-4]. We did not audit every file. Supply chain: 237 crates in `Cargo.lock` [^ed-5]. Direct dependencies include Arrow 53, Tokio, axum, `ureq` with TLS (for the backup client) and `jsonwebtoken` [^ed-2]. CI runs `cargo fmt`, `clippy -D warnings` and `cargo test` only; no `cargo audit`/`cargo deny` step is configured [^ed-6]. The repository lists no published security advisories [^ed-7].

**Library and feature health.** Workspace version 0.1.0, `publish = false` (not on crates.io) [^ed-2]. There are no GitHub releases [^ed-8]. The repository is not archived; as of 2026-12-11 the last push was 2026-12-10 [^ed-9], and the latest commits were the evaluation harness and the Bolt `TCP_NODELAY` fix [^ed-10]. PRs #37, #38, #40 and #41 (incremental head-view updates, write-skew detection, an indexed commit-time conflict check, background compaction) were merged on 2026-12-12 and 2026-12-13; the revision 6 rerun image `e53f879` includes them [^r6-3][^r6-4][^r6-5][^r6-6]. ehgraph has no own drivers. It relies on the official Neo4j drivers over Bolt and on plain HTTP/MCP clients [^ed-11][^ed-12]. Health verdict: active, single-project, pre-1.0, no release cadence.

**Algorithms.** No algorithm library. Built in are only `shortestPath` / `allShortestPaths` (one relationship pattern) and variable-length paths in Cypher [^ed-11]. `CALL` procedures are "❌ TODO" [^ed-11]. No centrality, community, similarity, embedding or vector features are documented. One Apache-2.0 codebase; no OSS/EE split [^ed-9]. Roadmap: the wiki lists GQL syntax (`ANY SHORTEST`, quantified paths), subqueries, Bolt TLS and read replicas [^ed-13][^ed-11]. No graph-algorithm roadmap is documented.

**Extensibility.** No UDF, procedure or plugin mechanism (`CALL` is not supported) [^ed-11]. Storage is a fixed custom change log with Arrow IPC snapshots; it is not pluggable (§5.12). Auth is built in (static bearer tokens with namespace grants); no auth plugin interface is documented [^ed-14]. Backup targets are a filesystem prefix or GCS, configured, not plugged in [^ed-14]. The extension model is the reverse: a Rust host embeds the engine as a crate, and the host can bind the Bolt listener itself (`ehgraph::bolt::serve`) [^ed-11][^ed-3]. Embedded mode shares the host's address space, so the host's own safety applies. Security implication: there is no in-database code execution surface.

**Client protocols.**

| Protocol | Encoding | TLS | Auth |
|---|---|---|---|
| MCP (`POST /mcp`, JSON-RPC 2.0) | HTTP/JSON | Not documented on the listener | Bearer token [^ed-12] |
| HTTP tools (`POST /v1/tools/{tool}`), `POST /v1/cypher`, Neo4j Query API v2 shape (`/db/{ns}/query/v2`) | HTTP/JSON | Not documented on the listener | Bearer token [^ed-12] |
| Bolt 5.0 / 4.4 (off unless `[bolt]` is set) | Binary PackStream | **None**: "plaintext: loopback, or put TLS in front"; TLS is "❌ TARGET" | `HELLO` credentials mapped to an ehgraph token [^ed-11][^ed-15] |

- **Security.** No native TLS or mTLS on any listener [^ed-11]. Plaintext is the only mode, so tokens cross the wire in clear unless a TLS proxy or loopback is used. The Bolt listener has no routing (`bolt://` only) [^ed-11]. Verdict: **adequate for production only on loopback or behind a TLS-terminating proxy or service-mesh mTLS**, with tokens kept out of plaintext networks. This matches §1.3.
- **Performance.** Bolt is a binary, pipelined protocol; the Neo4j Python driver pipelines RUN+PULL [^ed-16]. HTTP/MCP are JSON request/response. The Bolt figures of the 2026-12-09 runs (41–60 ms medians on image `e709836`) came from noetl/ehgraph#33: the listener did not set `TCP_NODELAY`, so Nagle plus delayed ACK added about 40 ms per request [^ed-17]. **#33 was closed on 2026-12-10 by PR #35**, merged the same day, which calls `set_nodelay(true)` after `accept()` [^ed-17][^ed-16]. The PR reported Bolt point-read p50 falling from about 41 ms to 0.10 ms on amd64 loopback (2,000-node graph, not our harness) [^ed-16]. The fix is in `bolt.rs` on `main` [^ed-15]; it is not in a release (there are none) [^ed-8]. **Our revision 6 rerun on `e53f879` includes the fix** and measured Bolt point-read p50 at 0.12 ms (amd64) and 0.60 ms (arm64) at size S, against 41.1 and 41.9 ms before, and 32-client 1-hop throughput of 46,499 and 39,298 ops/s, against 769 and 763 (Section 3.9). The slow single Cypher write (~240 ms) that PR #35 did "not address" [^ed-16] was tracked as #36 (the head view was rebuilt on every Cypher write); PR #37 advances the cached head view incrementally on commits and PR #41 adds background compaction and single-flight coalesced rebuilds [^r6-7][^r6-3][^r6-6]. On `e53f879`, single Cypher writes over Bolt took 1.55 ms p50 (amd64) and 12.9 ms (arm64) at size S, against 250 and 271 ms before, about as fast as `graph.upsert` over HTTP on amd64 and faster on arm64 (1.54 and 16.4 ms). At size M, however, the Bolt run was OOM-killed during the single-write workload on both hosts, so Bolt performance at M is unmeasured (Section 3.9).

#### Neo4j

**Language and runtime.**
- The public `neo4j/neo4j` repository is Java (70.0 % of bytes) and Scala (29.2 %) by GitHub's language count [^ea-1]. It builds with JDK 21. It holds Community Edition only. Enterprise Edition "includes additional closed-source components _not available in this repository_" [^ea-2]. Enterprise internals are therefore not publicly inspectable.
- Runtime: one JVM process. Memory is split into the JVM heap, which is "managed automatically by a garbage collector", and off-heap native memory, including the page cache (`server.memory.pagecache.size`) [^ea-3].
- Performance trade-off: the docs recommend setting the initial and maximum heap to the same value "to avoid unwanted full garbage collection pauses" [^ea-3]. Heap and page cache are reserved up front. That matches the report's footprint: at M, 3,632 MiB of the 3,833 MiB RSS was already resident when idle (§3.8, §5.3). JIT warm-up applies (JVM). We found no Neo4j-published warm-up figure.
- Security trade-off: Java is memory-safe, except for off-heap and native code paths. The engine pulls in a large Maven dependency tree (for example the Scala 2.13 runtime and snappy-java, declared in `pom.xml`) [^ea-2], so supply-chain exposure follows JVM library CVEs. Neo4j runs a Trust Center with a "Responsible Disclosure" route and a "Trust Center Updates" feed that lists security statements on third-party CVEs [^ea-4]. The GitHub repository publishes no security advisories (0 as of 2026-12-11) [^ea-5].

**Library and feature health.**
- Engine: active. The latest calendar release tag is `2026.11.0`, with its tag commit dated 2026-12-08. Monthly tags run from `2026.08.0` through `2026.11.0` [^ea-6]. The 5.26 LTS line is still patched: `5.26.35`, tag commit dated 2026-12-03 [^ea-6]. The default branch was pushed on 2026-12-10 [^ea-7].
- Official drivers and connectors are all active:

  | Component | Latest release | Date | Status |
  |---|---|---|---|
  | Java driver | 6.4.0 | 2026-12-07 | active [^ea-8] |
  | Python driver | 6.4.1 | 2026-10-15 | active [^ea-9] |
  | JavaScript driver | 6.3.2 | 2026-11-11 | active [^ea-10] |
  | Go driver | v6.4.0 | 2026-10-29 | active [^ea-11] |
  | .NET driver | 6.5.1 | 2026-11-04 | active [^ea-12] |
  | APOC (core) | 2026.11.0 | 2026-12-10 | active [^ea-13] |
  | Graph Data Science | 2026.11.0 | 2026-12-11 | active [^ea-14] |
  | Kafka Connector | 5.6.1 | 2026-12-04 | active [^ea-15] |
  | Spark Connector | 6.2.0 | 2026-11-20 | active [^ea-16] |
  | GraphRAG (Python) | 1.24.0 | 2026-11-10 | active [^ea-17] |
  | Helm charts | 2026.11.0 | 2026-12-11 | active [^ea-18] |

- Archived: `neo4j-contrib/neo4j-streams`, the older Kafka integration, is archived on GitHub. Its last release was 5.0.12 on 2025-09-15 [^ea-19]. The Kafka Connector above is the maintained path [^ea-15].
- HTTP API: "Deprecated in 5.26" and "replaced by the Query API" [^ea-20].

**Algorithms.**
- Separate suite: Graph Data Science (GDS), a plugin of "parallel versions of common graph algorithms, exposed as Cypher procedures", with ML pipelines [^ea-21].
- Categories: centrality, community detection, similarity, path finding, DAG algorithms, node embeddings, topological link prediction, and the Pregel API [^ea-22].
- Edition split: GDS Community "limits the concurrency to maximum 4 CPU cores" and the model catalog to 3 models. GDS Enterprise lifts both limits and "requires a license key" [^ea-21].
- The engine has built-in `shortestPath` and vector indexes (§5.3), but no PageRank-class algorithms without GDS. The report measured no PageRank for Neo4j Community (§5.3).
- Roadmap: none found in the GDS docs [^ea-21].

**Extensibility.**
- User-defined procedures and functions in Java or "other JVM programming languages", deployed as JAR files in the `plugins` directory [^ea-23]. Procedure modes are `READ`, `WRITE`, `SCHEMA` and `DBMS` [^ea-23].
- Isolation: in-process in the server JVM. The docs describe no sandbox. The controls are an allowlist (`dbms.security.procedures.allowlist`, default `*`, which loads all JARs in `plugins`) and the `dbms.security.procedures.unrestricted` opt-in for extensions that use internal APIs [^ea-24]. A faulty or malicious plugin can therefore reach everything the server process can.
- Custom auth plugins: an Enterprise SPI (`AuthenticationPlugin`, `AuthorizationPlugin`, `AuthPlugin`) [^ea-25].
- Pluggable storage, index or protocol backends: none documented. Store formats (`block`, `aligned`) are engine-internal choices (§5.3).

**Client protocols.**
- Bolt: binary, PackStream-typed, over TCP or WebSocket, port 7687 [^ea-26][^ea-27].
- HTTP/HTTPS: Query API (JSON, since 5.19, on by default) and the deprecated transactional HTTP API, ports 7474 and 7473 [^ea-20][^ea-28]. The HTTPS connector is disabled by default [^ea-27].
- Security:
  - Bolt TLS is set by `server.bolt.tls_level` (`DISABLED`/`OPTIONAL`/`REQUIRED`). The default is `DISABLED`: "Bolt connector is enabled by default but its encryption is disabled" [^ea-29].
  - mTLS: `client_auth` defaults to `OPTIONAL` for Bolt and HTTPS and to `REQUIRE` for cluster and backup [^ea-29].
  - TLS covers Bolt, HTTPS, cluster (6000/7000/7688) and backup (6362) [^ea-29].
  - Plain HTTP on 7474 is enabled by default [^ea-27].
  - Verdict: adequate for production when configured with `tls_level=REQUIRED`, HTTP disabled (HTTPS only), `client_auth=REQUIRE` where clients have certificates, and Enterprise for RBAC. Community has no roles: every user is effectively admin (§1.3).
- Performance:
  - Bolt is binary and streams records lazily. The driver's fetch size bounds memory, and parallelism is "limited by the number of available connections" in the driver pool [^ea-30].
  - HTTP/JSON adds encoding overhead, but we did not measure it.
  - The report's Bolt numbers are 0.31 ms point and 0.37 ms 1-hop p50 (amd64, M), and 38,918 ops/s at 32 clients, probably client-limited (§3.7, §5.3).

#### Memgraph

**Language and runtime.**
- `memgraph/memgraph` is C++ (66.6 % of bytes) with Python (18.1 %) and a small Rust share (0.7 %) by GitHub's count [^ea-31]. It runs as one native process. No JVM or GC pauses. Memory is allocated through jemalloc. The instance cap is `--memory-limit` (MiB), with per-query `QUERY MEMORY` and per-procedure `PROCEDURE MEMORY` limits. MVCC deltas are freed by storage GC every `--storage-gc-cycle-sec` (30 s default) [^ea-32].
- Performance trade-off: no JIT warm-up and a small idle footprint. The report measured 526 MiB idle and 800 MiB RSS after load at M (§3.8, §5.4). The whole graph must fit in RAM in the default `IN_MEMORY_TRANSACTIONAL` mode (§5.4).
- Security trade-off: C++ is not memory-safe. Memory-corruption bugs are possible in the engine and in native query modules. The docs warn that unhandled C++ exceptions "can crash the Memgraph instance" [^ea-33]. The repository has no `SECURITY.md` ("This project has not set up a SECURITY.md file yet") [^ea-34]. It publishes no GitHub security advisories (0 as of 2026-12-11) [^ea-35]. A FIPS Docker image exists (v3.14.0 notes) [^ea-36].

**Library and feature health.**
- Engine: active. The latest release is v3.15.0, "December 9th, 2026" in the docs release notes [^ea-37]. It is a git tag without a GitHub release object; the last GitHub release is v3.14.0 on 2026-10-21, after v3.13.1 and v3.13.2 in September and October 2026 [^ea-36]. The last commit on `master` is 2026-12-10 [^ea-38]. The report benchmarked 3.9.0 (§3.2). v3.14.0 has breaking changes, for example "Custom C++ query modules need to be recompiled" [^ea-36].
- Consolidation and archived repositories:
  - `memgraph/mage` (algorithm library) is **archived**. "The further development continues under https://github.com/memgraph/memgraph" [^ea-39]. The docs say "As of version 3.8.0, the MAGE repository is now part of the Memgraph GitHub repository" [^ea-40].
  - `memgraph/mgcxx` (C++ text-search bindings) is also **archived**; its last release was v0.0.10 on 2025-09-10 [^ea-41].
- Drivers: Memgraph speaks Bolt, and its quick-start guides use the Neo4j drivers, for example `pip install neo4j` for Python [^ea-42][^ea-43]. Memgraph's own client libraries:

  | Component | Latest release | Date | Status |
  |---|---|---|---|
  | pymgclient (Python) | v1.6.0 | 2026-07-20 | active (pushed 2026-12-11) [^ea-44] |
  | mgclient (C) | v1.8.0 | 2026-07-22 | active [^ea-45] |
  | rsmgclient (Rust) | v3.1.0 | 2026-07-03 | maintained (last push 2026-07-10) [^ea-46] |
  | GQLAlchemy (Python OGM) | 1.10.0 | 2026-07-22 | active [^ea-47] |
  | mgconsole (CLI) | v1.7.3 | 2026-11-19 | active [^ea-48] |
  | Helm charts | memgraph-high-availability-1.5.0 | 2026-12-09 | active [^ea-49] |
  | nodemgclient (Node.js) | v0.1.3 | 2023-02-26 | **stale**: no push since 2023-07-19; not archived [^ea-50] |

**Algorithms.**
- Built-in: deep-path traversal (BFS, DFS, weighted shortest path, all shortest paths, K shortest paths) "are built-in deep path traversal algorithms" [^ea-40].
- MAGE query modules, shipped in the `memgraph-mage` image, add [^ea-51]:
  - centrality: betweenness, degree, Katz, PageRank;
  - community: Louvain, Leiden;
  - similarity: `node_similarity`;
  - embeddings: node2vec;
  - GNN: `gnn_link_prediction`, `gnn_node_classification`, temporal graph networks;
  - GPU: NVIDIA cuGraph integration.
- Vector search is built in on USearch [^ea-52].
- Edition split: "From Memgraph 3.0, dynamic graph algorithms became a part of the Memgraph Enterprise license." These are the `*_online` variants [^ea-51]. No other algorithm is marked Enterprise on that page [^ea-51].
- The report measured PageRank at 0.91 s at M (amd64) (§5.4).
- Roadmap: no public roadmap documented.

**Extensibility.**
- Query modules (procedures and functions) in C, C++, Python and Rust, as `*.so` or `*.py` files [^ea-53].
- Isolation: native modules run inside the Memgraph process and share its resources. C++ exceptions and Rust panics "can still crash Memgraph" [^ea-33][^ea-54]. Python modules use the `mgp` API, "a wrapper around the C API" [^ea-53]. No sandbox is documented for any module language [^ea-53]. Treat module deployment as code deployment into the database process.
- Auth modules (Enterprise): external executables in "any programming language". Memgraph runs each as a separate process over pipes with JSON messages. LDAP, SAML, OIDC and Kerberos modules are shipped [^ea-55]. This is the one out-of-process extension point.
- Storage: three built-in modes (two in-memory, one experimental RocksDB on-disk). Not a pluggable backend API [^ea-32]. Index backends (e.g. USearch for vectors) are built in, not pluggable [^ea-52].

**Client protocols.**
- Bolt: binary, versions 1, 4.0, 4.1, 4.3 and 5.2, port 7687 [^ea-42]. Bolt over WebSocket is also served on the Bolt port, but not once SSL is enabled ("the Bolt port doesn't accept WebSocket connections") [^ea-56].
- Monitoring WebSocket (logs) on 7444, and an Enterprise metrics HTTP endpoint [^ea-57].
- No HTTP query API is documented [^ea-42].
- Security:
  - Bolt TLS via `--bolt-cert-file`/`--bolt-key-file`. Once set, "you cannot establish an insecure connection" [^ea-56]. Default is plaintext; the quick start connects "no AUTH by default" [^ea-43].
  - Hot reload: `RELOAD BOLT_SERVER TLS` [^ea-56].
  - Bolt mTLS (client certificates): not documented [^ea-56], consistent with §1.3.
  - Verdict: adequate for production when TLS certificates are set, users are created (otherwise there is no auth), and the monitoring port is firewalled. RBAC needs Enterprise (§1.3). Missing Bolt mTLS is a gap for zero-trust designs.
- Performance:
  - Bolt is binary with streaming pulls. With the Neo4j drivers, pooling is done by the driver [^ea-43][^ea-30].
  - The report measured the lowest arm64 point-read median (0.083 ms) and 36,776 ops/s at 32 clients on amd64 (§5.4).

#### FalkorDB

**Language and runtime.**
- Since 6.0 the engine is Rust: "FalkorDB 6.0 is the first release of the new FalkorDB engine, written in Rust. It replaces the C engine that shipped in every 4.x release" [^ea-58]. The `main` branch is Rust (45.2 % of bytes), Python (37.4 %, tests), Gherkin (10.0 %) and C (6.2 %) by GitHub's count [^ea-59]. The README calls it "the Rust implementation of FalkorDB", built as a Redis module, "using GraphBLAS sparse matrices" [^ea-60].
- The 4.x C engine is still maintained in parallel. 4.22.6 (benchmarked in §3) and 4.24.0 (2026-12-10) are 4.x releases [^ea-61].
- Runtime: a shared library loaded into a Redis or Valkey server process (§5.5). No GC; memory comes from the host server's allocator. Limits include `QUERY_MEM_CAPACITY` and a QuickJS heap cap (`JS_HEAP_SIZE`, 256 MB) for UDFs. `THREAD_COUNT` defaults to the number of logical cores [^ea-62].
- Performance trade-off: no warm-up and a very small footprint. The report measured 153 MiB RSS at M on amd64 (§3.8, §5.5).
- Security trade-off:
  - The Rust core is memory-safe outside `unsafe`/FFI. It links C libraries as git submodules: GraphBLAS, LAGraph, and a FalkorDB fork of RediSearch [^ea-63].
  - The crate is built against the Redis module API through `valkey-module`. CI enforces Clippy lints [^ea-64]. The repository also carries `fuzz` and `proofs` directories [^ea-63].
  - 6.0 notes one hardening fix: `GRAPH.BULK` no longer pre-reserves client-declared memory, so "a malicious count can't exhaust the server's memory" [^ea-58].
  - No `SECURITY.md` was found at the repository root (404) [^ea-63]. The repository publishes no GitHub security advisories (0 as of 2026-12-11) [^ea-65].
  - The server-side attack surface also includes the Redis/Valkey server itself.

**Library and feature health.**
- Engine: very active, with two lines.
  - 6.x (Rust): v6.0.0 on 2026-09-29, then v6.2.1 on 2026-11-24.
  - 4.x (C): v4.22.x through v4.24.0 on 2026-12-10 [^ea-61]. 4.24.0 "speaks effects v3, the replication format of FalkorDB 6.4" [^ea-66].
  - Last commit on `main`: 2026-12-09 [^ea-67].
  - Do not mix 4.x and 6.0 nodes in one replication group [^ea-58].
- Archived: `FalkorDB/falkordb-rs-next-gen`, the Rust rewrite's former repository, is archived (last push 2026-07-29) [^ea-68]. 6.0 publishes no Alpine, RHEL 8 or macOS builds ("6.0 does not publish those yet") [^ea-58].
- Official clients and tools [^ea-69]:

  | Component | Latest release | Date | Status |
  |---|---|---|---|
  | falkordb-py | v1.8.2 | 2026-11-11 | active [^ea-70] |
  | falkordb-ts | 7.1.1 | 2026-11-27 | active [^ea-71] |
  | JFalkorDB (Java) | v0.19.0 | 2026-12-07 | active [^ea-72] |
  | falkordb-rs (Rust client) | v0.12.0 | 2026-12-07 | active [^ea-73] |
  | falkordb-go | v2.2.1 | 2026-11-18 | active [^ea-74] |
  | NFalkorDB (.NET) | v1.2.0 | 2026-08-16 | active (pushed 2026-12-10) [^ea-75] |
  | GraphRAG-SDK | v1.7.1 | 2026-12-02 | active [^ea-76] |
  | FalkorDB Browser | v2.9.3 | 2026-12-07 | active [^ea-77] |
  | MCP server | v1.3.0 | 2026-07-01 | active (pushed 2026-12-11) [^ea-78] |

- Client versions are still pre-1.0 for Java and Rust [^ea-72][^ea-73].

**Algorithms.**
- Built in, called as `CALL algo.<name>()` [^ea-79]:
  - pathfinding: BFS, SPpath, SSpath, A*, MSF;
  - centrality: PageRank, betweenness, harmonic;
  - community: WCC, CDLP;
  - network flow: MaxFlow.
- No separate suite and no edition split are documented [^ea-79].
- Vector, full-text and range indexes are built in. Full-text indexes "leverage RediSearch capabilities" [^ea-80].
- Similarity algorithms, node embeddings and GNNs: not documented as built-in algorithms [^ea-79].
- Published roadmap (6.0 release notes): A* with k-shortest variant, Customizable Contraction Hierarchies, and Leiden/Louvain community detection "have not shipped in any release" and "are being ported to the new engine" [^ea-58]. The docs already list A* and CCH [^ea-79][^ea-80], so check the engine version before relying on them.
- The report measured PageRank at 0.55 s at M (4.22.6, default parameters; 1.56 s in the 2026-12-09 runs) (§5.5).

**Extensibility.**
- UDFs in JavaScript (`GRAPH.UDF LOAD/LIST/DELETE/FLUSH`) [^ea-81], run on an embedded QuickJS engine bounded by `JS_HEAP_SIZE` and `JS_STACK_SIZE` [^ea-62]. "UDFs are not allowed to modify the graph in any way" [^ea-81].
- Isolation: the interpreter runs in the server process. The docs state no further sandbox guarantees [^ea-81]. Treat UDF loading as privileged and restrict `GRAPH.UDF` through Redis ACLs [^ea-82].
- Storage and index backends are not pluggable. Storage is GraphBLAS matrices; full-text search is RediSearch [^ea-60][^ea-80].
- Auth is the host server's Redis ACL system. There is no FalkorDB auth-plugin API [^ea-82].
- The host (Redis/Valkey) can load other modules into the same process. That is the only "plugin" model, and it is unsandboxed (§5.5).

**Client protocols.**
- RESP (Redis protocol): the primary and, on current releases, the only implemented protocol.
- Bolt: **removed.**
  - The docs still describe "experimental support for querying using BOLT drivers", enabled with `BOLT_PORT` (default -1, disabled) [^ea-83][^ea-62].
  - But the 4.20.0 release notes (2026-07-13) list "remove bolt support" [^ea-84].
  - In the 6.x source, `BOLT_PORT` is "accepted and unused" [^ea-85].
  - The report's §3 FalkorDB runs used RESP (plain Redis) (§1.3).
- Security:
  - TLS and mTLS come from the host server (`tls-port`, `tls-auth-clients`, `tls-replication`, `tls-cluster`) [^ea-86].
  - Auth is Redis `AUTH`/ACL. The default user is `nopass` unless configured [^ea-82].
  - RESP has no built-in transport security. Plaintext is the default.
  - Verdict: adequate for production when the host runs TLS-only (`port 0`, `tls-port`, `tls-auth-clients yes`), the default user is disabled, and graph-scoped ACL users are used (§1.3). No LDAP/SSO (§1.3).
- Performance:
  - RESP supports client pipelining: several commands are sent without waiting for each reply [^ea-87].
  - Result sets are capped by `RESULTSET_SIZE` (10,000 by default) [^ea-62].
  - Client pooling is the Redis client library's job.
  - The report measured the highest 32-client throughput (71,205 ops/s amd64) with the client using 8.63 cores, well below the client limit (§3.7, §5.5).

#### NebulaGraph

Scope: open-source 3.8.x (what the report benchmarked). The closed Enterprise 5.x line is noted where its public artefacts (drivers) differ. Enterprise 5.x internals are not publicly inspectable.

**Language and runtime.**
- The `vesoft-inc/nebula` repository is C++ 65.9 %, Gherkin 28.3 % (test features), Python 2.7 %, CMake 1.4 %, Yacc 0.9 % by GitHub byte count [^eb-1]. It compiles to native binaries (`graphd`, `metad`, `storaged`); building needs g++ ≥ 8.5.0 and CMake ≥ 3.14.0 [^eb-2]. Services and clients talk over fbthrift RPC; the IDL files are `common`, `graph`, `meta`, `raftex` and `storage.thrift` [^eb-3].
- Performance: no GC and no JVM warm-up. Memory is bounded by a built-in memory tracker (`memory_tracker_limit_ratio`, default 0.8, plus periodic memory purge) [^eb-4]. The vendor sizes production nodes at 48 cores, 256 GB RAM and NVMe SSD [^eb-2]. The report measured 313 MiB RSS at size M on amd64 (§3.8).
- Security: C++ offers native memory control but no language-level memory safety; CISA and partner agencies recommend memory-safe languages to remove this class of bug [^eb-5]. The repository has no published GitHub security advisories [^eb-6]. Supply chain: a C++ third-party toolchain plus RocksDB-based storage; no SBOM or vendor security-bulletin page was found.

**Library and feature health.**
- Core: latest open-source release is v3.8.0, published 2024-05-17 [^eb-1]. The default branch had 5 commits since 2025-01-01; the latest is 2026-09-08 (Dockerfile UID/GID) after a 2026-05-18 deadlock fix [^eb-7]. The only open milestone is "v3.6.0" (last updated 2023-07-12) [^eb-8]. This supports the report's "stagnant codebase" risk.
- Drivers split into two lines. The 3.x line (fbthrift) last shipped in 2024: nebula-python v3.8.3 (2024-10-22), nebula-java v3.8.4 (2024-10-22), nebula-go v3.7.5 (2024-10-09), nebula-cpp v3.8.0 (2024-04-25) [^eb-9][^eb-10][^eb-11][^eb-12]. The README maps nebula-python 3.8.3 to "3.x" servers [^eb-13]. The 5.x line targets Enterprise 5.x and uses gRPC (nebula-python 5.3.0 depends on `grpcio`; nebula-go 5.3.0 on `google.golang.org/grpc`; nebula-java 5.3.3 on `grpc-java`): python v5.3.0 (2026-06-26), go v5.3.0 (2026-06-25), java v5.3.3 (2026-10-15) [^eb-9][^eb-10][^eb-11].
- Connectors and tools: spark-connector v5.3.2 (2026-10-15) and flink-connector v5.3.0 (2026-06-26) are 5.x-tagged; their default branches last changed in 2024 [^eb-14][^eb-15]. nebula-operator v1.8.8 (2026-04-03) [^eb-16]. nebula-algorithm v3.2.0 (2024-02-20, last commit 2024-08-19) and nebula-exchange v3.8.0 (2024-04-26) have no newer release [^eb-17][^eb-18].
- Stale or archived: `nebula-graph` and `nebula-storage` (2.x-era split repos) are **archived** [^eb-19]. `nebula-http-gateway` (last release v3.4.0, 2023-02-06), `nebula-console` (v3.8.0, 2024-05-23), `nebula-studio` (v3.10.0, 2024-05-06), `nebula-rust` (no release, last commit 2023-10-22) and the community `nebula-node` (v3.0.1, 2022-06-10; now under `nebula-contrib`) show no recent releases [^eb-20].

**Algorithms.**
- No algorithm library inside the open-source engine. NebulaGraph Algorithm is a separate Spark GraphX application [^eb-21].
- It lists PageRank, Louvain, KCore, LabelPropagation, Hanp, ConnectedComponent, StronglyConnectedComponent, ShortestPath, TriangleCount, GraphTriangleCount, BetweennessCentrality, ClosenessCentrality, DegreeStatic, ClusteringCoefficient, Jaccard, BFS, DFS and Node2Vec [^eb-21]. That covers centrality, community, pathfinding, similarity (Jaccard) and one embedding (Node2Vec). No GNN or vector support in 3.x.
- OSS vs Enterprise: the docs banner says docs from 3.6.0 "contain Community Edition features only" and points to 5.x Enterprise for "graph algorithms and vector search" [^eb-21]. Enterprise algorithm details are not publicly inspectable.
- Roadmap: no public roadmap documented [^eb-8].

**Extensibility.**
- UDFs: C++ shared libraries (`.so`) loaded with `dlopen` from `udf_path` into `graphd` [^eb-22]. `enable_udf` defaults to `false` in code, but the shipped `nebula-graphd.conf.default` sets `--enable_udf=true` ("written in c++ only for now") [^eb-22]. The 3.8.0 docs page for UDFs returns 404, so the feature is effectively undocumented. Isolation: **in-process, unsandboxed native code**; a faulty or malicious `.so` can crash or compromise `graphd`.
- Storage: RocksDB-based KVStore only; no documented pluggable storage API. Full-text index: external Elasticsearch 7.x via a Raft listener cluster [^eb-23].
- Auth: `auth_type` is `password`, `ldap` or `cloud` (compiled-in choices, not a plugin API) [^eb-24]; LDAP is Enterprise (see report §1.3).
- Query/protocol plugins: none documented.

**Client protocols.**

| Protocol | Use | Security | Performance |
|---|---|---|---|
| fbthrift binary RPC to `graphd` (3.x) [^eb-3] | All 3.x drivers and Console [^eb-25] | SSL off by default (`enable_ssl`, `enable_graph_ssl`, `enable_meta_ssl`, `enable_storage_ssl` all `false`); server certificates only on the SSL page [^eb-26]. Authentication is off by default (`enable_authorize=false`) [^eb-24] | Binary; session-based; pools (`NebulaPool`/`SessionPool` in Java, `ConnectionPool`/`SessionPool` in Go) [^eb-25] |
| gRPC (5.x drivers) [^eb-9][^eb-11] | Enterprise 5.x only | Not publicly inspectable beyond driver code | HTTP/2 multiplexing (gRPC); not measured |
| HTTP gateway (`nebula-http-gateway`) | Optional REST bridge | Stale since 2023 [^eb-20] | HTTP/JSON |

- Verdict: adequate for production **when configured with** `enable_authorize=true`, `enable_ssl=true` (covers client↔graphd and graphd/metad/storaged traffic [^eb-26]) and network isolation. The plaintext and auth-off defaults are a real risk; the report's harness ran in that state (§1.3).
- Measured tie-in: over Thrift the report saw 1-hop throughput peak at 8 clients and the highest p99 at 32 clients (63.6 ms amd64) with a server-side limit (§5.2). No TLS overhead was measured.

#### TigerGraph

Desk research only; TigerGraph was not run (licence, report §2.4). The engine is closed source, so internals are not publicly inspectable.

**Language and runtime.**
- The vendor states: "The core components (GSE and GPE) are implemented in C++ for optimal performance" [^eb-27]. No GitHub language breakdown exists for the engine.
- The platform bundles other runtimes. The 4.2 release notes list Kafka (updated 2.5.1 → 3.6.2) and ZooKeeper (3.6.3 → 3.8.4), and 4.2.7 updates bundled Go (1.26.9 → 1.26.10), etcd (3.5.34 → 3.5.35) and NGINX [^eb-28]. A node therefore runs the C++ core next to several bundled third-party services.
- Performance: native C++ for storage and query execution (no GC in the core). Footprint and warm-up are not publicly documented; not measured by the report.
- Security: C++ core without language-level memory safety [^eb-5], plus a large bundled third-party footprint (Kafka, ZooKeeper, etcd, NGINX, Go) [^eb-28]. There is no standalone advisory index. CVE fixes are listed inline in each release note's "Security" section [^eb-28]. The security page publishes remediation targets: "Critical/high: 30 days", "Medium: 90 days", "Low: 180 days" [^eb-29].

**Library and feature health.**
- Core: 4.2.7 LTS released 7 December 2026; 4.2.3–4.2.6 shipped between June and November 2026 [^eb-28]. 4.3.0 is in preview: 4.3.0-rc1 (8 July 2026) and 4.3.0-rc2 (20 October 2026); no 4.3.0 GA date published [^eb-30].
- Lifecycle: LTS versions get 2 years of maintenance plus 1 year of support-only, with an LTS cadence of "approximately once a year" [^eb-31].
- pyTigerGraph v2.0.5 (2026-10-05); dependencies include `requests`, `httpx` and `aiohttp` [^eb-32]. tigergraph-mcp v1.0.4 (2026-10-05) and graphrag v2.0.4 (2026-10-21) are active [^eb-33][^eb-34].
- JDBC driver in `ecosys` (no GitHub releases; last commit 2026-10-23) [^eb-35].
- Algorithm library repo `gsql-graph-algorithms` (Apache-2.0): last GitHub release v3.9 (2023-03-07). Work continues on version branches up to `tg_4.4.0_dev`, but the last commit on that default branch is 2025-06-11 [^eb-36].
- Archived: `tigergraph/agent-skills` is archived [^eb-37]. No archived driver found.

**Algorithms.**
- Separate, open GSQL library: "more than 50 ready-to-use GSQL queries" that the user installs and compiles ("written in standard GSQL and compiled by the user") [^eb-38].
- Categories on the 3.10 library page: centrality (12, e.g. PageRank, Betweenness, Closeness, ArticleRank), community (9, e.g. Louvain, Label Propagation, WCC/SCC, k-Core, Triangle Counting), pathfinding (12, e.g. A*, SSSP, BFS, MST, Max Flow), similarity (Cosine, Jaccard), link prediction (6), classification (6, e.g. k-NN, Weisfeiler-Lehman) and node embeddings (FastRP; NodePiece via pyTigerGraph) [^eb-38]. The repo also has a `GraphML` folder [^eb-36].
- GNN: `tg-gnn` ("GNN development with cuGraph and cuGraph pyg") is a separate repo [^eb-39]. Vector similarity and hybrid search are built in and marked available in all editions, Community included [^eb-40].
- OSS vs Enterprise: the edition comparison has no row for the algorithm library; edition restrictions are not documented [^eb-40]. Roadmap: no public roadmap documented; 4.3 features are visible only through RC release notes [^eb-30].

**Extensibility.**
- Query UDFs in C++ (`ExprFunctions.hpp`, `ExprUtil.hpp`) [^eb-41]. Changing UDF files disables installed queries that use them [^eb-41]. Loading is via GitHub (`GSQL.GithubEnabled`, default `false`) or GSQL `PUT` (disabled by default); both need administrator access through `gadmin`. Files are scanned: "Macros with replacement are not allowed", a header allowlist applies and "Additional C++ features are disabled for security reasons" [^eb-41]. Isolation: the docs do not say which process runs UDFs (not publicly inspectable). They are native C++, and no sandbox beyond the source scan is documented; treat them as trusted, in-engine code. On TigerGraph Cloud, UDF install is a support request, not self-service [^eb-41].
- Storage and index backends: not pluggable (proprietary GSE) [^eb-27]. Auth: built-in password, LDAP, SAML and OIDC (report §1.3); no custom auth plugin API documented. Query/protocol plugins: none documented.

**Client protocols.**

| Protocol | Use | Security | Performance |
|---|---|---|---|
| REST++ / GSQL over HTTP(S) via NGINX (port 14240; 443 on Cloud) [^eb-42] | pyTigerGraph, JDBC, GSQL client, GraphStudio [^eb-35][^eb-43] | Basic, bearer JWT, or `GSQL-Secret`; tokens when RESTPP auth is enabled [^eb-42]. TLS via `Nginx.SSL.Enable`; TLS 1.3 default, 1.2 allowed [^eb-44]. mTLS "as of TigerGraph 4.3.0" (`Nginx.SSL.Client.Verify`); "pyTigerGraph does not support mTLS"; same-node internal clients may skip mTLS [^eb-44] | HTTP/JSON. pyTigerGraph "may perform slower than direct HTTP requests" [^eb-43]; an async connection class exists [^eb-32]. JDBC "is streaming in data via REST endpoints" [^eb-35] |

- Verdict: adequate for production **on Enterprise/Savanna when configured with** authentication on, `Nginx.SSL.Enable=true` and tokens. Community has no TLS (report §1.3), so it is not adequate for untrusted networks. Python clients cannot use mTLS [^eb-44].
- No measured tie-in (not benchmarked).

#### JanusGraph

**Language and runtime.**
- `JanusGraph/janusgraph` is Java 99.2 % (Shell 0.5 %, Groovy 0.2 %) [^eb-45]. It runs on the JVM, embedded or as JanusGraph Server, which "uses the Gremlin Server engine" [^eb-46]. 1.2.0 makes Java 11 the minimum and supports Java 17, 21 and 25 [^eb-47].
- Performance: heap sizing and GC are operator tasks. The report measured the highest RSS of seven engines (5,528 MiB at M, heap set to 60 % of the limit) (§5.7). 1.2.0 adds an optional Gremlin pool on virtual threads (Java 24+) [^eb-46]. Storage and index run in separate systems (Cassandra/ScyllaDB/HBase/Bigtable/BerkeleyDB JE; Elasticsearch/OpenSearch, Solr, Lucene) [^eb-48][^eb-49], so footprint is the sum of several services.
- Security: Java is a managed, garbage-collected language, so the engine avoids the memory-corruption bug class that CISA's memory-safety guidance targets [^eb-5]. The dependency footprint is large: TinkerPop, Groovy, Netty plus the chosen backend clients. GitHub shows "There aren't any published security advisories"; reports go privately to the TSC [^eb-50]. The main residual risk is remote Gremlin script execution (see Extensibility).

**Library and feature health.**
- Core: v1.2.0. The changelog says "Release Date: October 28, 2026"; the GitHub release object is dated 2026-10-25 [^eb-47][^eb-45]. The previous release was 1.1.0 (7 November 2024), a two-year gap [^eb-47]. The default branch had 150 commits in the last six months (last 2026-10-28) [^eb-45].
- 1.2.0 moves to TinkerPop 3.8.2, adds Elasticsearch 9, OpenSearch 2/3, Cassandra 5.0, Solr 9 and Lucene 9; it drops Elasticsearch 6.0 and deprecates Solr 8 [^eb-47].
- TinkerPop (drivers and server): 3.8.3 and 3.7.8 released 23 November 2026; 4.0.0-beta.4 is a pre-release [^eb-51]. The `apache/tinkerpop` repo had 1,207 commits in six months; languages include Java, C#, Go and Python [^eb-52]. TinkerPop has already shipped 3.8.3 while JanusGraph 1.2.0 pins 3.8.2 [^eb-47][^eb-51].
- JanusGraph-specific drivers: `janusgraph-python` v1.1.1 (2025-01-17) and `janusgraph-dotnet` v1.1.0 (2025-01-03), no release for 1.2.0 yet [^eb-53].
- Archived: `JanusGraph/janusgraph-docker` is archived (last push 2023-10-09); the Docker build now lives in the main repo under `janusgraph-dist/docker` [^eb-54].
- Roadmap: no roadmap document. Milestones show "1.3.0" (no due date, no issues) and "Unscheduled" [^eb-55].

**Algorithms.**
- No algorithm library of its own. OLAP runs through TinkerPop `SparkGraphComputer` on Cassandra or HBase data; "you can run all the other vertex programs provided by Apache TinkerPop, like Page Rank, Bulk Loading and Peer Pressure" [^eb-56].
- TinkerPop provides PageRank, PeerPressure (community), ConnectedComponent, ShortestPath and Clone/Traversal vertex programs, plus `pageRank()` and `peerPressure()` steps that need a GraphComputer [^eb-57]. That covers centrality (PageRank only), community, components and pathfinding. No similarity, embedding, GNN or vector support.
- No paid edition, so no OSS/Enterprise split. Roadmap: none documented [^eb-55].

**Extensibility.**
- Pluggable storage: "JanusGraph's data storage layer is pluggable" [^eb-48]. Pluggable mixed-index backends: Elasticsearch/OpenSearch, Solr, Lucene [^eb-49]. Both are Java adapters; the 1.0.0 changelog notes a `KeyColumnValueStore` change that "affects storage adapters implementations" [^eb-47]. A custom adapter runs inside the JanusGraph JVM.
- Server plugins: TinkerPop `Authenticator` and `Authorizer` classes on the classpath; JanusGraph ships `JanusGraphSimpleAuthenticator` and `SaslAndHMACAuthenticator` [^eb-46]. No authorizer is shipped (report §1.3).
- Extension language: Groovy scripts and lambdas, plus custom Java (vertex programs, Gremlin plugins). Isolation: **in-process and unsandboxed by default**. TinkerPop warns that Gremlin Server "allows for the execution of remotely submitted 'scripts' (i.e. arbitrary code sent by a client …)" [^eb-58]. Its `SimpleSandboxExtension` "is by no means a 'complete' implementation" [^eb-58]. The shipped JanusGraph 1.2.0 `gremlin-server.yaml` binds `0.0.0.0:8182`, enables the Groovy script engine without a sandbox extension, and has no `authentication` or `ssl` block [^eb-59]. Without auth, anyone who can reach port 8182 can run code in the server JVM.

**Client protocols.**

| Protocol | Use | Security | Performance |
|---|---|---|---|
| Gremlin over WebSocket (default `WebSocketChannelizer`, port 8182) [^eb-59][^eb-46] | TinkerPop GLVs (Java, C#, Go, Python and others) [^eb-52] | `ssl.enabled` default `false`; `ssl.needClientAuth=REQUIRE` for mTLS; authenticator default `AllowAllAuthenticator` (auth "effectively disabled") [^eb-58]. SASL or SASL+HMAC tokens [^eb-46] | Binary GraphBinary or text GraphSON serializers [^eb-58]; results streamed in batches (`resultIterationBatchSize: 64` in the shipped config) [^eb-59]; client connection pools |
| Gremlin over HTTP (`HttpChannelizer` or `WsAndHttpChannelizer`) [^eb-46] | Scripts via REST | HTTP Basic auth handler [^eb-46]; same TLS settings [^eb-58] | HTTP/JSON or GraphBinary; request size bounded by `maxContentLength` (65,536 bytes in the shipped config) [^eb-59] |

- Verdict: adequate for production **when configured with** `ssl.enabled=true` (ideally `needClientAuth=REQUIRE`), an authenticator, a custom `Authorizer` or script sandbox, and TLS to the storage and index backends. The shipped defaults are plaintext, unauthenticated and bound to all interfaces [^eb-59].
- Measured tie-in: the report's harness used Gremlin with no auth or TLS. 32-client throughput at M on amd64 was 5,629 ops/s in the 2026-12-09 runs (server-limited) and 22,769 ops/s in the rerun with the same image (§3.12, §5.7). Protocol overhead was not isolated from the BerkeleyDB backend.

#### ArcadeDB

**Language and runtime.**
- Java dominates the main repository. GitHub counts about 122 MB of Java against about 1.6 MB of JavaScript, the next language [^ec-1]. The engine runs on the JVM, either embedded in an application or as a server.
- The docs describe GraalVM native-image server builds (see the advisory note below) [^ec-4].
- **Memory.** Heap and off-heap memory are both used. The page cache lives inside the JVM heap and defaults to 25% of the maximum heap [^ec-6].
- **Containers.** The official image defaults to `-XX:MaxRAMPercentage=75` with generational ZGC. Embedded use keeps the JVM default collector (G1) [^ec-6].
- **Warm-up.** The GraalVM polyglot engine "saves tens of MB of heap" when disabled. Since 26.11.1 it is built lazily, which removed a first-statement cost of about one third in embedded JVMs [^ec-7].
- **Security trade-offs.**
  - The JVM is memory-safe, so buffer-overflow classes are largely excluded. The vulnerabilities found are logic flaws in authorization and protocols.
  - The GitHub advisory page lists 65 published advisories: 7 critical, 33 high, 19 medium, 6 low. 42 have CVE IDs. All were published between April and December 2026 [^ec-4].
  - The critical ones include [^ec-4]:
    - the Redis wire-protocol plugin performed no authentication (CVE-2026-75854);
    - the MongoDB wire protocol did not enforce authentication on the data path (CVE-2026-75852);
    - authenticated remote code execution through the Gremlin Groovy engine (CVE-2026-114059);
    - cluster-token disclosure enabling root impersonation (CVE-2026-67343).
  - The 26.12.1 release notes state "188 security issues fixed, three of them critical". They say all versions up to 26.11.1 are affected [^ec-5].
  - Run ≥ 26.12.1 and enable only the protocol plugins that are needed.

**Library and feature health.**
- **Active.** The latest release is 26.12.1 (8 Dec 2026). Before it came 26.11.1 (4 Nov), 26.10.2 (15 Oct) and 26.10.1 (5 Oct) [^ec-2].
- Commits on `main` on 11 Dec 2026, and at least 100 commits since 11 Nov 2026 [^ec-3].
- Open release milestones: 27.1.1 (due 31 Jan 2027) and 27.2.1 [^ec-17].
- 26.12.1 is a **one-way** upgrade: databases opened read-write by it are refused by 26.8.1–26.11.x [^ec-5].
- **Official satellites, all active in December 2026** [^ec-14]:
  - `arcadedb-python`: release 26.12.1 on 9 Dec 2026 [^ec-15];
  - `arcadedb-drivers`, `arcadedb-helm`, `arcadedb-docs`, `arcadedb-jepsen`;
  - LangChain, Haystack and Grafana integrations (pushed November 2026).
- **Archived:** only the legacy `arcade-data` (Kotlin, archived, last push March 2020). Several older Arcade Analytics repositories have had no pushes since 2021–2023 [^ec-14].

**Algorithms.**
- **Built in, in the single Apache-2.0 edition. There is no Enterprise split.** The docs list a "comprehensive library of graph algorithms". They are exposed as Cypher procedures (`CALL algo.*`) and SQL path functions [^ec-8].
- The index has about 70 entries [^ec-8]:

  | Category | Examples |
  |---|---|
  | Pathfinding | Dijkstra, A*, Bellman-Ford, k-shortest, APSP, Steiner tree, MST |
  | Centrality | PageRank, Personalized PageRank, ArticleRank, betweenness, closeness, eigenvector, HITS, Katz, VoteRank |
  | Community | Louvain, Leiden, label propagation, SLPA, SCC/WCC, hierarchical clustering |
  | Similarity and link prediction | Jaccard, KNN, SimRank, Adamic-Adar |
  | Node embeddings | Node2Vec, FastRP, GraphSAGE, HashGNN |
  | Other | Structural, network-flow and network-science measures |

- `AlgoPageRank` is present in the 26.12.1 source tree [^ec-16].
- A Graph OLAP engine keeps a columnar CSR (Compressed Sparse Row) snapshot ("Graph Analytical View") alongside OLTP data [^ec-9].
- Vector search uses an `LSM_VECTOR` index (the report's §5.8 covers JVector).
- **Roadmap:** none publicly documented beyond dated release milestones [^ec-17].

**Extensibility.**
- **User-defined functions** in SQL, JavaScript (GraalVM), openCypher or Java. Every function is callable from all query languages [^ec-10].
- **Server plugins** are Java classes listed in `server.plugins`. The wire protocols themselves are plugins (Postgres, MongoDB, Redis, HTTP, gRPC) [^ec-7].
- **Isolation.**
  - **JavaScript** runs in-process but in a locked-down GraalVM context. Host file and URL access is off (`IOAccess.NONE`), cross-language access is off (`PolyglotAccess.NONE`), and the security context cannot be reached. Defining a JS function requires `updateSecurity` [^ec-10].
  - **Java functions and server plugins** run in-process and unsandboxed. They are registered programmatically. The `java` query engine needs an explicit allow-list (`registerFunctions`) [^ec-10].
  - The Gremlin Groovy RCE advisory shows the risk of script engines that run in-process [^ec-4].
- **Pluggable storage or index backends:** not documented. **Custom authentication plugins:** not documented (see §1.3: no LDAP or SSO).

**Client protocols.**

| Protocol | Default port | TLS | Notes |
|---|---|---|---|
| HTTP/JSON REST | 2480 | HTTPS on 2490 when `ssl.enabled=true` (default `false`) [^ec-7] | |
| gRPC | 50051 | `grpc.tls.enabled` (default `false`) [^ec-7] | Plugin not started unless listed in `server.plugins`. Server and client streaming (`StreamQuery`, `InsertStream`, `GraphBatchLoad`) [^ec-13] |
| Bolt | 7687 | `bolt.ssl` = `DISABLED` (default), `OPTIONAL` or `REQUIRED` [^ec-7] | Bolt v3.0–5.4. Reports itself as Neo4j 5.26-compatible. `neo4j://` routing is HA-aware [^ec-18] |
| PostgreSQL wire | 5432 | `postgres.ssl`, default `DISABLED`. In `OPTIONAL` mode a non-TLS client "sends its password in the clear" [^ec-11] | |
| MongoDB wire | 27017 | Docs recommend TLS [^ec-12] | SASL `PLAIN`, which "transmits the credentials in clear text" [^ec-12] |
| Redis RESP | 6379 | `redis.tls`, default `false` [^ec-7] | |
| MCP server | | | Documented [^ec-7] |

- **HA Raft gRPC** has separate mTLS settings (`ha.tls.*`) [^ec-7].
- **Security verdict:** **adequate for production when configured as** follows:
  - version ≥ 26.12.1;
  - only the needed protocol plugins loaded;
  - `ssl.enabled=true`, with `bolt.ssl`/`postgres.ssl` set to `REQUIRED` and `grpc.tls.enabled`/`redis.tls` set to `true`;
  - `ha.tls.*` enabled for clusters.
- **Security concerns:**
  - Every listener is plaintext by default.
  - `OPTIONAL` TLS modes allow credentials in the clear.
  - The recent advisory volume on the wire-protocol plugins [^ec-4].
- **Performance.**
  - gRPC (binary, HTTP/2, streaming) and Bolt (binary) avoid JSON overhead.
  - The report's benchmark used the HTTP/JSON API with HTTP Basic on every request (§1.3 table), so its measured latencies include JSON and HTTP overhead. Even so, ArcadeDB had a sub-millisecond shortest-path median (0.63 ms, amd64 M, second to Neo4j's 0.57 ms) and the lowest on arm64 (1.44 ms).
  - No connection pooling is documented on the server side. Bolt pooling is client-driver behaviour.

#### Stardog

**Language and runtime.**
- The server is closed source, so its implementation languages are **not publicly inspectable**.
- It runs on the JVM. 12.0.0 (12 Feb 2026) added "Upgrade to Java 21". 12.2.3 upgraded the Docker image's OpenJDK to 21.0.13.1 [^ec-19].
- **Memory model** is a hybrid:
  - Query intermediates live in "native (aka off-heap or direct) memory, which is pre-allocated on server start-up". The aim is "to minimize GC activity during query evaluation" [^ec-21].
  - The default is 2 GB heap and 1 GB direct memory. Heap above 100 GB is "typically not recommended due to increased GC pauses" [^ec-20].
  - Sizing runs from 8 GB heap + 20 GB direct (<1B triples) to 80 GB heap + 380 GB direct (50B triples) [^ec-20].
  - Operators must therefore tune both `-Xmx` and `-XX:MaxDirectMemorySize` [^ec-20].
- **Security.**
  - The JVM is memory-safe. The custom off-heap manager is not inspectable.
  - The supply-chain footprint is visible in 12.2.4 (8 Dec 2026). Its "Security Vulnerability" section patches CVEs in bundled dependencies: ZooKeeper (eight CVEs), Netty (ten), Undertow, Log4j, Jackson, Guava, Apache Jena, HttpClient and org.json. It also removes unused JAXB/Swagger and Jena JSON-LD libraries [^ec-19].
  - No dedicated vulnerability-advisory page was found. The trust and security center has Security, Privacy and Compliance headings only [^ec-40].

**Library and feature health.**
- **Active.** The latest release is 12.2.4 (8 Dec 2026, security fixes only). 12.2.0 shipped on 14 Oct 2026 [^ec-19].
- **Official clients:**
  - `pystardog` 0.22.0 (9 Nov 2026) [^ec-23];
  - `stardog.js` v10.1.0 (tag commit 30 Jul 2026; repository pushed 19 Aug 2026) [^ec-24][^ec-22].
- **Kubernetes.** `kube-stardog-stack` (Apache-2.0) v1.4.0 was released on 6 Nov 2026 [^ec-26].
- **Archived or deprecated:**
  - the old `helm-charts` repository (archived; last push 5 Mar 2026) [^ec-25];
  - `stardog-graviton` (archived: "has been deprecated") [^ec-27];
  - several older repositories (e.g. `airline`, `launchpad-docs`) are archived [^ec-22].
- **Deprecated features:**
  - machine learning: "Deprecate support for machine learning" in 12.2.0 [^ec-19]. The similarity-search page says ML "is planned for removal in Stardog 13" [^ec-31];
  - "Drop BITES v1" in 12.0.0 [^ec-19].

**Algorithms.**
- **In the engine:** SPARQL path queries (`PATHS [SHORTEST|ALL] [CYCLIC]`). Shortest paths are the default [^ec-30].
- **Graph analytics is a separate Spark-based component.** "Graph analytics algorithms work by leveraging the Stardog Spark connector." Results are written back as properties [^ec-28].
  - Documented algorithms: PageRank, label propagation, connected and strongly connected components, triangle count [^ec-28].
  - It requires "a Spark cluster running"; local Spark is for testing only [^ec-29].
- **Similarity and vector:** the ML-based similarity search (feature hashing, cosine) is deprecated [^ec-31]. No betweenness/closeness centrality, Louvain or node embeddings are documented on the pages reviewed.
- **Edition split:** not stated on the analytics pages. Stardog Free is evaluation-only (see §1.1).
- **Roadmap:** none publicly documented, apart from the planned ML removal in 13 [^ec-31].

**Extensibility.**
- **Java extensions:**
  - custom SPARQL functions (`AbstractFunction`, registered via `META-INF/services`) [^ec-32];
  - custom aggregates [^ec-33];
  - HTTP server extensions (`HttpService`): "dropped into the classpath … auto load it into the server" [^ec-34].
- These run **in-process inside the server JVM and unsandboxed**. A faulty or malicious jar has full server privileges. Restrict who can write to the classpath.
- **Stored functions** are SPARQL expressions persisted in the system database. They are not code plugins [^ec-35].
- **JDBC drivers** for virtual graphs are added as jars (the release notes refer to the `STARDOG_EXT` folder) [^ec-19].
- **Storage and index backends:** pluggable backends are not documented. Internals are not publicly inspectable.
- **Authentication:** LDAP, Kerberos and OAuth/JWT are built-in integrations (§1.3). A custom auth-plugin SPI is not documented.

**Client protocols.**
- **HTTP API** on port 5820 (SPARQL protocol, admin, GraphQL). The Java API "SNARL" and all other language bindings are built on HTTP; the Maven artifact is `client-http` [^ec-36].
  - `--enable-ssl` adds HTTPS on 5821.
  - `--require-ssl` serves HTTPS only on 5820 and rejects non-SSL [^ec-37].
  - The keystore is set via `javax.net.ssl.keyStore` [^ec-37].
  - **Plaintext HTTP is the default.**
- **BI Server (MySQL wire protocol, port 5806)** is disabled by default (`sql.server.enabled=false`) [^ec-38].
  - Clients connect "using the MySQL client/server protocol" [^ec-39]. 12.0.0 added the MySQL binary protocol [^ec-19].
  - TLS is advertised when a server key is configured. The default auth plugin `caching_sha2_password` needs TLS or RSA key exchange [^ec-38].
- **Security verdict:** adequate for production when configured as follows:
  - `--require-ssl`;
  - BI Server off, or BI clients set to `sslMode=REQUIRED`;
  - default `admin`/`admin` credentials replaced (§1.3).
- **Security concern:** mTLS for clients is not in current docs (§1.3).
- **Performance.**
  - All general clients use HTTP with result streaming of SPARQL formats. There is no dedicated binary graph protocol for general clients.
  - The MySQL binary protocol applies only to SQL/BI access.
  - Not measured by this report (licence; §2.3).

#### GraphDB

**Language and runtime.**
- The engine is closed source and its internals are **not publicly inspectable**.
- **Java.** Plugins implement the Java interface `com.ontotext.trree.sdk.Plugin` [^ec-54]. GraphDB 11 requires "Java SE Development Kit 21" and "does not officially support Java versions above 21" [^ec-42].
- **Open-source parts:**
  - the Workbench UI (JavaScript/TypeScript) [^ec-65];
  - an RDF4J fork (Java) [^ec-64].
- **Memory:**
  - Heap is set with `-Xmx`. The page cache is "exclusively an on-heap structure", auto-sized from `-Xmx` (25%–40%, capped at 40 GB) [^ec-43].
  - Entity-pool structures are on-heap by default. An older off-heap mode is capped with `-XX:MaxDirectMemorySize` [^ec-43].
  - Example sizing: `-Xmx` 10 GB for about 500M statements [^ec-43].
  - Large on-heap caches make GC behaviour the main tuning concern. No GC guidance was found.
- **Security:**
  - The JVM is memory-safe.
  - The vendor publishes a third-party-CVE page. It commits to out-of-cycle patches for "high and critical severity vulnerabilities". It lists e.g. CVE-2026-114938 (a JDK Base64 intrinsic flaw) with a JVM-flag mitigation [^ec-44].
  - 11.5.2 fixed **GDB-SA-2026-001 (Critical)**: with HTTPS on an RSA key and no custom `graphdb.auth.token.secret`, an unauthenticated attacker could derive the auth secret from the public TLS certificate [^ec-41].
  - 11.5.3 fixed a critical MCP security-context issue (GDB-15663) [^ec-41].

**Library and feature health.**
- **Active.**
  - Latest: 11.5.3 (17 Nov 2026). Before it: 11.5.2 (16 Oct), 11.5.1 (23 Sep), 11.5.0 (19 Aug 2026) [^ec-41].
  - The docs index shows 11.5 as current, with no 12.x documentation [^ec-53].
- **Official repositories pushed in December 2026** [^ec-45]:
  - `graphdb-workbench`, `graphdb-helm` (v12.7.3, 20 Nov 2026) [^ec-47] and `graphdb.js`;
  - Terraform/Packer modules.
- `graphdb.js`: latest release v4.0.0 (20 Aug 2025). The repository was pushed on 10 Dec 2026 [^ec-46].
- **Archived:** only `skoshi`. Several older helpers have had no pushes since 2016–2024 (e.g. `graphdb-java-examples`, 2018) [^ec-45].
- **Deprecated or removed:**
  - the Solr connector "will be removed in version 12";
  - the RDF Priming plugin, removed in 11.5.0 [^ec-41];
  - the Standard edition, "no longer offered" [^ec-53].

**Algorithms.** Built in as plugins, with no separate suite:
- **Graph path search:** shortest path, all paths, distance, cycle. Bidirectional and parallel modes; the thread pool is limited "by the total number of cores available per license" [^ec-48].
- **RDF Rank:** importance scores. "RDF Rank Plugin and PageRank use different algorithms." Full, incremental and filtered computation [^ec-49].
- **Semantic similarity:** Random Indexing over semantic vectors [^ec-50].
- **ChatGPT Retrieval connector:** vector embeddings, "an experimental feature" [^ec-51].
- **Not documented:** community detection, betweenness/closeness centrality and graph embeddings (GNN).
- **Edition split:**
  - Lucene and ChatGPT connectors are in all editions. Elasticsearch, OpenSearch, Solr and Kafka are Enterprise [^ec-53][^ec-52].
  - Path search, RDF Rank and similarity are not in the licensing matrix, so their edition is not stated [^ec-52].
- **Roadmap:** GraphDB 12 contents are not documented in the product docs. The only published forward item is the Solr removal [^ec-41].

**Extensibility.**
- **Java Plugin API** (`com.ontotext.trree.sdk.Plugin`, discovered via Java `ServiceLoader`) [^ec-54]. An official example plugin repository was updated in Nov 2026 [^ec-63].
- The docs do not state the isolation model. Plugins are Java classes loaded through the server's service discovery, which implies **in-process and unsandboxed** execution. No sandboxing is documented.
- **JavaScript functions** are registered via SPARQL `INSERT DATA` with `js#register` [^ec-55].
  - The docs' example uses Java objects (`java.lang.String`), so scripts are JVM-hosted.
  - No sandbox or permission caveat is documented [^ec-55]. Treat repository write access as code-execution capability.
- **Connectors** (Lucene/Elasticsearch/OpenSearch/Kafka/Retrieval) are pluggable index integrations [^ec-53].
- **Storage backends:** pluggable backends are not documented.
- **Authentication:** methods include Basic, GDB token, OpenID, Kerberos and X.509 [^ec-58]. A custom auth SPI is not documented.

**Client protocols.**
- **RDF4J REST / SPARQL 1.1 protocol over HTTP** on port 7200 [^ec-56][^ec-59].
- **GraphQL over HTTP.** Basic GraphQL is in all editions; RBAC and federation are paid add-ons [^ec-62].
- **JDBC (Apache Calcite), read-only, over HTTP.** URL `jdbc:graphdb:url=http://localhost:7200` [^ec-60].
- **MCP:** "streamable HTTP" on `/mcp`, on the same port. By default it is open to anonymous users with READ if free access is enabled [^ec-61].
- **Cluster Raft RPC** on 7300 (HTTP port + 100) [^ec-59]. 11.5.0 added streaming of large queries over gRPC in the cluster [^ec-41].
- **TLS** via `graphdb.connector.ssl.enabled` plus keystore properties, which are identical on all cluster nodes. HTTPS is off unless set [^ec-57][^ec-59].
- **X.509 client certificates:** "Disabled by default" and Enterprise-only [^ec-58][^ec-52].
- **Security verdict:** adequate for production when configured as follows:
  - ≥ 11.5.2, with `graphdb.auth.token.secret` set explicitly (GDB-SA-2026-001);
  - HTTPS enabled;
  - security enabled (it is off by default in Free, §1.3);
  - MCP anonymous/free access off.
- **Security concern:** mTLS is Enterprise-only.
- **Performance.**
  - Clients use HTTP with streamed SPARQL result formats. There is no binary client protocol.
  - The Free edition's concurrency limit is stated inconsistently on the vendor's licensing page: "single core" in the matrix, "two concurrent queries" in the text [^ec-52]. That limit dominates throughput.
  - Not measured by this report (licence; §2.3).

#### Amazon Neptune (Database and Analytics)

**Language and runtime.** Managed, closed-source engine. Implementation language and runtime are **not publicly disclosed** and not publicly inspectable; the release notes describe features, not internals [^ed-18]. JVM-vs-native trade-offs (GC, heap, warm-up) therefore cannot be assessed, and memory sizing is chosen through instance classes or Neptune Capacity Units rather than heap settings (§5.10). Security: AWS patches the engine through engine releases. When a version reaches end of life, "you will be required to upgrade" [^ed-18]. The client-side supply chain is the open-source TinkerPop/Neo4j/SPARQL drivers plus AWS SigV4 helpers (below).

**Library and feature health.**

| Component | Latest | Date | Status |
|---|---|---|---|
| Neptune Database engine | 1.5.0.1 (1.5.0.0 on 2026-10-13; 1.4.8.1 on 2026-10-06) | 2026-11-12 | Active; EOL "TBD" [^ed-18] |
| Gremlin client support | TinkerPop 3.8.0–3.8.1 for engine 1.5.0.0+ [^ed-19]; TinkerPop 3.8.3 tagged 2026-11-23 [^ed-20] | — | Active |
| `aws/neptune-gremlin-client` (Java) | v5.0.0 | 2026-12-08 | Active [^ed-21] |
| `aws/amazon-neptune-sigv4-signer` | v5.0.0 | 2026-08-20 | Active [^ed-22] |
| `aws/graph-notebook` | 5.3.0 | 2026-08-05 | Active [^ed-23] |
| `aws/graph-explorer` (Apache-2.0) | v3.3.2 | 2026-11-10 | Active [^ed-24] |
| `aws/amazon-neptune-for-graphql` | v2.2.0 | 2026-09-21 | Active [^ed-25] |
| `awslabs/nx-neptune` (NetworkX backend) | v0.10.0 | 2026-12-01 | Active [^ed-26] |
| `aws/amazon-neptune-jdbc-driver` | v3.0.3 | 2024-03-01 | **Stale**: no release since March 2024 [^ed-27] |
| `aws/amazon-neptune-gremlin-java-sigv4` | — | — | **Archived and deprecated**: "This library is deprecated and no longer needed"; use TinkerPop's `handshakeInterceptor`/`requestInterceptor` [^ed-28] |

Engine versions 1.1.0.0 and older are marked "deprecated" [^ed-18]. The 1.2.x rows show an end-of-life date of 2026-12-04 but still read "active" on 2026-12-11 [^ed-18].

**Algorithms.** Split by product.
- **Neptune Analytics:** built in, exposed as openCypher procedures. "Over 25 optimized graph algorithms and variants in the 5 most popular categories" [^ed-29]: pathfinding (BFS, SSSP, top-K and source-target shortest path, EgoNet), centrality (degree, PageRank, closeness, eigenvector), similarity (common/total neighbors, Jaccard, overlap), clustering and community (WCC, SCC, label propagation, Louvain, Leiden) and vector similarity search (HNSW) [^ed-29]. One vector index per graph, dimension 1–65,535, defined only at graph creation. Vector updates are not transactional [^ed-30].
- **Neptune Database:** no built-in algorithm library is listed. Neptune ML adds GNNs (SageMaker and DGL) for node/edge classification and regression and link prediction, plus KG embeddings (TransE, DistMult, RotatE) [^ed-31].
- No OSS/EE split (managed only). No public algorithm roadmap is documented.

**Extensibility.** No user-defined procedures, functions or plugins are documented. Gremlin "does not support Lambda Steps", and scripts "must contain only the Gremlin language — not arbitrary Groovy or Java code" [^ed-32]. Storage, index and auth are fixed by the service (auth is IAM SigV4). The vendor procedures (`neptune.algo`) are not user-extensible [^ed-29]. Security implication: no in-engine user code runs, which removes a class of injection and sandbox-escape risk. The cost is no server-side extension point; custom logic runs client-side or in other AWS services.

**Client protocols.**

| Protocol | Product | Encoding | Notes |
|---|---|---|---|
| Gremlin over WebSocket | Database | GraphBinary or GraphSON v2/v3 | GraphSON v2 "only works with WebSockets" [^ed-32] |
| Gremlin HTTPS REST | Database | JSON (GraphSON v3 untyped preferred) | [^ed-19][^ed-32] |
| openCypher over Bolt (TCP only, no Bolt-over-WebSocket) | Database | Binary PackStream | Max 1,000 connections (512 on t3/t4g.medium); idle close after 20 min; no ALB in front [^ed-33] |
| openCypher HTTPS | Database | JSON | (§5.10) |
| SPARQL 1.1 HTTP | Database | SPARQL results formats | (§5.10) |
| Data API `ExecuteQuery` (HTTPS, CLI, SDK) | Analytics | JSON; only `OPEN_CYPHER` | Bolt, Gremlin and SPARQL are not documented for Analytics [^ed-34][^ed-35] |

- **Security.** "Neptune only allows … connections through HTTPS", TLS ≥ 1.2, TLS 1.3 from engine 1.3.2.0. Endpoints from engine 1.0.4.0 "only support HTTPS requests" [^ed-36]. There is no plaintext mode on current engines. IAM SigV4 auth is optional: without IAM DB auth, Bolt accepts `AuthTokens.none()` [^ed-33]. With IAM, Bolt connections are closed "a few minutes more than 10 days" after opening, and some drivers (Python, .NET, JavaScript, Go) "did not initially support" automatic SigV4 token renewal [^ed-33]. No client-certificate (mTLS) option is documented (§1.3). Verdict: **adequate for production when IAM database authentication is enabled and access is limited to the VPC** (private subnets, security groups). Without IAM auth, any host that can reach the endpoint can query.
- **Performance.** Gremlin GraphBinary over WebSocket and Bolt are binary and connection-oriented. Both suit pooled, long-lived connections; Bolt sessions "are not thread-safe" [^ed-33]. HTTPS REST/JSON is simpler but pays per-request HTTP and JSON costs. Gremlin sessions are capped at 10 minutes [^ed-32]. Neptune Analytics offers only HTTPS request/response [^ed-34]. Not measured in our harness (desk research).

#### Azure Cosmos DB for Apache Gremlin

**Language and runtime.** Managed, closed-source service. The implementation language and runtime of the Gremlin engine are **not publicly disclosed** and not publicly inspectable; the compatibility page describes behaviour, not internals [^ed-37]. Sizing is in request units (RU/s), not heap or memory settings (§5.9), so GC, footprint and warm-up trade-offs cannot be assessed. Security patching is Microsoft's responsibility; no engine version lifecycle is exposed to users (§5.9). The client-side supply chain is the Apache TinkerPop drivers, pinned to an old line (below).

**Library and feature health.** No retirement notice. Every Gremlin page carries banners steering readers to Graph in Microsoft Fabric (OLAP or migrating Gremlin applications) and to Cosmos DB for NoSQL (high-scale scenarios) [^ed-38].

| Component | Recommended / latest | Date | Status |
|---|---|---|---|
| TinkerPop drivers (.NET, Java, Python, Node.js, console) | **3.4.13** recommended; "3.5.*, 3.6.* have known compatibility issues" [^ed-37] | 3.4.13 tagged 2022-01-10 [^ed-39] | Pinned roughly four years behind TinkerPop 3.8.3 (2026-11-23) [^ed-20] |
| PHP (`brightzone/gremlin-php`) | 3.1.0 [^ed-37] | — | Third-party |
| Go (`supplyon/gremcos`) | v0.1.40 | last push 2024-10-25 | Community library ("doesn't offer any support or maintain the library") [^ed-37]; **repository archived** [^ed-40] |
| Graph bulk executor sample (`Azure-Samples/azure-cosmos-graph-bulk-executor`) | — | last push 2022-07-26 | Still referenced by the docs [^ed-41]; **repository archived** [^ed-42] |
| Legacy Spark connector (`Azure/azure-cosmosdb-spark`, 2.4) | — | — | **Archived**; "deprecated and is no longer being supported" [^ed-43] |
| `Microsoft.Azure.Graphs` (.NET) | — | — | FAQ: "the recommended option is to use drivers supported by Apache" [^ed-44] |

Health verdict: the service runs, but the Gremlin surface is effectively frozen. Drivers are pinned to 3.4.x, several adjacent tools are archived, and the docs point new work elsewhere.

**Algorithms.** None built in. No PageRank, shortest-path procedure, community or similarity library is documented. "Computer methods can be implemented via the Spark connector" [^ed-37]. `repeat()` traversals are capped (§5.9). Vector search is not documented for the Gremlin API. Microsoft points OLAP graph work to Graph in Microsoft Fabric, which "includes built-in graph analytics algorithms" but lists none on its overview and uses GQL, not Gremlin [^ed-45]. No OSS/EE split. No public roadmap documented for the Gremlin API.

**Extensibility.** No user extension points for Gremlin. Lambdas "aren't currently supported", and bytecode (GLV fluent) traversals are not supported [^ed-37][^ed-44]. Stored procedures, triggers or UDFs are not documented for the Gremlin API; the Gremlin FAQ does not mention them [^ed-44]. Storage, indexing (all properties auto-indexed) and auth are fixed by the service (§5.9). Security implication: no in-engine user code, so no sandbox to escape, but also no server-side customisation.

**Client protocols.**
- **Gremlin Server protocol over secure WebSocket only.** Endpoint `<account>.gremlin.cosmos.azure.com:443` with `enableSsl: true` [^ed-46][^ed-47]. The FAQ shows a different host form (`<account>.gremlin.cosmosdb.azure.com`) [^ed-44]. Serialisation is JSON. GraphSON v2 is required; "GraphSONv3 serializer isn't currently supported" [^ed-37]. There is no binary (GraphBinary) or bytecode path [^ed-37].
- **Auth over the wire:** SASL-style username `/dbs/<db>/colls/<graph>` with the account key as password, inside TLS [^ed-46][^ed-47]. No per-user identity or Entra data-plane RBAC for Gremlin (§1.3).
- **TLS:** service-wide minimum TLS 1.2; "Graph: TLS 1.2" is the per-API setting; TLS 1.3 enabled since 31 March 2025 [^ed-48]. All accounts must use TLS 1.2 or higher from 31 August 2025 [^ed-48]. The page does not document a non-TLS mode. No client-certificate (mTLS) option is documented.
- **Verdict:** wire encryption is adequate. **Production use needs the account key in a secret store with rotation (primary/secondary), private endpoints, and acceptance that every client holds a full-account credential** (§1.3).
- **Performance.** JSON GraphSON v2 over WebSocket is text-based and heavier than binary protocols. Traversals execute breadth-first [^ed-37]. Idle connections are closed after 30 minutes [^ed-44]. Pool settings are not documented on the pages checked. Per-query cost is metered in RUs (§5.9). Not measured in our harness (desk research).

[^ea-1]: GitHub languages API, neo4j/neo4j — https://api.github.com/repos/neo4j/neo4j/languages — accessed 2026-12-11
[^ea-2]: neo4j/neo4j repository (README.asciidoc, pom.xml), branch release/2026.11 — https://github.com/neo4j/neo4j/tree/release/2026.11 — accessed 2026-12-11
[^ea-3]: Neo4j Operations Manual: Memory configuration — https://neo4j.com/docs/operations-manual/current/performance/memory-configuration/ — accessed 2026-12-11
[^ea-4]: Neo4j Trust Center (Responsible Disclosure, Trust Center Updates) — https://trust.neo4j.com/ — accessed 2026-12-11
[^ea-5]: neo4j/neo4j GitHub security advisories (none published) — https://github.com/neo4j/neo4j/security/advisories — accessed 2026-12-11
[^ea-6]: neo4j/neo4j tags (2026.11.0, 5.26.35) — https://github.com/neo4j/neo4j/tags — accessed 2026-12-11
[^ea-7]: neo4j/neo4j commit history, release/2026.11 — https://github.com/neo4j/neo4j/commits/release/2026.11 — accessed 2026-12-11
[^ea-8]: neo4j-java-driver releases — https://github.com/neo4j/neo4j-java-driver/releases — accessed 2026-12-11
[^ea-9]: neo4j-python-driver releases — https://github.com/neo4j/neo4j-python-driver/releases — accessed 2026-12-11
[^ea-10]: neo4j-javascript-driver releases — https://github.com/neo4j/neo4j-javascript-driver/releases — accessed 2026-12-11
[^ea-11]: neo4j-go-driver releases — https://github.com/neo4j/neo4j-go-driver/releases — accessed 2026-12-11
[^ea-12]: neo4j-dotnet-driver releases — https://github.com/neo4j/neo4j-dotnet-driver/releases — accessed 2026-12-11
[^ea-13]: neo4j/apoc releases — https://github.com/neo4j/apoc/releases — accessed 2026-12-11
[^ea-14]: neo4j/graph-data-science releases — https://github.com/neo4j/graph-data-science/releases — accessed 2026-12-11
[^ea-15]: neo4j-kafka-connector releases — https://github.com/neo4j/neo4j-kafka-connector/releases — accessed 2026-12-11
[^ea-16]: neo4j-spark-connector releases — https://github.com/neo4j/neo4j-spark-connector/releases — accessed 2026-12-11
[^ea-17]: neo4j-graphrag-python releases — https://github.com/neo4j/neo4j-graphrag-python/releases — accessed 2026-12-11
[^ea-18]: neo4j/helm-charts releases — https://github.com/neo4j/helm-charts/releases — accessed 2026-12-11
[^ea-19]: neo4j-contrib/neo4j-streams (archived repository) — https://github.com/neo4j-contrib/neo4j-streams — accessed 2026-12-11
[^ea-20]: Neo4j HTTP API documentation (deprecated in 5.26) — https://neo4j.com/docs/http-api/current/ — accessed 2026-12-11
[^ea-21]: Neo4j Graph Data Science: Introduction (editions) — https://neo4j.com/docs/graph-data-science/current/introduction/ — accessed 2026-12-11
[^ea-22]: Neo4j Graph Data Science: Algorithms — https://neo4j.com/docs/graph-data-science/current/algorithms/ — accessed 2026-12-11
[^ea-23]: Neo4j Java Reference: User-defined procedures — https://neo4j.com/docs/java-reference/current/extending-neo4j/procedures/ — accessed 2026-12-11
[^ea-24]: Neo4j Operations Manual: Securing extensions — https://neo4j.com/docs/operations-manual/current/security/securing-extensions/ — accessed 2026-12-11
[^ea-25]: Neo4j Java Reference: Authentication and authorization plugins — https://neo4j.com/docs/java-reference/current/extending-neo4j/security-plugins/ — accessed 2026-12-11
[^ea-26]: Neo4j Bolt protocol documentation — https://neo4j.com/docs/bolt/current/bolt/ — accessed 2026-12-11
[^ea-27]: Neo4j Operations Manual: Configure connectors — https://neo4j.com/docs/operations-manual/current/configuration/connectors/ — accessed 2026-12-11
[^ea-28]: Neo4j Query API documentation — https://neo4j.com/docs/query-api/current/ — accessed 2026-12-11
[^ea-29]: Neo4j Operations Manual: SSL framework — https://neo4j.com/docs/operations-manual/current/security/ssl-framework/ — accessed 2026-12-11
[^ea-30]: Neo4j Python Driver Manual: Performance recommendations — https://neo4j.com/docs/python-manual/current/performance/ — accessed 2026-12-11
[^ea-31]: GitHub languages API, memgraph/memgraph — https://api.github.com/repos/memgraph/memgraph/languages — accessed 2026-12-11
[^ea-32]: Memgraph docs: Storage memory usage — https://memgraph.com/docs/fundamentals/storage-memory-usage — accessed 2026-12-11
[^ea-33]: Memgraph docs: C++ API for query modules — https://memgraph.com/docs/custom-query-modules/cpp — accessed 2026-12-11
[^ea-34]: memgraph/memgraph security policy page — https://github.com/memgraph/memgraph/security/policy — accessed 2026-12-11
[^ea-35]: memgraph/memgraph GitHub security advisories (none published) — https://github.com/memgraph/memgraph/security/advisories — accessed 2026-12-11
[^ea-36]: memgraph/memgraph GitHub releases (v3.14.0 release notes) — https://github.com/memgraph/memgraph/releases — accessed 2026-12-11
[^ea-37]: Memgraph docs: Release notes (v3.15.0) — https://memgraph.com/docs/release-notes — accessed 2026-12-11
[^ea-38]: memgraph/memgraph commit history, master — https://github.com/memgraph/memgraph/commits/master — accessed 2026-12-11
[^ea-39]: memgraph/mage (archived repository, README merge notice) — https://github.com/memgraph/mage — accessed 2026-12-11
[^ea-40]: Memgraph docs: Advanced algorithms — https://memgraph.com/docs/advanced-algorithms — accessed 2026-12-11
[^ea-41]: memgraph/mgcxx (archived repository) — https://github.com/memgraph/mgcxx — accessed 2026-12-11
[^ea-42]: Memgraph docs: Client libraries — https://memgraph.com/docs/client-libraries — accessed 2026-12-11
[^ea-43]: Memgraph docs: Python client quick start — https://memgraph.com/docs/client-libraries/python — accessed 2026-12-11
[^ea-44]: memgraph/pymgclient releases — https://github.com/memgraph/pymgclient/releases — accessed 2026-12-11
[^ea-45]: memgraph/mgclient releases — https://github.com/memgraph/mgclient/releases — accessed 2026-12-11
[^ea-46]: memgraph/rsmgclient releases — https://github.com/memgraph/rsmgclient/releases — accessed 2026-12-11
[^ea-47]: memgraph/gqlalchemy releases — https://github.com/memgraph/gqlalchemy/releases — accessed 2026-12-11
[^ea-48]: memgraph/mgconsole releases — https://github.com/memgraph/mgconsole/releases — accessed 2026-12-11
[^ea-49]: memgraph/helm-charts releases — https://github.com/memgraph/helm-charts/releases — accessed 2026-12-11
[^ea-50]: memgraph/nodemgclient repository — https://github.com/memgraph/nodemgclient — accessed 2026-12-11
[^ea-51]: Memgraph docs: Available algorithms — https://memgraph.com/docs/advanced-algorithms/available-algorithms — accessed 2026-12-11
[^ea-52]: Memgraph docs: Vector search — https://memgraph.com/docs/querying/vector-search — accessed 2026-12-11
[^ea-53]: Memgraph docs: Custom query modules — https://memgraph.com/docs/custom-query-modules — accessed 2026-12-11
[^ea-54]: Memgraph docs: Rust API for query modules — https://memgraph.com/docs/custom-query-modules/rust — accessed 2026-12-11
[^ea-55]: Memgraph docs: Auth system integrations — https://memgraph.com/docs/database-management/authentication-and-authorization/auth-system-integrations — accessed 2026-12-11
[^ea-56]: Memgraph docs: SSL encryption — https://memgraph.com/docs/database-management/ssl-encryption — accessed 2026-12-11
[^ea-57]: Memgraph docs: Monitoring — https://memgraph.com/docs/database-management/monitoring — accessed 2026-12-11
[^ea-58]: FalkorDB v6.0.0 release notes — https://github.com/FalkorDB/FalkorDB/releases/tag/v6.0.0 — accessed 2026-12-11
[^ea-59]: GitHub languages API, FalkorDB/FalkorDB — https://api.github.com/repos/FalkorDB/FalkorDB/languages — accessed 2026-12-11
[^ea-60]: FalkorDB README (main) — https://github.com/FalkorDB/FalkorDB/blob/main/README.md — accessed 2026-12-11
[^ea-61]: FalkorDB GitHub releases — https://github.com/FalkorDB/FalkorDB/releases — accessed 2026-12-11
[^ea-62]: FalkorDB docs: Configuration — https://docs.falkordb.com/configuration.html — accessed 2026-12-11
[^ea-63]: FalkorDB/FalkorDB repository root (main; .gitmodules, fuzz, proofs; no SECURITY.md) — https://github.com/FalkorDB/FalkorDB — accessed 2026-12-11
[^ea-64]: FalkorDB Cargo.toml (main) — https://github.com/FalkorDB/FalkorDB/blob/main/Cargo.toml — accessed 2026-12-11
[^ea-65]: FalkorDB/FalkorDB GitHub security advisories (none published) — https://github.com/FalkorDB/FalkorDB/security/advisories — accessed 2026-12-11
[^ea-66]: FalkorDB v4.24.0 release notes — https://github.com/FalkorDB/FalkorDB/releases/tag/v4.24.0 — accessed 2026-12-11
[^ea-67]: FalkorDB/FalkorDB commit history, main — https://github.com/FalkorDB/FalkorDB/commits/main — accessed 2026-12-11
[^ea-68]: FalkorDB/falkordb-rs-next-gen (archived repository) — https://github.com/FalkorDB/falkordb-rs-next-gen — accessed 2026-12-11
[^ea-69]: FalkorDB docs: Client libraries — https://docs.falkordb.com/getting-started/clients.html — accessed 2026-12-11
[^ea-70]: FalkorDB/falkordb-py releases — https://github.com/FalkorDB/falkordb-py/releases — accessed 2026-12-11
[^ea-71]: FalkorDB/falkordb-ts releases — https://github.com/FalkorDB/falkordb-ts/releases — accessed 2026-12-11
[^ea-72]: FalkorDB/JFalkorDB releases — https://github.com/FalkorDB/JFalkorDB/releases — accessed 2026-12-11
[^ea-73]: FalkorDB/falkordb-rs releases — https://github.com/FalkorDB/falkordb-rs/releases — accessed 2026-12-11
[^ea-74]: FalkorDB/falkordb-go releases — https://github.com/FalkorDB/falkordb-go/releases — accessed 2026-12-11
[^ea-75]: FalkorDB/NFalkorDB releases — https://github.com/FalkorDB/NFalkorDB/releases — accessed 2026-12-11
[^ea-76]: FalkorDB/GraphRAG-SDK releases — https://github.com/FalkorDB/GraphRAG-SDK/releases — accessed 2026-12-11
[^ea-77]: FalkorDB/falkordb-browser releases — https://github.com/FalkorDB/falkordb-browser/releases — accessed 2026-12-11
[^ea-78]: FalkorDB/FalkorDB-MCPServer releases — https://github.com/FalkorDB/FalkorDB-MCPServer/releases — accessed 2026-12-11
[^ea-79]: FalkorDB docs: Algorithms — https://docs.falkordb.com/algorithms/ — accessed 2026-12-11
[^ea-80]: FalkorDB docs: Indexing — https://docs.falkordb.com/cypher/indexing — accessed 2026-12-11
[^ea-81]: FalkorDB docs: User-defined functions — https://docs.falkordb.com/udfs/ — accessed 2026-12-11
[^ea-82]: Redis docs: ACL — https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/ — accessed 2026-12-11
[^ea-83]: FalkorDB docs: Bolt support — https://docs.falkordb.com/bolt_support.html — accessed 2026-12-11
[^ea-84]: FalkorDB v4.20.0 release notes ("remove bolt support") — https://github.com/FalkorDB/FalkorDB/releases/tag/v4.20.0 — accessed 2026-12-11
[^ea-85]: FalkorDB src/config.rs at v6.2.1 (BOLT_PORT "accepted and unused") — https://github.com/FalkorDB/FalkorDB/blob/v6.2.1/src/config.rs — accessed 2026-12-11
[^ea-86]: Redis docs: TLS — https://redis.io/docs/latest/operate/oss_and_stack/management/security/encryption/ — accessed 2026-12-11
[^ea-87]: Redis docs: Pipelining — https://redis.io/docs/latest/develop/use/pipelining/ — accessed 2026-12-11
[^eb-1]: GitHub vesoft-inc/nebula repository (languages, releases) — https://github.com/vesoft-inc/nebula — accessed 2026-12-11
[^eb-2]: NebulaGraph 3.8.0 docs, Prepare resources — https://docs.nebula-graph.io/3.8.0/4.deployment-and-installation/1.resource-preparations/ — accessed 2026-12-11
[^eb-3]: vesoft-inc/nebula Thrift IDL directory src/interface — https://github.com/vesoft-inc/nebula/tree/master/src/interface — accessed 2026-12-11
[^eb-4]: NebulaGraph 3.8.0 docs, Storage service configuration (memory tracker) — https://docs.nebula-graph.io/3.8.0/5.configurations-and-logs/1.configurations/4.storage-config/ — accessed 2026-12-11
[^eb-5]: CISA et al., The Case for Memory Safe Roadmaps — https://www.cisa.gov/resources-tools/resources/case-memory-safe-roadmaps — accessed 2026-12-11
[^eb-6]: vesoft-inc/nebula security advisories — https://github.com/vesoft-inc/nebula/security/advisories — accessed 2026-12-11
[^eb-7]: vesoft-inc/nebula commit history (master) — https://github.com/vesoft-inc/nebula/commits/master — accessed 2026-12-11
[^eb-8]: vesoft-inc/nebula milestones — https://github.com/vesoft-inc/nebula/milestones — accessed 2026-12-11
[^eb-9]: nebula-python releases and v5.3.0 pyproject.toml — https://github.com/vesoft-inc/nebula-python/releases — accessed 2026-12-11
[^eb-10]: nebula-java releases and v5.3.3 client/pom.xml — https://github.com/vesoft-inc/nebula-java/releases — accessed 2026-12-11
[^eb-11]: nebula-go releases and v5.3.0 go.mod — https://github.com/vesoft-inc/nebula-go/releases — accessed 2026-12-11
[^eb-12]: nebula-cpp releases — https://github.com/vesoft-inc/nebula-cpp/releases — accessed 2026-12-11
[^eb-13]: nebula-python README, Compatibility Matrix — https://github.com/vesoft-inc/nebula-python — accessed 2026-12-11
[^eb-14]: nebula-spark-connector releases — https://github.com/vesoft-inc/nebula-spark-connector/releases — accessed 2026-12-11
[^eb-15]: nebula-flink-connector releases — https://github.com/vesoft-inc/nebula-flink-connector/releases — accessed 2026-12-11
[^eb-16]: nebula-operator releases — https://github.com/vesoft-inc/nebula-operator/releases — accessed 2026-12-11
[^eb-17]: nebula-algorithm repository and releases — https://github.com/vesoft-inc/nebula-algorithm — accessed 2026-12-11
[^eb-18]: nebula-exchange repository and releases — https://github.com/vesoft-inc/nebula-exchange — accessed 2026-12-11
[^eb-19]: Archived repositories vesoft-inc/nebula-graph and vesoft-inc/nebula-storage — https://github.com/vesoft-inc/nebula-graph ; https://github.com/vesoft-inc/nebula-storage — accessed 2026-12-11
[^eb-20]: Repositories nebula-http-gateway, nebula-console, nebula-studio, nebula-rust, nebula-contrib/nebula-node — https://github.com/vesoft-inc/nebula-http-gateway ; https://github.com/vesoft-inc/nebula-console ; https://github.com/vesoft-inc/nebula-studio ; https://github.com/vesoft-inc/nebula-rust ; https://github.com/nebula-contrib/nebula-node — accessed 2026-12-11
[^eb-21]: NebulaGraph 3.8.0 docs, NebulaGraph Algorithm — https://docs.nebula-graph.io/3.8.0/graph-computing/nebula-algorithm/ — accessed 2026-12-11
[^eb-22]: vesoft-inc/nebula UDF loader and defaults (FunctionUdfManager.cpp, FunctionManager.cpp, conf/nebula-graphd.conf.default) — https://github.com/vesoft-inc/nebula/blob/master/src/common/function/FunctionUdfManager.cpp ; https://github.com/vesoft-inc/nebula/blob/master/conf/nebula-graphd.conf.default — accessed 2026-12-11
[^eb-23]: NebulaGraph 3.8.0 docs, Deploy full-text index (Elasticsearch) — https://docs.nebula-graph.io/3.8.0/4.deployment-and-installation/6.deploy-text-based-index/2.deploy-es/ — accessed 2026-12-11
[^eb-24]: vesoft-inc/nebula GraphFlags.cpp (enable_authorize, auth_type) — https://github.com/vesoft-inc/nebula/blob/master/src/graph/service/GraphFlags.cpp — accessed 2026-12-11
[^eb-25]: NebulaGraph 3.8.0 docs, Clients overview — https://docs.nebula-graph.io/3.8.0/14.client/1.nebula-client/ — accessed 2026-12-11
[^eb-26]: NebulaGraph 3.8.0 docs, SSL encryption — https://docs.nebula-graph.io/3.8.0/7.data-security/4.ssl/ — accessed 2026-12-11
[^eb-27]: TigerGraph 4.2 docs, Internal architecture — https://www.tigergraph.com/docs/tigergraph-server/4.2/intro/internal-architecture — accessed 2026-12-11
[^eb-28]: TigerGraph Server 4.2 release notes — https://www.tigergraph.com/docs/tigergraph-server/4.2/release-notes/ — accessed 2026-12-11
[^eb-29]: TigerGraph 4.2 docs, Security (vulnerability remediation) — https://www.tigergraph.com/docs/tigergraph-server/4.2/security/ — accessed 2026-12-11
[^eb-30]: TigerGraph Server current (4.3) release notes — https://www.tigergraph.com/docs/tigergraph-server/current/release-notes/ — accessed 2026-12-11
[^eb-31]: TigerGraph Release and Lifecycle Policy — https://www.tigergraph.com/docs/home/reference/release-and-lifecycle-policy — accessed 2026-12-11
[^eb-32]: pyTigerGraph releases and pyproject.toml — https://github.com/tigergraph/pyTigerGraph — accessed 2026-12-11
[^eb-33]: tigergraph-mcp releases — https://github.com/tigergraph/tigergraph-mcp/releases — accessed 2026-12-11
[^eb-34]: tigergraph/graphrag releases — https://github.com/tigergraph/graphrag/releases — accessed 2026-12-11
[^eb-35]: TigerGraph JDBC driver README (ecosys) — https://github.com/tigergraph/ecosys/tree/master/tools/etl/tg-jdbc-driver — accessed 2026-12-11
[^eb-36]: tigergraph/gsql-graph-algorithms repository (branches, releases, algorithms folder) — https://github.com/tigergraph/gsql-graph-algorithms — accessed 2026-12-11
[^eb-37]: tigergraph/agent-skills (archived) — https://github.com/tigergraph/agent-skills — accessed 2026-12-11
[^eb-38]: TigerGraph GSQL Graph Data Science Library, Introduction — https://www.tigergraph.com/docs/graph-ml/current/intro/ — accessed 2026-12-11
[^eb-39]: tigergraph/tg-gnn repository — https://github.com/tigergraph/tg-gnn — accessed 2026-12-11
[^eb-40]: TigerGraph 4.2 docs, Comparison of editions — https://www.tigergraph.com/docs/tigergraph-server/4.2/intro/comparison-of-editions — accessed 2026-12-11
[^eb-41]: TigerGraph GSQL reference, Query user-defined functions — https://www.tigergraph.com/docs/gsql-ref/current/querying/func/query-user-defined-functions — accessed 2026-12-11
[^eb-42]: TigerGraph docs, REST API — https://www.tigergraph.com/docs/tigergraph-server/current/API/ — accessed 2026-12-11
[^eb-43]: pyTigerGraph docs, Introduction — https://www.tigergraph.com/docs/pytigergraph/current/intro/ — accessed 2026-12-11
[^eb-44]: TigerGraph docs (current), Encrypting connections — https://www.tigergraph.com/docs/tigergraph-server/current/security/encrypting-connections — accessed 2026-12-11
[^eb-45]: GitHub JanusGraph/janusgraph repository (languages, releases, commits) — https://github.com/JanusGraph/janusgraph — accessed 2026-12-11
[^eb-46]: JanusGraph docs, JanusGraph Server — https://docs.janusgraph.org/operations/server/ — accessed 2026-12-11
[^eb-47]: JanusGraph docs, Changelog — https://docs.janusgraph.org/changelog/ — accessed 2026-12-11
[^eb-48]: JanusGraph docs, Storage backends — https://docs.janusgraph.org/storage-backend/ — accessed 2026-12-11
[^eb-49]: JanusGraph docs, Index backends — https://docs.janusgraph.org/index-backend/ — accessed 2026-12-11
[^eb-50]: JanusGraph security policy and advisories — https://github.com/JanusGraph/janusgraph/security — accessed 2026-12-11
[^eb-51]: Apache TinkerPop downloads — https://tinkerpop.apache.org/download.html — accessed 2026-12-11
[^eb-52]: GitHub apache/tinkerpop repository (languages, commits) — https://github.com/apache/tinkerpop — accessed 2026-12-11
[^eb-53]: JanusGraph Python and .NET client repositories — https://github.com/JanusGraph/janusgraph-python ; https://github.com/JanusGraph/janusgraph-dotnet — accessed 2026-12-11
[^eb-54]: JanusGraph/janusgraph-docker (archived) and janusgraph-dist/docker — https://github.com/JanusGraph/janusgraph-docker ; https://github.com/JanusGraph/janusgraph/tree/master/janusgraph-dist/docker — accessed 2026-12-11
[^eb-55]: JanusGraph milestones — https://github.com/JanusGraph/janusgraph/milestones — accessed 2026-12-11
[^eb-56]: JanusGraph docs, JanusGraph with TinkerPop's Hadoop-Gremlin — https://docs.janusgraph.org/advanced-topics/hadoop/ — accessed 2026-12-11
[^eb-57]: Apache TinkerPop reference documentation (VertexProgram, pageRank/peerPressure steps) — https://tinkerpop.apache.org/docs/current/reference/ — accessed 2026-12-11
[^eb-58]: Apache TinkerPop 3.8.3 gremlin-applications.asciidoc (Gremlin Server configuration, security, script execution) — https://github.com/apache/tinkerpop/blob/3.8.3/docs/src/reference/gremlin-applications.asciidoc — accessed 2026-12-11
[^eb-59]: JanusGraph v1.2.0 conf/gremlin-server/gremlin-server.yaml — https://github.com/JanusGraph/janusgraph/blob/v1.2.0/janusgraph-dist/src/assembly/static/conf/gremlin-server/gremlin-server.yaml — accessed 2026-12-11
[^ec-1]: GitHub API, ArcadeData/arcadedb language breakdown — https://api.github.com/repos/ArcadeData/arcadedb/languages — accessed 2026-12-11
[^ec-2]: ArcadeDB releases (GitHub) — https://github.com/ArcadeData/arcadedb/releases — accessed 2026-12-11
[^ec-3]: ArcadeDB commit history, main branch — https://github.com/ArcadeData/arcadedb/commits/main — accessed 2026-12-11
[^ec-4]: ArcadeDB GitHub security advisories — https://github.com/ArcadeData/arcadedb/security/advisories — accessed 2026-12-11
[^ec-5]: ArcadeDB 26.12.1 release notes — https://github.com/ArcadeData/arcadedb/releases/tag/26.12.1 — accessed 2026-12-11
[^ec-6]: ArcadeDB docs, Performance Tuning (source) — https://github.com/ArcadeData/arcadedb-docs/blob/main/src/main/asciidoc/how-to/operations/performance-tuning.adoc — accessed 2026-12-11
[^ec-7]: ArcadeDB docs, Settings reference (source) — https://github.com/ArcadeData/arcadedb-docs/blob/main/src/main/asciidoc/reference/settings.adoc — accessed 2026-12-11
[^ec-8]: ArcadeDB docs, Graph Algorithms (source) — https://github.com/ArcadeData/arcadedb-docs/blob/main/src/main/asciidoc/reference/graph-algorithms/chapter.adoc — accessed 2026-12-11
[^ec-9]: ArcadeDB docs, Graph OLAP Engine (source) — https://github.com/ArcadeData/arcadedb-docs/blob/main/src/main/asciidoc/how-to/data-modeling/graph-olap.adoc — accessed 2026-12-11
[^ec-10]: ArcadeDB docs, SQL Custom Functions (source) — https://github.com/ArcadeData/arcadedb-docs/blob/main/src/main/asciidoc/reference/sql/sql-custom-functions.adoc — accessed 2026-12-11
[^ec-11]: ArcadeDB docs, PostgreSQL Wire Protocol (source) — https://github.com/ArcadeData/arcadedb-docs/blob/main/src/main/asciidoc/how-to/connectivity/postgres.adoc — accessed 2026-12-11
[^ec-12]: ArcadeDB docs, MongoDB protocol (source) — https://github.com/ArcadeData/arcadedb-docs/blob/main/src/main/asciidoc/reference/mongodb-ql/mongo.adoc — accessed 2026-12-11
[^ec-13]: ArcadeDB docs, gRPC API (source) — https://github.com/ArcadeData/arcadedb-docs/blob/main/src/main/asciidoc/reference/grpc-api.adoc — accessed 2026-12-11
[^ec-14]: ArcadeData GitHub organisation repositories — https://github.com/orgs/ArcadeData/repositories — accessed 2026-12-11
[^ec-15]: arcadedb-python releases — https://github.com/ArcadeData/arcadedb-python/releases — accessed 2026-12-11
[^ec-16]: ArcadeDB source, AlgoPageRank.java at tag 26.12.1 — https://github.com/ArcadeData/arcadedb/blob/26.12.1/engine/src/main/java/com/arcadedb/query/opencypher/procedures/algo/AlgoPageRank.java — accessed 2026-12-11
[^ec-17]: ArcadeDB open milestones — https://github.com/ArcadeData/arcadedb/milestones — accessed 2026-12-11
[^ec-18]: ArcadeDB docs, Neo4j BOLT Protocol (source) — https://github.com/ArcadeData/arcadedb-docs/blob/main/src/main/asciidoc/how-to/connectivity/bolt.adoc — accessed 2026-12-11
[^ec-19]: Stardog Platform release notes — https://docs.stardog.com/release-notes/stardog-platform — accessed 2026-12-11
[^ec-20]: Stardog Capacity Planning — https://docs.stardog.com/operating-stardog/server-administration/capacity-planning — accessed 2026-12-11
[^ec-21]: Stardog Memory Management — https://docs.stardog.com/operating-stardog/server-administration/memory-management — accessed 2026-12-11
[^ec-22]: stardog-union GitHub organisation repositories — https://github.com/orgs/stardog-union/repositories — accessed 2026-12-11
[^ec-23]: pystardog releases — https://github.com/stardog-union/pystardog/releases — accessed 2026-12-11
[^ec-24]: stardog.js tags — https://github.com/stardog-union/stardog.js/tags — accessed 2026-12-11
[^ec-25]: Stardog helm-charts repository (archived) — https://github.com/stardog-union/helm-charts — accessed 2026-12-11
[^ec-26]: kube-stardog-stack releases — https://github.com/stardog-oss/kube-stardog-stack/releases — accessed 2026-12-11
[^ec-27]: stardog-graviton repository (archived, deprecated) — https://github.com/stardog-union/stardog-graviton — accessed 2026-12-11
[^ec-28]: Stardog Graph Analytics algorithms — https://docs.stardog.com/graph-analytics/algorithms — accessed 2026-12-11
[^ec-29]: Stardog Graph Analytics setup — https://docs.stardog.com/graph-analytics/setup — accessed 2026-12-11
[^ec-30]: Stardog Path Queries — https://docs.stardog.com/query-stardog/path-queries — accessed 2026-12-11
[^ec-31]: Stardog Similarity Search tutorial (deprecated) — https://docs.stardog.com/tutorials/similarity-search — accessed 2026-12-11
[^ec-32]: Stardog Query Functions extension — https://docs.stardog.com/developing/extending-stardog/query-functions — accessed 2026-12-11
[^ec-33]: Stardog Aggregates extension — https://docs.stardog.com/developing/extending-stardog/aggregates — accessed 2026-12-11
[^ec-34]: Stardog HTTP Server extension — https://docs.stardog.com/developing/extending-stardog/http-server — accessed 2026-12-11
[^ec-35]: Stardog Stored Functions — https://docs.stardog.com/operating-stardog/database-administration/stored-functions — accessed 2026-12-11
[^ec-36]: Stardog Java programming (SNARL and HTTP APIs) — https://docs.stardog.com/developing/programming-with-stardog/java — accessed 2026-12-11
[^ec-37]: Stardog Encryption in Transit — https://docs.stardog.com/operating-stardog/security/encryption-in-transit — accessed 2026-12-11
[^ec-38]: Stardog Configuring the BI Server — https://docs.stardog.com/operating-stardog/configuring-the-bi-server — accessed 2026-12-11
[^ec-39]: Stardog BI Tools and SQL Queries — https://docs.stardog.com/query-stardog/bi-tools-and-sql-queries — accessed 2026-12-11
[^ec-40]: Stardog Trust and Security Center — https://www.stardog.com/trust-security-center/ — accessed 2026-12-11
[^ec-41]: GraphDB 11.5 release notes — https://graphdb.ontotext.com/documentation/11.5/release-notes.html — accessed 2026-12-11
[^ec-42]: GraphDB 11.5 Requirements — https://graphdb.ontotext.com/documentation/11.5/requirements.html — accessed 2026-12-11
[^ec-43]: GraphDB 11.5 Configuring GraphDB memory — https://graphdb.ontotext.com/documentation/11.5/configuring-graphdb-memory.html — accessed 2026-12-11
[^ec-44]: GraphDB 11.5 Vulnerabilities — https://graphdb.ontotext.com/documentation/11.5/vulnerabilities.html — accessed 2026-12-11
[^ec-45]: Ontotext-AD GitHub organisation repositories — https://github.com/orgs/Ontotext-AD/repositories — accessed 2026-12-11
[^ec-46]: graphdb.js releases — https://github.com/Ontotext-AD/graphdb.js/releases — accessed 2026-12-11
[^ec-47]: graphdb-helm releases — https://github.com/Ontotext-AD/graphdb-helm/releases — accessed 2026-12-11
[^ec-48]: GraphDB 11.5 Graph path search — https://graphdb.ontotext.com/documentation/11.5/graph-path-search.html — accessed 2026-12-11
[^ec-49]: GraphDB 11.5 Ranking results (RDF Rank) — https://graphdb.ontotext.com/documentation/11.5/ranking-results.html — accessed 2026-12-11
[^ec-50]: GraphDB 11.5 Semantic similarity searches — https://graphdb.ontotext.com/documentation/11.5/semantic-similarity-searches.html — accessed 2026-12-11
[^ec-51]: GraphDB 11.5 ChatGPT Retrieval connector — https://graphdb.ontotext.com/documentation/11.5/retrieval-graphdb-connector.html — accessed 2026-12-11
[^ec-52]: GraphDB 11.5 Licensing (edition matrix) — https://graphdb.ontotext.com/documentation/11.5/licensing.html — accessed 2026-12-11
[^ec-53]: GraphDB documentation index — https://graphdb.ontotext.com/documentation/ — accessed 2026-12-11
[^ec-54]: GraphDB 11.5 Plugin API — https://graphdb.ontotext.com/documentation/11.5/plug-in-api.html — accessed 2026-12-11
[^ec-55]: GraphDB 11.5 JavaScript functions — https://graphdb.ontotext.com/documentation/11.5/javascript-functions.html — accessed 2026-12-11
[^ec-56]: GraphDB 11.5 Clients and APIs — https://graphdb.ontotext.com/documentation/11.5/clients-and-apis.html — accessed 2026-12-11
[^ec-57]: GraphDB 11.5 Encryption — https://graphdb.ontotext.com/documentation/11.5/encryption.html — accessed 2026-12-11
[^ec-58]: GraphDB 11.5 Access control — https://graphdb.ontotext.com/documentation/11.5/access-control.html — accessed 2026-12-11
[^ec-59]: GraphDB 11.5 Creating a cluster — https://graphdb.ontotext.com/documentation/11.5/creating-a-cluster.html — accessed 2026-12-11
[^ec-60]: GraphDB 11.5 SQL access over JDBC — https://graphdb.ontotext.com/documentation/11.5/sql-access-over-jdbc.html — accessed 2026-12-11
[^ec-61]: GraphDB 11.5 Using GraphDB LLM tools with external clients (MCP) — https://graphdb.ontotext.com/documentation/11.5/using-graphdb-llm-tools-with-external-clients.html — accessed 2026-12-11
[^ec-62]: GraphDB 11.5 GraphQL — https://graphdb.ontotext.com/documentation/11.5/graphql.html — accessed 2026-12-11
[^ec-63]: graphdb-example-plugin repository — https://github.com/Ontotext-AD/graphdb-example-plugin — accessed 2026-12-11
[^ec-64]: Ontotext-AD/rdf4j (fork of eclipse-rdf4j/rdf4j) — https://github.com/Ontotext-AD/rdf4j — accessed 2026-12-11
[^ec-65]: GitHub API, Ontotext-AD/graphdb-workbench language breakdown — https://api.github.com/repos/Ontotext-AD/graphdb-workbench/languages — accessed 2026-12-11
[^ed-1]: GitHub REST API, noetl/ehgraph language breakdown — https://api.github.com/repos/noetl/ehgraph/languages — accessed 2026-12-11
[^ed-2]: noetl/ehgraph workspace Cargo.toml — https://github.com/noetl/ehgraph/blob/main/Cargo.toml — accessed 2026-12-11
[^ed-3]: noetl/ehgraph README — https://github.com/noetl/ehgraph/blob/main/README.md — accessed 2026-12-11
[^ed-4]: noetl/ehgraph crates/ehgraph-store/src/lock.rs — https://github.com/noetl/ehgraph/blob/main/crates/ehgraph-store/src/lock.rs — accessed 2026-12-11
[^ed-5]: noetl/ehgraph Cargo.lock — https://github.com/noetl/ehgraph/blob/main/Cargo.lock — accessed 2026-12-11
[^ed-6]: noetl/ehgraph CI workflow (.github/workflows/ci.yml) — https://github.com/noetl/ehgraph/blob/main/.github/workflows/ci.yml — accessed 2026-12-11
[^ed-7]: noetl/ehgraph security advisories (none published) — https://github.com/noetl/ehgraph/security/advisories — accessed 2026-12-11
[^ed-8]: noetl/ehgraph releases (none published) — https://github.com/noetl/ehgraph/releases — accessed 2026-12-11
[^ed-9]: GitHub REST API, noetl/ehgraph repository metadata (archived, pushed_at, license) — https://api.github.com/repos/noetl/ehgraph — accessed 2026-12-11
[^ed-10]: noetl/ehgraph commit history (main) — https://github.com/noetl/ehgraph/commits/main — accessed 2026-12-11
[^ed-11]: noetl/ehgraph wiki: Cypher (support table, Bolt section, roadmap) — https://github.com/noetl/ehgraph/blob/main/docs/wiki/Cypher.md — accessed 2026-12-11
[^ed-12]: noetl/ehgraph wiki: API and MCP — https://github.com/noetl/ehgraph/blob/main/docs/wiki/API-and-MCP.md — accessed 2026-12-11
[^ed-13]: noetl/ehgraph wiki: Roadmap — https://github.com/noetl/ehgraph/blob/main/docs/wiki/Roadmap.md — accessed 2026-12-11
[^ed-14]: noetl/ehgraph wiki: Operations — https://github.com/noetl/ehgraph/blob/main/docs/wiki/Operations.md — accessed 2026-12-11
[^ed-15]: noetl/ehgraph crates/ehgraph/src/bolt.rs — https://github.com/noetl/ehgraph/blob/main/crates/ehgraph/src/bolt.rs — accessed 2026-12-11
[^ed-16]: noetl/ehgraph PR #35, "fix(bolt): set TCP_NODELAY on accepted sockets (#33)" (merged 2026-12-10) — https://github.com/noetl/ehgraph/pull/35 — accessed 2026-12-11
[^ed-17]: noetl/ehgraph issue #33, "Bolt: ~40 ms per request (no TCP_NODELAY, multi-write replies)" (closed 2026-12-10) — https://github.com/noetl/ehgraph/issues/33 — accessed 2026-12-11
[^ed-18]: Amazon Neptune User Guide, Engine releases — https://docs.aws.amazon.com/neptune/latest/userguide/engine-releases.html — accessed 2026-12-11
[^ed-19]: Amazon Neptune User Guide, Accessing a Neptune graph with Gremlin (TinkerPop version table) — https://docs.aws.amazon.com/neptune/latest/userguide/access-graph-gremlin.html — accessed 2026-12-11
[^ed-20]: apache/tinkerpop tag 3.8.3 (commit dated 2026-11-23) — https://github.com/apache/tinkerpop/tree/3.8.3 — accessed 2026-12-11
[^ed-21]: aws/neptune-gremlin-client releases (v5.0.0, 2026-12-08) — https://github.com/aws/neptune-gremlin-client/releases — accessed 2026-12-11
[^ed-22]: aws/amazon-neptune-sigv4-signer releases (v5.0.0, 2026-08-20) — https://github.com/aws/amazon-neptune-sigv4-signer/releases — accessed 2026-12-11
[^ed-23]: aws/graph-notebook releases (5.3.0, 2026-08-05) — https://github.com/aws/graph-notebook/releases — accessed 2026-12-11
[^ed-24]: aws/graph-explorer releases (v3.3.2, 2026-11-10) — https://github.com/aws/graph-explorer/releases — accessed 2026-12-11
[^ed-25]: aws/amazon-neptune-for-graphql releases (v2.2.0, 2026-09-21) — https://github.com/aws/amazon-neptune-for-graphql/releases — accessed 2026-12-11
[^ed-26]: awslabs/nx-neptune releases (v0.10.0, 2026-12-01) — https://github.com/awslabs/nx-neptune/releases — accessed 2026-12-11
[^ed-27]: aws/amazon-neptune-jdbc-driver releases (v3.0.3, 2024-03-01) — https://github.com/aws/amazon-neptune-jdbc-driver/releases — accessed 2026-12-11
[^ed-28]: aws/amazon-neptune-gremlin-java-sigv4 (archived; README "Deprecated") — https://github.com/aws/amazon-neptune-gremlin-java-sigv4 — accessed 2026-12-11
[^ed-29]: Neptune Analytics User Guide, Algorithms — https://docs.aws.amazon.com/neptune-analytics/latest/userguide/algorithms.html — accessed 2026-12-11
[^ed-30]: Neptune Analytics User Guide, Vector index — https://docs.aws.amazon.com/neptune-analytics/latest/userguide/vector-index.html — accessed 2026-12-11
[^ed-31]: Amazon Neptune User Guide, Neptune ML — https://docs.aws.amazon.com/neptune/latest/userguide/machine-learning.html — accessed 2026-12-11
[^ed-32]: Amazon Neptune User Guide, Gremlin standards compliance (differences) — https://docs.aws.amazon.com/neptune/latest/userguide/access-graph-gremlin-differences.html — accessed 2026-12-11
[^ed-33]: Amazon Neptune User Guide, Using the Bolt protocol to make openCypher queries — https://docs.aws.amazon.com/neptune/latest/userguide/access-graph-opencypher-bolt.html — accessed 2026-12-11
[^ed-34]: Neptune Analytics User Guide, Query APIs — https://docs.aws.amazon.com/neptune-analytics/latest/userguide/query-APIs.html — accessed 2026-12-11
[^ed-35]: Neptune Analytics User Guide, ExecuteQuery — https://docs.aws.amazon.com/neptune-analytics/latest/userguide/query-APIs-execute-query.html — accessed 2026-12-11
[^ed-36]: Amazon Neptune User Guide, Encrypting connections (TLS/SSL) — https://docs.aws.amazon.com/neptune/latest/userguide/security-ssl.html — accessed 2026-12-11
[^ed-37]: Azure Cosmos DB for Apache Gremlin, Gremlin compatibility/support — https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/support — accessed 2026-12-11
[^ed-38]: Azure Cosmos DB for Apache Gremlin, Overview (banners) — https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/overview — accessed 2026-12-11
[^ed-39]: apache/tinkerpop tag 3.4.13 (commit dated 2022-01-10) — https://github.com/apache/tinkerpop/tree/3.4.13 — accessed 2026-12-11
[^ed-40]: supplyon/gremcos (archived) — https://github.com/supplyon/gremcos — accessed 2026-12-11
[^ed-41]: Azure Cosmos DB for Apache Gremlin, Bulk executor (.NET/Java) — https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/bulk-executor-dotnet — accessed 2026-12-11
[^ed-42]: Azure-Samples/azure-cosmos-graph-bulk-executor (archived) — https://github.com/Azure-Samples/azure-cosmos-graph-bulk-executor — accessed 2026-12-11
[^ed-43]: Azure/azure-cosmosdb-spark (archived; 2.4 connector deprecated) — https://github.com/Azure/azure-cosmosdb-spark — accessed 2026-12-11
[^ed-44]: Azure Cosmos DB for Apache Gremlin, FAQ — https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/faq — accessed 2026-12-11
[^ed-45]: Microsoft Fabric, Graph overview — https://learn.microsoft.com/en-us/fabric/graph/overview — accessed 2026-12-11
[^ed-46]: Azure Cosmos DB for Apache Gremlin, Quickstart .NET — https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/quickstart-dotnet — accessed 2026-12-11
[^ed-47]: Azure Cosmos DB for Apache Gremlin, Quickstart Gremlin console — https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/quickstart-console — accessed 2026-12-11
[^ed-48]: Azure Cosmos DB, Self-serve minimum TLS version enforcement — https://learn.microsoft.com/en-us/azure/cosmos-db/self-serve-minimum-tls-enforcement — accessed 2026-12-11



#### Google Cloud Spanner Graph

**Language and runtime.** Closed-source engine. The implementation language and runtime are **not publicly disclosed** in the reviewed documentation [^sb-7]. Managed Spanner and Spanner Omni "share the same distributed database engine", and Omni "runs the same underlying query engine" but not every feature [^sb-7]. Replication is Paxos-based ("custom Paxos implementation") [^sb-3][^sb-6]. Managed Spanner's TrueTime uses hardware atomic clocks and GPS receivers; Omni uses a software-defined TrueTime API [^sb-7]. GC, heap and warm-up trade-offs cannot be assessed. Sizing is in nodes or processing units on managed Spanner (1 node = 1,000 PU) [^sa-36] and in vCPUs on Omni, with "4 GB of RAM for every vCPU" and 500 GB of storage per vCPU [^sa-4]. Security patching: Google patches managed Spanner without downtime [^sb-7]. On Omni the operator patches. LTS release `2026.r4-lts` gets security fixes "for up to one year" [^sa-2]. Omni Linux servers are documented on x86-64 only; Linux arm64 server builds are not documented [^sa-4].

**Library and feature health.**

| Component | Latest | Date | Status |
|---|---|---|---|
| Spanner Omni | `2026.r5.2`; LTS line `2026.r4-lts.3` | 2026-11-22; 2026-11-20 | GA since 2026-09-30; Azure added 2026-12-02 [^sb-11] |
| Spanner Graph algorithms (managed) | — | — | **Preview** (Pre-GA terms); not available on Omni [^sb-4][^sa-7] |
| Python client (`google-cloud-spanner`) | v3.72.3 | 2026-12-10 | Active; moved to the google-cloud-python monorepo, old repo archived [^sb-13] |
| Go client (`spanner`) | v1.96.2 | 2026-11-22 | Active [^sb-13] |
| Java client and JDBC | monorepo google-cloud-java v1.99.0 (Spanner artifact version not checked) | 2026-12-11 | Active in the monorepo; java-spanner and java-spanner-jdbc repos archived [^sb-13] |
| Node.js client | v8.6.0 (last standalone) | 2026-01-29 | Standalone repo archived; current location not verified [^sb-13] |
| C# / Ruby / PHP / C++ clients | 5.13.0-beta16 / v2.37.4 / v2.12.1 / v3.14.2 | 2026-12-07 / 12-08 / 12-03 / 11-24 | Active [^sb-13] |
| PGAdapter (PostgreSQL wire proxy) | v0.57.1 | 2026-12-11 | Active; PostgreSQL dialect only, so not usable for graph [^sb-13][^sb-2] |
| `langchain-google-spanner-python` | v0.10.0 | 2026-07-21 | Active [^sb-13] |
| `spanner-graph-notebook` | v1.1.12 | 2026-11-30 | Active; supports Omni from 1.1.11 [^sb-13][^sb-17] |

Official client repositories checked carry Apache-2.0 licences [^sa-11][^sa-12][^sa-13][^sa-14][^sa-15]. Omni supports only the Java, Go and Python clients [^sa-7].

**Algorithms.** Split by deployment.
- **Managed:** "Spanner Graph algorithms" are in **Preview**, Enterprise or Enterprise Plus only. They run as `CALL <Algorithm>(...)` in GQL (example: WeaklyConnectedComponents), write output to Cloud Storage or back to Spanner, and run on Data Boost compute billed in serverless processing units [^sb-4]. Categories: "centrality, clustering, similarity, and path finding" [^sa-31]. Google claims they "scale up to tens of billions of edges with runtimes from minutes to tens of minutes" (**vendor-published**) [^sb-4]. They need `spanner.databases.runGraphAlgorithms` (role `roles/spanner.graphIntelligenceUser`) [^sb-4]. The algorithm catalogue page was not read.
- **In-query path features (managed and Omni):** quantified path patterns (e.g. `->{1,4}`, maximum traversal depth 100), path modes WALK, ACYCLIC and TRAIL, and `ANY SHORTEST` [^sb-10][^sa-37].
- **Omni:** "Scale-up graph algorithms" are not supported [^sa-7].
- Vector search (KNN/ANN) and full-text `SEARCH()` work with graph queries on both [^sb-8]. "High-scale ANN" is listed as excluded on Omni [^sa-7], but the Omni GA release note says Omni supports ANN for "up to 1 billion vectors" using workers in the Commercial edition [^sb-11]. The documentation is inconsistent.

**Extensibility.** Graphs are a schema layer over existing tables and SQL views (`CREATE PROPERTY GRAPH`) [^sb-9][^sb-8]. Schemaless designs use JSON property columns [^sb-8]. Managed Spanner adds `MODEL` DDL and ML/AI functions, which are not available on Omni [^sa-7]. No user-defined procedure or server-side plugin mechanism was documented in the pages reviewed. Storage, indexing and auth are fixed by the service on managed Spanner (IAM) and by Omni's internal role system, which does not support custom roles [^sa-29]. Security implication: no documented in-engine user code, so there is no sandbox to escape. Custom logic runs client-side or in other services.

**Client protocols.**

| Protocol | Deployment | Encoding | Notes |
|---|---|---|---|
| gRPC API | Managed and Omni | Protocol Buffers over HTTP/2 | Only API on Omni [^sa-7][^sb-7] |
| REST API | Managed only | JSON over HTTPS | Not on Omni [^sa-7] |
| PostgreSQL wire via PGAdapter | Managed and Omni | PostgreSQL protocol | PostgreSQL-dialect databases only; "Spanner Graph isn't available in the PostgreSQL dialect" [^sb-14][^sb-2] |

- **Security (managed).** Google "automatically manages and enforces TLS", with IAM authentication [^sb-7]. A Google Cloud blog post says hybrid post-quantum key exchange protects traffic to `*.googleapis.com`; the start date is not documented [^sa-26]. Spanner-specific mTLS and workload-identity documentation was not reviewed [^sa-20]. Verdict: **adequate for production with IAM and fine-grained access control**. How FGAC applies to property graphs is not documented (§5.13).
- **Security (Omni).** "You must configure TLS 1.3 for client-server connections and mutual TLS (mTLS) for server-server connections" [^sa-7]. Auth is by password (OPAQUE protocol, requires TLS) or by client certificates signed by the deployment CA. Access tokens expire after 60 minutes [^sa-29]. Every deployment ships with an `admin`/`admin` user that must be changed immediately [^sa-29]. The Spanner Graph notebook documents plain-text as well as TLS and mTLS connections to Omni [^sb-17]. Verdict: **adequate only once TLS is configured and the default credential replaced.**
- **Performance.** gRPC with binary Protocol Buffers. Managed client libraries use multiplexed sessions by default (Java ≥6.98.0, Node ≥8.3.0) and multiple gRPC channels (Java default 4) with dynamic channel pooling [^sb-15]. Not measured in our harness (desk research).

---

## 5. Per-database profiles

Each profile follows the same structure. Statements about edition gating are taken from the vendor's own editions or licensing pages. Where vendor pages contradict each other, the profile says so.

### 5.1 TigerGraph

- **Data model & query languages.** Property graph.
  - GSQL, openCypher and GSQL pattern matching are available in all editions [3].
  - 4.2 introduced "Syntax V3", which combines GSQL, openCypher and GQL-style patterns.
  - A native `VECTOR` attribute with hybrid graph and vector search was also added in 4.2 [1].
  - Full ISO GQL conformance: not claimed. The docs state support for GQL's path-pattern matching syntax (`MATCH`/`FROM`) only [^vg6-10].
  - Transactions are ACID with MVCC and read-committed isolation by default [4].
- **Architecture.** Native massively parallel processing (MPP) engine:
  - C++ Graph Processing Engine (GPE) and Graph Storage Engine (GSE) [5];
  - REST++ and GSQL servers;
  - bundled Kafka, ZooKeeper and NGINX.
- **Scaling.** Horizontal.
  - Partitions are spread across nodes using hash buckets.
  - The replication factor is set at install and defaults to 1, meaning no HA.
  - Clusters can be expanded, shrunk and repartitioned [6][7].
- **Performance (published).**
  - TigerGraph is the only candidate in this evaluation with **LDBC-audited** results. These are LDBC SNB Business Intelligence (BI) results at SF100, SF1000 and SF10000, audited between 2022 and 2024, all on TigerGraph 3.7.0 [8][230]–[234]. The figures are in Section 5.1.1.
  - It has no entries in the audited SNB Interactive results [24].
  - The vendor separately publishes a 108 TB LDBC SNB-derived run. The page states that run is **not** an official audited LDBC result [9]; it is **vendor-published**.
  - **We did not run TigerGraph.** The Community Edition licence prohibits running, sharing or publishing benchmark or comparison tests (Section 3, item 8, "Benchmark Testing") [10]; see Section 2.4. TigerGraph appears in this report through desk research and LDBC's published audits only.
- **Reliability & HA.**
  - HA replicates partitions. Queries continue through node failures, with the system adjusting "typically up to 30 seconds".
  - While a node is down, query installation, schema changes and exports are blocked [11].
  - Backup (all Enterprise only) is online and incremental, with point-in-time restore. Targets are local disk, S3, Azure and GCS [12][1].
  - Point-in-time restore has 1-second timestamp granularity, but schema and RBAC revert only to the nearest backup [13].
  - Cross-region replication feeds a read-only DR cluster through Kafka MirrorMaker. Syncing stops after `IMPORT`, `DROP ALL` or `CLEAR GRAPH STORE` [14].
  - No RPO/RTO is published.
- **Security.**
  - Authentication: password, LDAP, SAML and OIDC SSO, OIDC JWT [15].
  - Authorization: RBAC, fine-grained query privileges and row policies [15].
  - Encryption at rest is **not built in**; the docs point to disk- or filesystem-level encryption [16].
  - Audit logs exist but are off by default [17].
  - Compliance: SOC 2 Type 2 (corporate, on-premises software and Savanna) and ISO 27001 [18]. HIPAA is not listed.
- **Operations.**
  - Official Kubernetes Operator, installed with Helm or the `kubectl-tg` plugin [19].
  - Supported on EKS, GKE, AKS and OpenShift [19].
  - Rolling upgrades since Operator v1.5.0 [1].
  - Prometheus and Grafana monitoring guidance [19].
- **Licensing & cost.**
  - Community Edition is free for internal use, capped at 300 GB of combined graph and vector data, with no support and no benchmarking [10].
  - The editions page says Community is "single server only". The licence text says the cap applies whether the database is on one server or distributed [3][10]. **The two pages conflict; confirm with the vendor.**
  - Enterprise only: clustering, HA replication, cross-region replication, backup/restore and point-in-time restore, LDAP/SSO, custom RBAC, and encryption in motion [3].
  - Enterprise is an annual licence priced by data capacity; list prices are not published [3].
- **Ecosystem.**
  - Spark connector [22] and Kafka/Iceberg loaders [2].
  - Graph data science library of 50+ GSQL algorithms.
  - pyTigerGraph.
  - GraphRAG and CoPilot projects [23].
- **Managed.** Savanna runs on AWS only; GCP and Azure are "in development" [20]. Plan sizes run from TG-4 to TG-64 [21].
- **ehgraph vs TigerGraph.** They do not compete on scale. TigerGraph is built for distributed deep-link analytics on very large graphs. ehgraph is deliberately single-node for graphs of about 10^6 elements, where it argues partitioning hurts traversal [216]. ehgraph's advantages are an Apache 2.0 licence without data caps, embeddability and a small footprint. Its gaps are HA, security and analytics depth.

*Measured results: none. TigerGraph was not run, for licence reasons (Section 2.4).*

#### 5.1.1 Published audited results (not measured by us)

> **These are not our measurements.** The figures below come from LDBC's audited-results listing [8] and the audit documents it links to: full disclosure reports and executive summaries [230]–[234]. They were produced by the test sponsor under LDBC audit, on hardware and scale factors unrelated to our test environment. They are **not comparable** with any measured chart or table in this report and must not be plotted alongside them.

**Common to all five audits** [230]–[234]:

- **Workload:** LDBC SNB Business Intelligence, specification v2.2.0, disjoint read-write mode.
- **System under test:** TigerGraph **3.7.0**, availability date 2022-09-15, under an Enterprise licence provided by TigerGraph. This is several releases behind the 4.2.7 LTS reviewed in Section 2.2.
- **Test sponsor:** TigerGraph.
- **Auditor organisation:** Pometry. The summaries describe the auditor as "independent and impartial".
- **Funding:** AMD funded each audit (and, for the 2022 run, provided the hardware). The disclosure reports state that LDBC and the auditor accepted this arrangement.
- **Price basis:** "Power@SF/$" and "Throughput@SF/$" use the reported 3-year total system cost (hardware, licence and maintenance).

| Report date | Scale factor | Hardware (as disclosed) | Power@SF | Throughput@SF | Power@SF/$ | Throughput@SF/$ | Total system cost (USD) | Source |
|---|---|---|---|---|---|---|---|---|
| 2022-11-09 | 1000 | 1× Dell PowerEdge R6625: 2× AMD EPYC 9354 (32 cores / 64 threads each; 64 cores total), 1.5 TB RAM, NVMe; Ubuntu 20.04.5 | 30,990.08 | 12,993.85 | 22.90 | 9.60 | 1,353,315.09 | [230] |
| 2023-04-06 | 100 | 1× AWS EC2 r6a.4xlarge: AMD EPYC 7R13, 8 cores / 16 threads, 128 GiB RAM, 400 GB gp3 | 6,253.72 | 3,723.44 | 43.79 | 26.07 | 142,815 | [231] |
| 2023-04-06 | 1000 | 4× AWS EC2 r6a.8xlarge, each AMD EPYC 7R13, 16 cores / 32 threads, 256 GiB RAM, 1,000 GB gp3 | 23,951.74 | 10,605.12 | 18.39 | 8.14 | 1,302,174 | [232] |
| 2023-04-06 | 10000 | 48× AWS EC2 r6a.8xlarge (per-instance specification as above) | 89,444.50 | 41,025.76 | 11.36 | 5.21 | 7,871,354 | [233] |
| 2024-10-10 | 1000 | 1× Dell PowerEdge R7725 (provided by AMD): 2× AMD EPYC 9355 (32 cores / 64 threads each), 1.5 TiB RAM, NVMe; Ubuntu 22.04.4 | 34,949.74 | 15,089.13 | 24.99 | 10.79 | 1,398,469.32 | [234] |

**Notes:**

- LDBC's listing page shows the same Power@SF and Throughput@SF, rounded to integers [8].
- For the 2024 audit, the 3.7.0 installation script was edited to accept Ubuntu 22.04 [234].
- The listing also contains one non-candidate system, TuGraph, at SF30000 (2023-12-03) [8]. It is outside this evaluation and is not discussed further.
- Audited results show what TigerGraph 3.7.0 Enterprise achieved on this analytical workload with large dedicated hardware. They say nothing about OLTP latency, the current 4.x releases, or the Community Edition.

### 5.2 NebulaGraph

- **Data model & query languages.** Property graph organised into spaces, tags and edge types [27].
  - Open-source nGQL is only partly openCypher-compatible: `MATCH`, `OPTIONAL MATCH` and `WITH` work, but openCypher DDL/DML, Bolt and APOC are not supported [28].
  - Enterprise 5.x adds native ISO GQL [29], vector search (5.1) and hybrid graph, vector and full-text retrieval (5.2) [26].
- **Architecture.** Storage and compute are separated:
  - stateless `graphd` (query);
  - `metad` (Raft-replicated metadata; 3 recommended);
  - `storaged` (RocksDB-based KVStore with multi-group Raft) [31][32].
  - Each edge is stored twice, once with its source vertex and once with its destination [32].
- **Scaling.** Horizontal; query and storage tiers scale independently [31].
  - Sharding is a static hash on vertex ID.
  - `partition_num` (default 100) and `replica_factor` (default 1; 3 recommended) are fixed at `CREATE SPACE`. Changing them means recreating the space [33].
- **Performance (published).**
  - No LDBC-audited results [8][24].
  - Vendor benchmark reports for 3.4 and 3.5 on LDBC SNB SF100-derived data report only *relative* gains between versions. They state they "are not LDBC Benchmark Results" [34]. **Vendor-published.**
  - Enterprise 5.0 claims "up to 3x faster" queries than the previous version [29]. **Vendor-published.**
- **Reliability & HA.**
  - Raft per partition, majority-acknowledged writes, automatic leader re-election [32].
  - Community backup tool (BR) limits [35]:
    - full backups only;
    - DDL and DML blocked during backup;
    - restore requires downtime and an identical host layout;
    - restoring one space clears the other spaces;
    - not supported on container-based clusters.
  - Enterprise adds incremental backup and "cross center sync" [36].
  - Point-in-time restore: not supported. Community BR takes full backups only, with no incremental backups or PITR [^vg6-31]. RPO/RTO: not published.
- **Security.**
  - Community: local passwords and fixed built-in roles per space (GOD, ADMIN, DBA, USER, GUEST) [37].
  - Enterprise only: LDAP [38]; node, edge and property-level permissions in 5.0 [29]; audit log [36].
  - TLS between clients and services [39].
  - Encryption at rest: not documented for either edition as of Dec 2026. The data-security docs cover SSL in transit only [^vg6-32].
  - Cloud compliance: SOC 2 Type I was announced, but the original announcement URL now returns an error. As of Dec 2026, no live official page confirms it; the announcement post still returns 404.
- **Operations.**
  - NebulaGraph Operator (Apache 2.0): Helm install, scaling, rolling upgrade within the same X.Y version, backup/restore, mTLS [40].
  - Prometheus exporter and Grafana dashboard [41].
- **Licensing & cost.**
  - Open-source 3.x is Apache 2.0 [42], with no data or core caps found.
  - The vendor's pricing table marks these as Enterprise/Cloud only: ISO GQL, vectors, fine-grained permissions, zones and built-in algorithms [30]. The table is icon-based, so confirm with the vendor.
  - An AWS Marketplace listing prices Enterprise per storage node and per query node per month [43].
- **Ecosystem.**
  - Spark and Flink connectors, Exchange (Spark-based import, including from Kafka), Studio.
  - NebulaGraph Algorithm (Spark GraphX) [45]; its last release was v3.2.0 (2024-02-20, last commit 2024-08-19), and Exchange's last release was v3.8.0 (2024-04-26) [^eb-17][^eb-18].
  - MCP server and GraphRAG offerings [26].
- **Managed.** NebulaGraph Cloud runs the 5.2 engine, with AWS documented [44]. Azure: an Azure Marketplace listing for Nebula Graph Cloud exists [^vg5-38]; GCP: no listing found.
- **Risk.** The open-source line has had no release since 3.8.0 (source archive dated May 2024) [25], while features ship in the closed 5.x line. A self-hosted open-source deployment would be on a stagnant codebase. The ecosystem confirms this: NebulaGraph Algorithm last released in February 2024 and Exchange in April 2024, the 3.x (Thrift) drivers last shipped in October 2024, and the actively released 5.x drivers use gRPC for Enterprise 5.x [^eb-17][^eb-18][^eb-9][^eb-10][^eb-11].
- **ehgraph vs NebulaGraph.** NebulaGraph is a proven distributed design for very large graphs. ehgraph offers none of its scale-out. Both are Apache 2.0 in their open forms. ehgraph's Cypher subset is closer to openCypher than OSS nGQL in some areas (e.g. Bolt support), but narrower overall [212].

**Measured results (NebulaGraph OSS 3.8.0, single pod; Section 3).**

- **Correctness.** Passed every correctness check on both hosts and at both sizes.
- **Bulk load.** Fastest of the seven engines: 200,383 elements/s at M on amd64 and 131,292 on arm64.
- **Reads (amd64, M).** Mid-field: point 0.27 ms, 1-hop 0.35 ms, 3-hop 5.45 ms and shortest path 2.58 ms (p50). On arm64 the medians were 2.12, 2.25, 13.2 and 6.91 ms.
- **Concurrency.**
  - 1-hop throughput peaked at 8 clients (19,580 ops/s on amd64) and fell at 32 clients (15,222 ops/s).
  - The client used only 2.79 cores, so the limit was on the server side.
  - Its p99 at 32 clients was the highest of the seven: 63.6 ms (amd64) and 46.9 ms (arm64).
- **Writes.** 0.29 ms p50 on amd64 and 3.43 ms on arm64. NebulaGraph does not sync its WAL on every write by default (Section 3.3), and nGQL sends each write as two statements in one request.
- **Footprint at M.** 313 MiB RSS and 172 MiB disk (amd64).
- **Timeouts** are enforced only by the client.
- **ehgraph versus NebulaGraph (measured):**
  - ehgraph had lower point and 1-hop medians on both hosts (amd64 M: 0.23 against 0.27 ms and 0.27 against 0.35 ms; arm64 M: 0.90 against 2.12 ms and 0.96 against 2.25 ms).
  - ehgraph more than doubled NebulaGraph's 32-client throughput (37,378 against 15,222 ops/s on amd64).
  - NebulaGraph was faster on 3-hop on amd64 (5.45 against 9.10 ms; on arm64 ehgraph was slightly faster, 12.6 against 13.2 ms) and on shortest path (2.58 against 20.8 ms).
  - NebulaGraph loaded faster and used much less memory (313 against 4,119 MiB at M).

### 5.3 Neo4j

- **Data model & query languages.** Labeled property graph with Cypher 25.
  - Neo4j documents GQL (ISO/IEC 39075) conformance: most mandatory features are supported [47].
  - Native `VECTOR` type and HNSW vector indexes in both Community and Enterprise [65].
- **Architecture.**
  - Community: single instance [48].
  - Enterprise: Raft-based clusters. Primaries take writes (2F+1 primaries tolerate F faults). Secondaries are asynchronous read copies, up to 20 per database. Causal consistency uses bookmarks [50].
  - The `block` store format is Enterprise-only [49]. A Neo4j docs page says Community receives `block` format in 2026.11 [65]; confirm on upgrade.
- **Scaling.**
  - Vertical, plus read scale-out through secondaries [50].
  - Composite databases (Fabric) federate or partition across databases. Enterprise only, not on Aura [51].
  - **Infinigraph** (property sharding, from 2025.12):
    - The topology lives in one Raft "graph shard"; properties are hash-distributed across property shards.
    - It requires a **separate subscription** and is not available on Aura [52].
- **Performance (published).**
  - Neo4j publishes no throughput or latency figures that we could find.
  - Competitor comparisons involving Neo4j (from Memgraph, FalkorDB and ArcadeDB) are **vendor-published by those competitors** and often use old Neo4j versions [76][94][159].
  - LDBC-audited results: none. Neo4j has no audit on the LDBC SNB Interactive or BI audited-results lists as of Dec 2026 [^vg6-11][^vg6-12].
- **Reliability & HA.**
  - Community: offline dump/load only [53].
  - Enterprise: online full and differential backups, and point-in-time restore (`--restore-until` a transaction ID or timestamp) with `s3://`, `gs://` and `azb://` targets [53][54].
  - Self-managed RPO/RTO: not published.
  - AuraDB Business Critical: hourly point-in-time restore, 99.95% SLA [55].
- **Security.**
  - Enterprise only:
    - LDAP/AD, OIDC SSO and Kerberos [56];
    - RBAC with label- and property-based fine-grained privileges [57];
    - `security.log` and `query.log` [58].
  - Post-quantum TLS since 2026.05 [69].
  - Aura: AES-256 at rest, TLS 1.2/1.3, customer-managed keys [59].
  - The trust center lists ISO/IEC 27001:2022, SOC 2 Type 2, HIPAA and others [60]. For Aura, the AuraDB product page states compliance with ISO 27001, ISO 20243, SOC 2 Type II, SOC 3, GDPR, CCPA and HIPAA [^vg6-13].
- **Operations.**
  - Official Helm charts for standalone and cluster (Apache 2.0) [61].
  - No Kubernetes operator in the documentation.
  - Prometheus metrics are Enterprise only [62].
  - Documented rolling upgrades, including from 5.26 LTS to 2025–2026 versions [63].
- **Licensing & cost.**
  - Community is GPLv3. Enterprise is commercial [55].
  - Enterprise-only features confirmed in the documentation:
    - clustering [50];
    - online backup and point-in-time restore [53];
    - Prometheus metrics [62];
    - security and query logs [58];
    - LDAP/SSO and RBAC [56][57];
    - composite databases [51];
    - `block` store format [49].
  - Graph Data Science: Community is capped at 4 CPU cores; Enterprise is licensed separately [64].
  - AuraDB tiers [55]:

    | Tier | Price basis | Notes |
    |---|---|---|
    | Free | Free | Neo4j's own pages give conflicting limits [68] |
    | Professional | Per GB-hour | No SLA |
    | Business Critical | Per GB-hour | RBAC, SSO, 99.95% SLA |
    | Virtual Dedicated Cloud | Contact sales | Customer-managed keys, private endpoints |

- **Ecosystem.** The broadest of the candidates:
  - GDS, Kafka connector with CDC source [66], Spark connector;
  - first-party GraphRAG Python package [67];
  - MCP server; drivers for all major languages.
- **ehgraph vs Neo4j.** ehgraph imitates parts of the Neo4j surface: a Query API v2-shaped endpoint, and Bolt 5.0/4.4 tested with the official Neo4j Python driver [212][219]. That eases client reuse. But ehgraph lacks:
  - Neo4j's TCK breadth: ehgraph passes 58.8% of all openCypher TCK scenarios, 84.1% of those inside its model [212];
  - clustering, security features, procedures and algorithms.

  For bounded topology data, its advantages are an Apache 2.0 licence (versus GPLv3 with paid HA) and embedding in a Rust host.

**Measured results (Neo4j Community 5.26.35; Section 3).**

- **Correctness.** Passed every correctness check on both hosts and at both sizes.
- **Deep traversal.** Among the strongest engines for deep traversal in our runs.
  - On amd64 at M it had the lowest shortest-path median and p99 (0.57 ms and 0.78 ms) and the second-lowest 3-hop median (1.19 ms, after FalkorDB's 0.96 ms; Neo4j had the lowest 3-hop median in the 2026-12-09 runs).
  - Its shortest-path p99 was also the lowest of the seven on arm64 (2.68 ms).
- **Simple reads (amd64, M).** Point 0.31 ms and 1-hop 0.37 ms (p50).
- **Concurrency.** 32-client 1-hop throughput was 38,918 ops/s (amd64) and 29,257 ops/s (arm64). On amd64 the client used 18.4 cores, so the result is probably client-limited (Section 3.7).
- **Writes.** 0.80 ms p50 / 1.53 ms p99 (amd64) and 4.77 / 9.59 ms (arm64), with the transaction log made durable on each commit.
- **Bulk load.** 53,208 elements/s (amd64) and 42,898 (arm64).
- **Footprint at M.**
  - RSS was 3,833 MiB, of which 3,632 MiB was already resident when idle: the configured heap and page cache.
  - Disk was 900 MiB, of which 516 MiB was present before load.
- **PageRank.** Not available in Community (no GDS).
- **ehgraph versus Neo4j (measured).** Both make every commit durable, so this is the closest like-for-like write comparison in the test.
  - Neo4j's single writes were faster (0.80 against 1.55 ms on amd64; 4.77 against 12.0 ms on arm64).
  - Neo4j was much faster on 3-hop (1.19 against 9.10 ms) and shortest path (0.57 against 20.8 ms).
  - ehgraph had lower point and 1-hop medians on both hosts (amd64: 0.23 against 0.31 ms and 0.27 against 0.37 ms).
  - 32-client throughput was similar (37,378 against 38,918 ops/s on amd64; 33,221 against 29,257 on arm64).
  - ehgraph loaded faster (91,709 against 53,208 elements/s on amd64).
  - RSS was similar at M (4,119 against 3,833 MiB), for different reasons: ehgraph's grows with the data, while Neo4j's is mostly pre-reserved.

### 5.4 Memgraph

- **Data model & query languages.** Property graph with an openCypher dialect.
  - Documented differences from Neo4j include built-in BFS/DFS/weighted shortest path in place of `shortestPath`, and some unsupported functions [71].
  - MAGE is an algorithm library of query modules (C/C++/Python) [72]. The separate `memgraph/mage` repository is archived; from 3.8.0 MAGE is developed inside `memgraph/memgraph` [^ea-39][^ea-40].
- **Architecture.** In-memory C++ engine with three storage modes [73]:
  - `IN_MEMORY_TRANSACTIONAL` (default): ACID, write-ahead log and snapshots.
  - `IN_MEMORY_ANALYTICAL`: no WAL and no replication.
  - `ON_DISK_TRANSACTIONAL`: RocksDB-based, labelled **experimental**, with no replication or HA.
- **Scaling.** Single writer (MAIN) with REPLICAs for read scale-out; replication is available in Community [74]. No sharding is documented. Multi-tenancy is Enterprise [75].
- **Performance (published).**
  - Memgraph's benchmark page claims "up to 41x" lower latency and higher throughput than Neo4j [76]. A 2022 comparison against Neo4j 5.1 is marked outdated by the vendor [77]. A 2024 write-speed comparison is also available [88]. All are **vendor-published**; versions and hardware vary.
  - LDBC-audited results: none. Memgraph has no audit on the LDBC SNB Interactive or BI audited-results lists as of Dec 2026 [^vg6-11][^vg6-12].
- **Reliability & HA.**
  - Automatic failover is **Enterprise**. It uses Raft coordinators (3 is standard), with health checks every 1 s and an instance marked down after 5 s [78][79].
  - Replication modes [78]:
    - SYNC (default): RPO can be non-zero.
    - ASYNC: recent writes can be lost.
    - STRICT_SYNC: two-phase commit, zero data loss.
  - Backup: create a snapshot and copy the files. Restore with `RECOVER SNAPSHOT`, including from S3 [80].
  - Point-in-time restore is not documented. CRON-scheduled snapshots are Enterprise [75].
- **Security.**
  - Enterprise only: RBAC, label- and property-based access control, LDAP/SAML/OIDC, audit log [75][81].
  - TLS for Bolt and intra-cluster traffic, with no edition restriction stated [82].
  - Encryption at rest: no native support; the vendor points to disk-level encryption (e.g. LUKS) [^vg6-2]. Compliance certifications: none published (no SOC 2 or ISO 27001 claim found; memgraph.com/security and /trust return 404 as of Dec 2026).
- **Operations.**
  - Helm charts for standalone and HA (2 data instances plus 3 coordinators) [83].
  - A Kubernetes operator is recommended over the HA chart, which Memgraph plans to deprecate [79]; the operator is described as work in progress.
  - Prometheus metrics are Enterprise only [84].
- **Licensing & cost.**
  - Community is **BSL 1.1**. Production use is allowed for internal business purposes; offering it as a service or redistributing it is not. It converts to Apache 2.0 on a change date in 2030 (2030-09-12 on the current master branch; the v3.9.0 tag carries a malformed date), or four years after a version's first public release, whichever comes first [85][^vg6-1].
  - Enterprise only: HA with automatic failover, multi-tenancy, RBAC/LBAC, SSO/LDAP, audit, metrics, CRON snapshots [75].
  - The Enterprise licence is priced on memory, by quote [75][86].
- **Ecosystem.** MAGE (including LLM and embedding modules), LangChain and LlamaIndex integrations, vector search and GraphRAG in Community [72][86].
- **Managed.** Memgraph Cloud runs Enterprise on AWS, up to 32 GB RAM per instance [87].
- **ehgraph vs Memgraph.** Both are memory-resident.
  - Memgraph offers Community replication, a mature algorithm library and broader Cypher.
  - ehgraph offers a more permissive licence (Apache 2.0 versus BSL), an embeddable library mode, and an append-only versioned log with history kept by design (soft deletes, graph versions) [211][212].

**Measured results (Memgraph 3.9.0, MAGE image; Section 3).**

- **Correctness.** Passed every correctness check on both hosts and at both sizes.
- **Short reads.** Among the fastest engines for short reads.
  - On amd64 at M: point 0.11 ms, 1-hop 0.16 ms, 2-hop 0.15 ms and 3-hop 1.47 ms (p50).
  - Its point-read median on arm64 (0.083 ms) was the lowest of any engine on that host.
- **Shortest path was slow.** The median was 96.6 ms (amd64) and 121 ms (arm64) at M, against 4.67 ms and 6.86 ms at S.
- **Concurrency.**
  - 32-client throughput was 36,776 ops/s on amd64 (client: 13.6 cores).
  - On arm64 it reached 43,430 ops/s, second only to FalkorDB.
- **Writes.** 0.12 ms p50 (amd64). By default the WAL is fsynced only every 100,000 transactions (Section 3.3).
- **Bulk load.** 90,215 elements/s (amd64) and 65,419 (arm64).
- **PageRank.** 0.91 s at M on amd64, with all three requested parameters honoured. Scores passed the accuracy check.
- **Footprint at M.** 800 MiB RSS after load (526 MiB idle) and 141 MiB disk (amd64).
- **ehgraph versus Memgraph (measured):**
  - Memgraph had lower point, 1-hop, 2-hop and 3-hop medians on both hosts.
  - 32-client throughput was similar on amd64 (37,378 against 36,776 ops/s) but higher for Memgraph on arm64 (43,430 against 33,221).
  - ehgraph's shortest-path median was lower (20.8 against 96.6 ms on amd64; 23.9 against 121 ms on arm64), but its p99 was higher (164 against 107 ms on amd64).
  - Memgraph used much less memory (800 against 4,119 MiB).
  - Write latencies are not comparable, because ehgraph fsyncs every write.

### 5.5 FalkorDB

- **Data model & query languages.**
  - Property graph represented as sparse adjacency matrices (GraphBLAS) [90].
  - openCypher with documented limitations, e.g. LIMIT does not bound eager writes [91].
  - Runs as a module of Valkey or Redis 8+, accessed over RESP. Bolt support was removed in v4.20.0 and `BOLT_PORT` is unused in 6.x; the docs still describe experimental Bolt [104][^ea-83][^ea-84][^ea-85].
  - Range, full-text and vector indexes.
- **Architecture.**
  - A single process; each graph is one Redis key [93].
  - The v6 line is a new engine written in Rust; it replaces the C engine of the 4.x releases. The 4.x C line is still released in parallel (4.24.0 on 2026-12-10); this evaluation measured 4.22.6 [^ea-58][^ea-61]. Don't mix 4.x and 6.x nodes in one replication group [89][92].
- **Scaling.**
  - A single graph **cannot be sharded**. A Redis cluster distributes *different* graphs across shards [93].
  - One large graph is limited to vertical scaling. Many-tenant workloads (many small graphs) scale out well.
- **Performance (published, vendor).**
  - A vendor benchmark against Neo4j reports p50 55 ms and p99 136.2 ms for FalkorDB, versus p50 577.5 ms and p99 46,923.8 ms for Neo4j. The workload was an 82/18 read/write mix on SNAP Pokec; versions were not stated [94].
  - The vendor homepage gives different figures for the same comparison [95].
  - **Vendor-published and internally inconsistent; treat as indicative only.**
- **Reliability & HA.**
  - Asynchronous master/replica replication. Automatic failover requires Sentinel or Cluster [92][100].
  - Persistence uses RDB and AOF. AOF `everysec` can lose about 1 s of writes [96].
  - Online `BGSAVE` snapshots [96].
  - No RPO/RTO is published.
- **Security.**
  - Redis ACLs, including key-pattern scoping and read-only graph users [97].
  - Native LDAP/OIDC: none documented.
  - No property-level security.
  - TLS on Cloud Startup tier and above [98].
  - The vendor announces SOC 2 Type II [99]; scope is not published.
- **Operations.**
  - Kubernetes via Bitnami Redis Sentinel or Cluster Helm charts, or the KubeBlocks operator [100][101].
  - Prometheus: no native endpoint is documented for the open-source server. FalkorDB Enterprise (Kubernetes) and FalkorDB Cloud expose `/metrics` through exporter containers [^vg6-6].
- **Licensing & cost.**
  - Dual licensed **SSPLv1 or AGPLv3** at the user's option [102]. Both licences carry obligations if FalkorDB is offered as a network service; legal review is advised.
  - FalkorDB Cloud tiers [98]:

    | Tier | What it includes |
    |---|---|
    | Free | No HA, no backups, no TLS |
    | Startup | Backups and TLS |
    | Pro | HA, cluster, multi-zone |
    | Enterprise | VPC and 24/7 support |

- **Ecosystem.** GraphRAG SDK with an MCP server [103]; LangChain, LlamaIndex and Graphiti integrations; browser UI [95].
- **ehgraph vs FalkorDB.** Both target memory-resident graphs and AI/agent tooling: FalkorDB has a GraphRAG SDK, ehgraph exposes MCP tools [219]. FalkorDB's strengths are Redis-ecosystem HA, a managed cloud, and multi-tenant scale-out. ehgraph's are an Apache 2.0 licence, an embedded mode, and versioned history with time-travel reads, plus multi-statement serializable transactions [213].

**Measured results (FalkorDB 4.22.6; Section 3).**

- **Correctness.** Passed every correctness check on both hosts and at both sizes.
- **Simple reads.** The fastest engine for simple reads on amd64. At M: point 0.067 ms, 1-hop 0.097 ms and 2-hop 0.10 ms (p50).
- **Concurrency.**
  - Highest 32-client throughput on both hosts: 71,205 ops/s (amd64) and 52,524 ops/s (arm64) at M.
  - The client used 8.63 cores on amd64, well below the client limit seen for other engines.
- **arm64.** Single-client latencies were much higher (point 0.85 ms, 1-hop 0.99 ms at M), in line with the host effect seen for all engines.
- **Deeper queries.**
  - 3-hop was 0.96 ms (amd64), the lowest of the seven in the rerun (2.00 ms in the 2026-12-09 runs).
  - The shortest-path median rose from 1.30 ms at S to 5.70 ms at M on amd64 (28.2 ms at M in the 2026-12-09 runs, with the same image; Section 3.12). On arm64 it was 7.61 ms at M.
- **Bulk load.** 35,295 elements/s (amd64), the second-slowest of the seven.
- **Writes.** 0.10 ms p50 (amd64), with no AOF and RDB snapshots only (Section 3.3).
- **PageRank.** 0.55 s at M on amd64 (1.56 s in the 2026-12-09 runs), using FalkorDB's own defaults because the API takes no parameters. Scores passed the accuracy check.
- **Footprint at M.** 153 MiB RSS (amd64) and 543 MiB (arm64). Disk was 0.00 MiB because no snapshot had been written; FalkorDB held no durable copy at measurement time.
- **ehgraph versus FalkorDB (measured):**
  - On amd64, FalkorDB had lower medians on every read workload at M, in the rerun including shortest path (5.70 against 20.8 ms; in the 2026-12-09 runs ehgraph was lower, 21.2 against 28.2 ms).
  - On arm64, ehgraph had a slightly lower 1-hop median (0.96 against 0.99 ms) and a slightly higher point-read median (0.90 against 0.85 ms), and FalkorDB was faster on shortest path (7.61 against 23.9 ms).
  - FalkorDB's 32-client throughput was about double ehgraph's on amd64 (71,205 against 37,378 ops/s).
  - ehgraph loaded faster (91,709 against 35,295 elements/s) but used far more memory (4,119 against 153 MiB).

### 5.6 Stardog

*Desk research only; not run. The Stardog Free licence key is issued only after sign-up [119][120]. The licence permits use "for the sole purpose of evaluating Stardog", and it prohibits evaluating the software "for the purpose of competing with Stardog" (Sections 1 and 3(b)(iv)) [118]. See Section 2.4.*

- **Data model & query languages.**
  - RDF with SPARQL, plus GraphQL [105].
  - Virtual graphs query external sources in place [106].
  - Inference engine for reasoning [107].
  - Voicebox: natural-language-to-SPARQL and RAG over documents [108].
- **Architecture.**
  - HA cluster of a Coordinator plus Participants, coordinated by Apache ZooKeeper. The minimum is 2 Stardog nodes and 3 ZooKeeper nodes [109].
  - Strongly consistent: every node holds all data, and a commit is acknowledged after all non-failing peers commit [109].
- **Scaling.** "No sharding." Larger clusters are better for reads and worse for writes [109]. Geo replicas sync over HTTPS, every 5 minutes by default [110].
- **Performance (published).** About 1M triples/s loading on NVMe-backed cloud instances, measured on version 7.6 [111]. **Vendor-published, and an older version.**
- **Reliability & HA.**
  - Automatic Coordinator re-election.
  - Incremental backups to disk or S3; S3 requires a special licence [112].
  - Restore requires server shutdown [112].
  - HA and backups are Enterprise only [113].
  - RPO/RTO: not published.
- **Security.**
  - LDAP, Kerberos, OAuth 2.0 JWT [114].
  - RBAC with named-graph and fine-grained (property-based) security [114].
  - LDAP is Enterprise [113].
  - Compliance pages conflict: SOC 2 Type I on the compliance page [115] versus a Type II announcement. **Confirm with the vendor.**
- **Operations.** Open-source Helm chart `kube-stardog-stack` [116]; authenticated Prometheus endpoint [117].
- **Licensing & cost.**
  - The pricing page describes "Stardog Free" as a renewable 1-year licence that excludes HA, backups and LDAP [113].
  - The Stardog Free legal agreement restricts use to **evaluation**, and bars evaluation for the purpose of competing with Stardog [118].
  - The practical free path is a registered Stardog Cloud Free account, capped at 1M edges [119].
  - Enterprise pricing is by quote [113].
- **Managed.** Stardog Cloud, plus AWS and Azure Marketplace listings [119].
- **ehgraph vs Stardog.** They do not overlap: Stardog is an RDF and reasoning platform with data virtualization, and ehgraph is a property-graph topology store. ehgraph is not a candidate for semantic or knowledge-graph use cases.


### 5.7 JanusGraph

- **Data model & query languages.** Property graph using the Apache TinkerPop model, queried with Gremlin [139]. No native Cypher, SQL or GraphQL.
- **Architecture.** JanusGraph is a graph layer over pluggable backends [140][138]:
  - Storage: Apache Cassandra (3.11/4.0/5.0), ScyllaDB, HBase, Google Cloud Bigtable, or BerkeleyDB JE (single-machine; intended for testing).
  - Indexing: Elasticsearch (versions 6.6 to 9.5) or OpenSearch, Solr, or Lucene.
  - It runs embedded in a JVM application or as JanusGraph Server, which is Gremlin Server [146].
  - 1.2.0 (October 2026) moves to TinkerPop 3.8.2, which includes Gremlin behaviour changes [138].
- **Scaling.** Horizontal, inherited from the storage backend [139].
  - Vertices are randomly partitioned by default. Explicit partitioning is not supported [141].
  - Vertex cuts for supernodes are "not production-ready" [141].
  - Theoretical capacity: up to 2^60 edges [152].
- **Performance (published).** The only concrete figures found are from 2017, published by a storage vendor (ScyllaDB). They compare ingestion on ScyllaDB, HBase and Cassandra backends [142].
  - **Vendor-published and outdated; not representative of 1.2.0.**
  - No official project benchmarks.
- **Reliability & HA.**
  - Replication comes from the backend; for Cassandra, a replication factor of 3 with quorum consistency is recommended [143].
  - With eventually consistent backends there is no transactional isolation. Locking is opt-in per element, needs synchronized clocks, and loses guarantees below quorum [144].
  - Recovery [145]:
    - a commit can succeed while its index write fails, leaving indexes stale;
    - failed instances must be removed manually.
  - Backups rely on backend snapshots (e.g. Cassandra snapshots). JanusGraph has no backup tool of its own: the official docs document none and call the storage backend "the authoritative source of the graph" [^vg6-14].
- **Security.**
  - Gremlin Server authentication: HTTP Basic, SASL, HMAC tokens [146].
  - Authorization is a pluggable TinkerPop `Authorizer` that operators must implement themselves. There is no built-in RBAC [147].
  - TLS through Gremlin Server [147].
  - Encryption at rest is delegated to the backend. Audit: JanusGraph has no audit log of its own. Its Gremlin Server offers `enableAuditLog` (authenticated users and evaluated requests) [^vg6-15].
- **Operations.**
  - Official Docker image, now built from `janusgraph-dist/docker` in the main repository (the separate `janusgraph-docker` repository is archived) [^eb-54].
  - No official Helm chart or operator; a community Bitnami chart exists.
  - Metrics go to JMX, Graphite, CSV and similar, with **no native Prometheus** [148].
  - Operating JanusGraph means operating at least two distributed systems: the storage backend and the index backend.
- **Licensing & cost.**
  - Apache 2.0 (code) and CC-BY-4.0 (docs); an LF AI & Data project [149].
  - No enterprise edition. Commercial support comes from third parties only.
- **Ecosystem.**
  - SparkGraphComputer for OLAP on Cassandra or HBase data [150].
  - TinkerPop drivers (GLVs) for Java, Python, .NET, Go and JavaScript [^eb-52], plus the JanusGraph-specific `janusgraph-python` and `janusgraph-dotnet` clients [^eb-53].
  - No vector search.
- **Managed.** None first-party. It can be self-run on managed backends such as Bigtable [151].
- **ehgraph vs JanusGraph.** JanusGraph scales storage almost without limit, but with eventual-consistency trade-offs and heavy operational complexity. ehgraph gives serializable, fsync-acknowledged writes on one node [211][213], with a far simpler operational footprint, but at bounded scale.

**Measured results (JanusGraph 1.2.0 with BerkeleyDB JE; Section 3).**

- **Correctness.** Passed every correctness check on both hosts and at both sizes. The BerkeleyDB backend is single-machine and does not represent a Cassandra or ScyllaDB deployment.
- **Slowest engine on most workloads at M.**
  - Bulk load: 27,925 elements/s (amd64) and 23,764 (arm64).
  - 3-hop: 10.4 ms (amd64) and 19.1 ms (arm64).
  - Shortest path: 2,913 ms p50 and 3,188 ms p99 (amd64), 3,513 ms p50 (arm64).
- **Concurrency.**
  - 32-client throughput on amd64 was 26,102 ops/s at S and 22,769 ops/s at M, with the client using 7.87 cores at M.
  - In the 2026-12-09 runs, with the same image, it fell from 25,501 ops/s at S to 5,629 ops/s at M with the client using only 3.79 cores, a server-side limit that did not recur in the rerun (Section 3.12).
  - On arm64 it reached 13,662 ops/s at M.
- **Writes.** 0.97 ms p50 (amd64). With the BerkeleyDB JE backend used here, JE's default SYNC policy (log flushed on commit) applies [^vg1-16][^vg1-17].
- **PageRank.** 86.2 s at M on amd64. TinkerPop's OLAP computer ran a fixed 50 iterations. Scores passed the accuracy check, but the time is not comparable with other engines.
- **Footprint.** The highest RSS of the seven: 5,528 MiB at M on amd64, of which 5,301 MiB was already resident when idle (heap set to 60% of the limit). Disk was 113 MiB.
- **ehgraph versus JanusGraph (measured):**
  - ehgraph was faster on every read workload's median, on bulk load and on 32-client throughput, on both hosts.
    - amd64 M: 1-hop 0.27 against 0.51 ms; shortest path 20.8 against 2,913 ms.
    - 32-client throughput: 37,378 against 22,769 ops/s.
  - JanusGraph had a lower 3-hop p99 on amd64 (53.1 against 53.6 ms) and faster single writes (0.97 against 1.55 ms); its BerkeleyDB JE backend uses JE's default SYNC policy (log flushed on commit).

### 5.8 ArcadeDB

- **Data model & query languages.** Multi-model [154][155]:
  - **Models:** graph, document, key/value, time-series, vector and geospatial.
  - **Query languages:** SQL, Cypher, Gremlin, GraphQL, the MongoDB query language and Redis commands.
  - **Protocols:** HTTP/JSON, gRPC, Bolt, the PostgreSQL wire protocol, the MongoDB wire protocol (27017) and Redis RESP (6379), plus an MCP server. All are server plugins [^ec-7].
  - The vendor claims a 97.8% openCypher TCK pass rate [156]. **Vendor-published.**
- **Architecture.** Runs embedded in a JVM or as a server. HA is built on Apache Ratis (Raft); the older custom replication protocol has been removed [157].
- **Scaling.**
  - One leader plus replicas. Replicas serve reads and forward writes to the leader [157][158].
  - Every node holds a full copy of the data; sharding is not documented for graph data [158].
  - Nodes can join at runtime.
- **Performance (published).** The vendor publishes results for LDBC Graphalytics (graph500-22) and LSQB on SNB SF1, with reproducible benchmark code [159]. **Vendor-published, not LDBC-audited; some runs on laptops.**
  - No OLTP write benchmarks are published.
  - An independent preprint reports mixed results against another embedded engine [167].
- **Reliability & HA.**
  - Writes require a majority by default [157].
  - Automatic Raft failover; the minority side of a partition goes read-only [157].
  - Read consistency is selectable: eventual, read-your-writes (default) or linearizable [157].
  - The vendor runs a public Jepsen-style test suite but is "not officially Jepsen-certified" [157].
  - Online, non-blocking, scheduled backups with retention policies [160]. Incremental backup and point-in-time restore: **not documented**.
- **Security.**
  - Users and groups per database, with create/read/update/delete permissions per type, plus security, schema and settings administration rights [161].
  - TLS for clients and between nodes [158].
  - Encryption at rest and audit logging: neither is documented (the settings reference has neither) [^vg6-27]. The GitHub issue requesting full encryption at rest was closed as not planned in Jan 2026 [^vg6-33].
  - Advisories: 65 GitHub security advisories were published April–December 2026 (7 critical, including unauthenticated Redis and MongoDB wire access). 26.12.1 states 188 security issues fixed, with all versions up to 26.11.1 affected, so only ≥ 26.12.1 is acceptable [^ec-4][^ec-5].
- **Operations.**
  - Official Helm chart; it deploys a StatefulSet that forms a Raft cluster when `replicaCount` is greater than 1 [162].
  - Prometheus endpoint and OpenTelemetry [163].
  - Roughly monthly releases. 26.12.1 is a **one-way** on-disk upgrade [153].
- **Licensing & cost.**
  - Apache 2.0, with "no separate enterprise edition": HA, vector search and every query language are free [164][166].
  - Optional paid support from USD 299 to 1,499 per server per month [164].
- **Ecosystem.** JVector-based HNSW/DiskANN vector indexes [165]; a built-in graph OLAP engine; drivers for many languages; BI tool integrations [154].
- **Managed.** None. A self-run AWS Marketplace machine image is available [156].
- **ehgraph vs ArcadeDB.** ArcadeDB is the closest open-source peer: Apache 2.0, embeddable, HA included. It is ahead on HA, query breadth, security and tooling. ehgraph's distinguishing points are:
  - a Rust-native embedding (no JVM);
  - an append-only versioned change log with snapshot isolation and serializable Cypher writes [213];
  - first-class MCP tools for agents [219].

**Measured results (ArcadeDB 26.12.1; Section 3).**

- **Correctness.** Passed every correctness check on both hosts and at both sizes.
- **Balanced profile.**
  - Shortest-path median at M of 0.63 ms on amd64, second to Neo4j (0.57 ms), and the lowest of the seven on arm64 (1.44 ms). In the 2026-12-09 runs it was the lowest on both hosts.
  - Fast 3-hop: 1.70 ms (amd64).
  - Sub-millisecond point and 1-hop reads on amd64: 0.31 ms and 0.51 ms.
- **Bulk load.** 83,031 elements/s (amd64) and 82,324 (arm64), about the same on both hosts.
- **Concurrency.** 32-client throughput was 35,109 ops/s (amd64) and 29,861 (arm64). On amd64 the client used 20.7 cores, so the result is probably client-limited.
- **Writes.** 0.50 ms p50 (amd64). By default the WAL is written but not flushed at commit (`txWalFlush` = 0; 2 = fsync) [^vg6-27].
- **Footprint.**
  - The lowest RSS after load: 133 MiB at M on amd64 and 135 MiB on arm64. Disk was 78.3 MiB (amd64).
  - The cgroup memory peak during load reached 6,226 MiB on amd64, so size the container for the load peak, not the steady state.
- **Timeouts** were enforced by the client. The server setting (`command.timeout`, default 0 = no timeout) exists [^vg6-27]. It was applied, but this run did not check that it was enforced. PageRank is available as `CALL algo.pagerank` but was not benchmarked [^ec-8][^ec-16].
- **ehgraph versus ArcadeDB (measured):**
  - ehgraph had lower point and 1-hop medians on both hosts (amd64 M: 0.23 against 0.31 ms and 0.27 against 0.51 ms).
  - ehgraph had slightly higher 32-client throughput (37,378 against 35,109 ops/s amd64; 33,221 against 29,861 arm64).
  - ArcadeDB was much faster on 3-hop (1.70 against 9.10 ms) and shortest path (0.63 against 20.8 ms).
  - ehgraph loaded faster on amd64 (91,709 against 83,031 elements/s), but ArcadeDB was faster on arm64 (82,324 against 45,179).
  - ArcadeDB used a fraction of the memory and disk (133 against 4,119 MiB RSS; 78.3 against 297 MiB disk).

### 5.9 Azure Cosmos DB for Apache Gremlin

*Managed service only. Desk research.*

- **Status.** We found no retirement or deprecation notice. Every Gremlin documentation page carries a banner that steers readers to:
  - Cosmos DB for NoSQL, for high-scale scenarios with a 99.999% SLA;
  - Graph in Microsoft Fabric, for OLAP graphs and for migrating existing Gremlin applications [168].

  Graph in Microsoft Fabric is a separate GQL-based product over OneLake [169]. We read this as active steering away from Gremlin, not formal retirement.
- **Data model & query languages.** Property graph stored as JSON documents, with all properties auto-indexed [168]. It accepts a **subset of Gremlin** [170]:
  - Recommended drivers are TinkerPop 3.4.13; drivers 3.5.x and 3.6.x have known issues.
  - Not supported: bytecode/GLV traversals, lambdas, `match()`, and **transactions**.
  - Traversals run breadth-first rather than depth-first, and only the first `.V()` uses the index.
- **Architecture & scaling.** Request-unit (RU)-based partitioned containers with a mandatory partition key [171]. Edges are stored with their source vertex, so `in()` traversals fan out across partitions [171]. Limits [172][173]:
  - 20 GB per logical partition;
  - 10,000 RU/s per physical partition;
  - `repeat()` capped at 32 iterations;
  - 30 s traversal timeout.
- **Performance (published).** Cosmos DB-wide "single-digit millisecond" claims [174]. No Gremlin-specific figures were found. **Vendor-published.**
- **Reliability & HA.**
  - The pricing page lists SLAs of up to 99.995% (General Purpose) and up to 99.999% (Business Critical) for RU-based APIs [175]. No Gremlin page says that 99.999% applies to Gremlin. Instead, the Gremlin docs point readers who need a 99.999% SLA to Cosmos DB for NoSQL [^vg6-20].
  - Multi-region writes through regional endpoints [176]. Strong consistency is not available with multi-region writes [184].
  - Microsoft's reliability guide gives region-outage RPO and failover behaviour [177], but it is written for the NoSQL API. The guide never mentions Gremlin, and no Gremlin-specific distribution page exists, so applying its RPO to Gremlin is an inference [^vg6-21]. Continuous backup with point-in-time restore does support Gremlin [^vg6-26].
  - Continuous backup with point-in-time restore (7/30/35-day tiers) is supported for Gremlin [178].
- **Security.**
  - Account-key authentication [183]. Entra ID data-plane RBAC for Gremlin: not supported. Microsoft's FAQ says only the NoSQL API supports data-plane RBAC [179][^vg6-22].
  - Private endpoints, TLS 1.3, customer-managed keys [179].
  - Diagnostic logs can include full query text [180].
  - FedRAMP High in Azure commercial [181].
- **Operations.** Fully managed; no engine-version lifecycle is exposed to users.
- **Licensing & cost.** Pricing is made up of [175]:
  - provisioned RU/s (manual or autoscale), or serverless RUs;
  - per-GB storage per region;
  - multi-region and availability-zone multipliers;
  - optional reserved-capacity discounts.
- **Lock-in.** Portability is limited by the dated Gremlin dialect, the lack of transactions and the mandatory partition-key design [170][171]. The current emulator documentation does not confirm a Gremlin endpoint [182].
- **ehgraph vs Cosmos DB Gremlin.** ehgraph has none of Cosmos DB's global distribution. For bounded topology graphs it offers multi-statement serializable transactions [213] (Cosmos DB Gremlin has none [170]), openCypher rather than a constrained Gremlin dialect [212], and self-hosting. Its variable-length paths are capped at 16 hops [212], versus 32 `repeat()` iterations on Cosmos DB [173].

### 5.10 Amazon Neptune (Database and Analytics)

*Managed service only. Desk research.*

- **Data model & query languages.**
  - **Neptune Database:** property graph (Gremlin and openCypher over the same data) and RDF (SPARQL 1.1) [185]. Engine 1.5.0.x moves to TinkerPop 3.8, including Gremlin semantic changes [186].
  - Gremlin differences from TinkerPop include string IDs only, no lambdas and no meta-properties [187].
  - **Neptune Analytics:** in-memory, openCypher, built-in algorithms and vector search [188]. The vector index must be defined when the graph is created [207].
- **Architecture & scaling.** One writer plus up to 15 read replicas on a shared, multi-AZ storage volume of up to 128 TiB [185][190].
  - Neptune Serverless scales in Neptune Capacity Units (NCUs) [189].
  - Global Database adds up to 5 read-only secondary regions [191].
  - There is no write sharding; write capacity is bounded by the largest instance.
- **Performance (published).** "100k+ queries per second", replica lag "often down to single-digit milliseconds", and cross-region replication under 1 second [192]. **Vendor-published.**
- **Reliability & HA.**
  - SLA: 99.99% for Multi-AZ, 99.5% for a single instance [193].
  - Failover to a replica is "typically less than 120 seconds, and often less than 60 seconds". Without a replica, recreation is typically under 10 minutes [194].
  - Continuous backups with point-in-time restore over 1–35 days; manual snapshots [195].
  - Global Database [196]:
    - RTO "in the order of minutes";
    - RPO "typically a number of seconds" for an unplanned detach-and-promote;
    - effectively zero RPO for managed planned failover.
- **Security.**
  - IAM authentication with SigV4 signing [197].
  - IAM data actions (read, write, delete via query), but no per-label authorization [198].
  - KMS encryption at rest; VPC-only access; TLS 1.2 or higher [185][190].
  - Audit logs record the IAM caller and the query [199].
  - In scope for SOC 1/2/3 [200], PCI DSS [208] and FedRAMP Moderate/High [202]; HIPAA-eligible [201].
- **Operations.** Fully managed; CloudWatch metrics.
  - Minor versions are supported at least 6 months and major versions at least 12 months, with forced upgrades after end of life [186].
- **Licensing & cost.** Pricing structure [203]:
  - instance-hours, storage and I/O (Standard), or no I/O charges (I/O-Optimized);
  - NCU-hours for Serverless;
  - memory-optimized NCU-hours for Analytics.
- **Ecosystem.**
  - S3 bulk loader.
  - Neptune ML (graph neural networks) [204].
  - Graph Explorer (Apache 2.0) [206].
  - Amazon Bedrock Knowledge Bases GraphRAG on Neptune Analytics, generally available since 2025 [205].
- **Lock-in.** Query languages are open standards (Gremlin, openCypher, SPARQL). Lock-in comes from IAM/SigV4, the loader format, `neptune.algo` procedures and the lack of a local build.
- **ehgraph vs Neptune.** Neptune is the low-operations choice for organisations already on AWS, with mature HA and compliance. ehgraph is self-hosted and single-node, with no compliance attestations. It is relevant only where an embedded or in-cluster topology store is preferred to a cloud dependency.

### 5.11 GraphDB (Graphwise, formerly Ontotext)

*Desk research only; not run or published. Article 15.3 of the GraphDB Free licence forbids publishing evaluation results without the licensor's written permission [229]. See Section 2.4.*

- **Data model & query languages.** RDF 1.1, SPARQL 1.1, RDF-star/SPARQL-star [123].
  - Reasoning: RDFS, OWL 2 RL/QL and custom rulesets [123].
  - GraphQL generated from OWL/SHACL. GraphQL RBAC and federation need an extra licence [136].
  - GraphDB 12 was announced on 2 December 2026 with RDF 1.2 and SPARQL 1.2. Its documentation was not published at the time of writing [122].
- **Architecture.**
  - Single node (Free).
  - Raft cluster with leader, followers and restricted nodes (Enterprise) [124]:
    - writes need a majority;
    - a lone surviving node goes read-only;
    - an external proxy routes clients to the leader.
  - Multi-region: one writable primary cluster plus asynchronous read-only secondary clusters. No failover procedure is documented [125].
- **Scaling.** Replication, not sharding [124]. Query throughput that "scales with cluster nodes" is Enterprise only. The Free edition is limited to a single core / two concurrent queries [123][130].
- **Performance (published).** LDBC Semantic Publishing Benchmark and BSBM figures, measured on GraphDB 10.4 [126]:
  - SPB-256 load: 206 minutes on 16 cores (Enterprise);
  - BSBM 100M Explore: 217,509 query mixes per hour at 4 threads.

  **Vendor-published, measured on an older version, not LDBC-audited.**
- **Reliability & HA.**
  - Online backup and restore through a REST API to S3, Azure Blob or GCS [127].
  - Cluster backups do not block writes when there are more than 2 nodes [127].
  - On a single node, a full backup rejects writes during the backup [127].
  - Incremental backup and point-in-time restore: not documented. RPO/RTO: not published.
- **Security.**
  - Basic, token, OpenID and Kerberos authentication; local, LDAP and OAuth user stores [128].
  - Security audit trail [128].
  - Statement-level fine-grained access control is **Enterprise** [129].
  - Per-repository AES-256-GCM encryption at rest, chosen when the repository is created; TLS between clients and nodes [131].
  - The vendor claims ISO/IEC 27001:2022 and SOC 2 Type II [132]. The trust center lists ISO/IEC 27001:2022 and SOC 2 Type 2 (report under NDA) but does not state the scope or name GraphDB or a managed GraphDB service [^vg6-17]. Scope is not publicly stated.
- **Operations.**
  - Official Helm chart [133].
  - Unified Prometheus endpoint since 11.5 [121].
  - Upgrades proceed one minor version at a time for backups; major versions cannot be skipped [127].
- **Licensing & cost.**
  - Editions are Free and Enterprise. Standard has been discontinued [130].
  - Free [130]:
    - maximum 5 repositories;
    - two concurrent queries;
    - a vendor-issued licence is required (since 11.0), including when upgrading between minor versions;
    - evaluation results may not be published without the licensor's written permission (Article 15.3) [229].
  - Enterprise only [130][134]:
    - cluster and failover;
    - Elasticsearch, OpenSearch and Kafka connectors;
    - LDAP, Kerberos and OpenID authentication;
    - fine-grained access control.
  - Enterprise is priced per core, from 12 cores, by quote [123].
- **Ecosystem.** Lucene connector in all editions [134]; "Talk to Your Graph" LLM integration (experimental) [135]; MCP support [121].
- **Managed.** A 12-core Enterprise cluster sold as SaaS through the AWS and Azure marketplaces [123].
- **ehgraph vs GraphDB.** No overlap. GraphDB is a standards-based RDF and reasoning store; ehgraph is not an RDF or semantic platform.

*Measured results: none. GraphDB Free was not run, and no results are published (Section 2.4).*

### 5.12 ehgraph (Event Horizon Graph)

*Facts in this section come only from the project repository and wiki [209]–[219].*

- **Positioning.** A "topology database": one instance per purpose, run as a standalone server or embedded in-process [210]. It was built for the NoETL ecosystem; its first intended users are cluster and network topology [209]. Its design point is graphs that fit on one node, up to about 10^6 elements [216].
- **Data model & query languages.**
  - Labeled property graph with **exactly one label per node**, directed typed edges, and caller-chosen string IDs [212].
  - Deletes are soft deactivations; history and versions are kept [212].
  - Query language: a practical subset of openCypher. GQL is "aligned, not claimed" [212].
  - **Supported:**
    - `MATCH` / `OPTIONAL MATCH`;
    - variable-length paths capped at 16 hops;
    - `shortestPath` / `allShortestPaths`;
    - `WITH`, `UNWIND`, aggregation, `UNION`;
    - `CREATE` / `MERGE` / `SET` / `DELETE`.
  - **Not supported:**
    - `CALL` procedures and subqueries;
    - multiple labels per node, or unlabeled nodes;
    - schema DDL;
    - temporal and spatial types;
    - regex matching [212].
  - The project's own openCypher TCK run (TCK 2024.3) passes 58.8% of all scenarios and 84.1% of in-model scenarios [212]. **Project-published.**
- **APIs.**
  - MCP over JSON-RPC.
  - HTTP tool endpoints and `POST /v1/cypher`.
  - A Neo4j Query API v2-shaped endpoint.
  - An optional Bolt 5.0/4.4 listener, off by default, with no routing and no TLS [212][219].
- **Architecture.**
  - Custom storage: an append-only, CRC-checked change log per namespace. Sealed parts are immutable; snapshots are in Arrow IPC format. "The log is the authority" [211][219].
  - The materialized graph of every namespace is always resident in memory [214].
  - One process holds an exclusive lock on its data directory [211].
  - Embedded mode (`EhGraph::open_embedded`) offers the same guarantees inside a host process [218].
- **Transactions.**
  - Writes are acknowledged only after fsync [211].
  - Cypher writes commit atomically as one graph version and are serializable [212].
  - Multi-statement transactions use snapshot reads with optimistic "first committer wins" commits [213]. Conflicts are detected per element, label and adjacency, not per property [213].
- **Scaling.** "Each instance is a single primary in this release… Read replicas are planned and not built. Sharding is deferred" [210].
  - The server refuses to start with `role` set to `replica` or `standby` [211].
  - The recommended way to scale out is more instances (per domain or per purpose), not splitting a namespace [216].
  - Memory sizing (project measurement): about 1,660 bytes per element for its reference graph shape [214].
- **Reliability & HA.**
  - There is no HA or failover today. Kubernetes uses a StatefulSet with `replicas: 1` on a ReadWriteOnce volume [211][214].
  - Backups ship sealed log parts, snapshots and a manifest to a filesystem prefix or Google Cloud Storage [214][217]. S3 is not mentioned.
  - Restore is offline, onto an empty volume [214].
  - Stated targets [214]:
    - RPO bounded by `backup_interval_s + seal_max_age_s` (60 s with the example configuration);
    - RTO target of 15 minutes, which "has not been measured against a real bucket yet".
  - Some wiki pages are out of date relative to others on backup targets. The Operations and Backups pages are the current ones [210][214][217].
- **Security.**
  - Static bearer tokens in configuration, each granting read or write on specific namespaces [214].
  - **No TLS** on the HTTP or Bolt listeners; the project recommends loopback, or a TLS proxy in front [212].
  - No RBAC beyond namespace grants. No SSO, audit log or encryption at rest is documented.
- **Operations.**
  - Docker image running as a non-root user [209].
  - Plain Kubernetes manifests (StatefulSet, config, restore Job), with no Helm chart [209].
  - Lifecycle is managed through NoETL playbooks [214].
  - `/healthz` and Prometheus `/metrics` endpoints, plus three backup alert rules [214].
  - Files carry a format marker. Rolling back past a format change makes the store refuse to open [218].
- **Performance (published).**
  - The wiki publishes the project's own in-process microbenchmarks: one laptop, synthetic 100k–300k element graphs, with extrapolated 10^6 targets [215].
  - They bypass the network and are explicitly not yet SLOs, so they are **not comparable** with client-server results and are not quoted here.
- **Findings from our measured runs (qualitative).**
  - **Bolt latency.** In the 2026-12-09 build (`e709836`), the Bolt listener added about 40 ms to every request, because it did not set TCP_NODELAY and sent replies in several writes (noetl/ehgraph#33 [235]). PR #35 fixed it on 2026-12-10 [^ed-16][^r6-1]. The revision 6 rerun on `e53f879` measured the fix: at size S, Bolt point-read p50 fell from 41.1 ms to 0.12 ms on amd64 and from 41.9 ms to 0.60 ms on arm64 (Section 3.9). Bolt results are still reported separately from the HTTP tools/Cypher endpoint. No release contains the fix yet [^ed-8].
  - **Cypher writes.** In the 2026-12-09 build, single Cypher writes were much slower than `graph.upsert` (250 ms p50 over Bolt at size S on amd64). Issue #36 traced slow Cypher writes to a rebuild of the whole head view on every write; PR #37 advances the cached head view incrementally, and PR #41 adds background compaction and coalesced rebuilds [^r6-7][^r6-3][^r6-6]. On `e53f879`, single Cypher writes over Bolt at size S took 1.55 ms p50 on amd64 and 12.9 ms on arm64, about as fast as `graph.upsert` on amd64 and faster on arm64 (1.54 and 16.4 ms).
  - **Bolt at size M.** On `e53f879` the Bolt run at size M was OOM-killed on both hosts during the single-write workload, under the 8 GiB container limit, after 590 (amd64) and 406 (arm64) of 1,000 writes; the HTTP run of the same build and size survived (Section 3.9). Cypher-write behaviour at M is therefore not established, and bulk or CDC-style ingestion at that size should use the tool endpoint until it is.
  - **Durability.** ehgraph acknowledges a write only after fsync [211]; Neo4j also makes every commit durable by default (Section 3.3). Engines that do not sync every write by default (Memgraph, FalkorDB, NebulaGraph, ArcadeDB) are therefore not like-for-like on write latency.
- **Licensing.** Apache 2.0 (`LICENSE`; `license = "Apache-2.0"` in the workspace `Cargo.toml`) [209]. Not published to crates.io.
- **Maturity.** Version 0.1.0, "MVP server" [209]. The specification is marked Draft. Defaults are described as provisional [218]. There is no production deployment.

**Honest assessment.**

ehgraph is a credible choice where all of the following hold:

- the graph is bounded (around 10^6 elements) and topology-shaped;
- embedding in a Rust or NoETL host is valuable;
- versioned history and snapshot or time-travel reads matter;
- an Apache 2.0 licence with no feature gating is required.

It is **not** ready to be the organisation's primary graph platform. It lacks:

- HA and replication;
- TLS and enterprise authentication (SSO, RBAC, audit);
- procedures and an algorithm library;
- secondary property indexes, which are planned [216];
- a production track record.

The two performance defects found in the 2026-12-09 runs, the Bolt latency issue [235] and slow single Cypher writes, are fixed on `main` (PR #35; PRs #37 and #41), and the revision 6 rerun measured both fixes at size S [^r6-1][^r6-3][^r6-6]. Neither is in a release yet [^ed-8]. The rerun found a new issue instead: at size M, the Bolt run was OOM-killed under the 8 GiB container limit during single Cypher writes on both hosts, while the HTTP run survived (Section 3.9).

**Measured results (ehgraph 0.1.0, image `ghcr.io/noetl/ehgraph:e53f879`, HTTP tools / Cypher endpoint; revision 6 rerun; Section 3).**

- **Correctness.** Passed every correctness check on both hosts and at both sizes.
- **Where it is competitive:**
  - **Point and 1-hop reads.** Medians at M were 0.23 ms and 0.27 ms on amd64, third of seven behind FalkorDB and Memgraph. On arm64 they were 0.90 ms and 0.96 ms: third for point reads (behind Memgraph and FalkorDB) and second for 1-hop (behind Memgraph).
  - **Throughput under concurrency.** At M, 32-client 1-hop throughput was 37,378 ops/s on amd64 (third, behind FalkorDB and Neo4j) and 33,221 ops/s on arm64 (third). The client used 21.8 cores on amd64, the most of any engine, so this result is probably client-limited.
  - **Bulk load.** 91,709 elements/s on amd64 (second, behind NebulaGraph) and 45,179 on arm64 (fourth).
- **Where it is behind:**
  - **3-hop.** Medians at M were 9.10 ms on amd64 (sixth of seven) and 12.6 ms on arm64 (fifth). Its 3-hop p99 on amd64 was the highest of the seven (53.6 ms).
  - **Shortest path.** The median rose from 1.53 ms at S to 20.8 ms at M on amd64 (p99 164 ms). That is well behind Neo4j (0.57 ms), ArcadeDB (0.63 ms), NebulaGraph (2.58 ms) and, in the rerun, FalkorDB (5.70 ms), though ahead of Memgraph (96.6 ms) and JanusGraph (2,913 ms).
  - **Single writes.** The slowest of the seven at M: 1.55 ms p50 on amd64 and 12.0 ms on arm64, through `graph.upsert` with an fsync per write. Neo4j and JanusGraph also make every commit durable; Neo4j took 0.80 ms and 4.77 ms, and JanusGraph took 0.97 ms and 7.98 ms. Single Cypher writes over Bolt at S took 1.55 ms p50 on amd64, against 250 ms on the 2026-12-09 build (Section 3.9).
  - **Memory.** RSS after load grew from 413 MiB at S to 4,119 MiB at M, and reached 7,137 MiB after the M benchmark on amd64, close to the 8 GiB limit. This is the highest data-driven memory use in the test: Memgraph held 800 MiB and FalkorDB 153 MiB for the same graph. Disk at M was 297 MiB. Under the same limit, the Bolt run at M was OOM-killed during single Cypher writes (Section 3.9).
- **Bolt.** Measured separately on `e53f879`, which includes the fix for noetl/ehgraph#33 [235][^r6-1]. At size S, point, 1-hop and 2-hop medians were 0.12–0.37 ms on amd64, against 41–60 ms medians for every read on the 2026-12-09 build; the shortest-path workload was still incomplete (8 errors per host). At size M the run was OOM-killed on both hosts (Section 3.9).
- **Timeouts.** ehgraph has no server-side per-query timeout; the client enforced it.

**ehgraph's measured position against each engine (size M; details in each profile):**

| Compared with | ehgraph ahead on | ehgraph behind on |
|---|---|---|
| Neo4j CE | point and 1-hop medians; bulk load; 32-client throughput on arm64 (similar on amd64) | 3-hop; shortest path; single writes (both make every commit durable) |
| Memgraph | shortest-path median | point, 1-hop, 2-hop and 3-hop medians; memory; 32-client throughput on arm64 |
| FalkorDB | bulk load; 1-hop median on arm64 | every read median on amd64 (in the rerun including shortest path); point, 2-hop, 3-hop and shortest path on arm64; 32-client throughput; memory |
| ArcadeDB | point and 1-hop medians; 32-client throughput; load on amd64 | 3-hop; shortest path; load on arm64; memory and disk |
| NebulaGraph | point and 1-hop medians; 32-client throughput; 3-hop on arm64 | bulk load; 3-hop on amd64; shortest path; memory |
| JanusGraph | every read median; bulk load; 32-client throughput | single writes; 3-hop p99 on amd64 |

Write comparisons with Neo4j and JanusGraph share per-commit durability; the other engines do not sync every write by default (Section 3.3).

### 5.13 Google Cloud Spanner Graph (managed and Spanner Omni)

*Desk research only; not deployed or benchmarked. Added in revision 5. "Managed" means Spanner on Google Cloud; "Omni" means Spanner Omni, the self-managed version of the same engine [^sb-7].*

- **Data model & query languages.**
  - Property graph defined over existing tables (and SQL views) with `CREATE PROPERTY GRAPH` DDL, without data migration [^sb-9][^sb-8]. Schemaless designs use generic tables with JSON property columns [^sb-8].
  - Query language: GQL, "an extension of GoogleSQL that implements the ISO GQL standard", with "Full interoperability between GQL and SQL" [^sb-8][^sa-31]. The schema overview says Spanner Graph "uses SQL/PGQ (Property Graph Queries)" [^sa-32]; `GRAPH_TABLE` support was not checked.
  - Paths: quantified path patterns, path modes WALK, ACYCLIC and TRAIL, `ANY SHORTEST` [^sb-10].
  - openCypher is not supported; Google publishes a mapping reference "for openCypher users" [^sb-8].
  - "Spanner Graph isn't available in the PostgreSQL dialect" [^sb-2].
  - Vector search (KNN/ANN) and full-text `SEARCH()` combine with graph queries on both managed and Omni [^sb-8].
  - The graph documentation "appl[ies] to Spanner Omni in the same way" [^sb-8].
- **Architecture.**
  - Distributed engine with Paxos replication [^sb-3][^sb-6]. TrueTime provides external consistency under serializable isolation; commit wait "typically takes a few milliseconds" [^sa-34].
  - Managed TrueTime uses atomic clocks and GPS receivers. Omni uses a software-defined TrueTime API [^sb-7].
  - **Omni deployment targets:** on-premises (RHEL 9, Ubuntu 22, x86-64), Google Cloud (GKE, Compute Engine), AWS (EKS, EC2), Azure (AKS, VMs; added 2026-12-02), and macOS on Apple Silicon for development only [^sb-6][^sb-11][^sa-4]. Packaging: VMs, Linux containers, Kubernetes via Helm chart; no operator is documented [^sa-1].
  - Omni topologies: single server (development, downtime on upgrade), single-zone (≥3 servers), multi-zone (≥3 zones, 3 servers per zone recommended), multi-cluster [^sa-1].
- **Scaling.**
  - Managed: automatic splitting by size and load [^sa-33]. Capacity in nodes or processing units (minimum 100 PU; 1 node = 1,000 PU). Storage is 10 TiB per node; no single maximum database size is published [^sa-36][^sa-37].
  - Managed autoscaler (Enterprise or Enterprise Plus): maximum up to 10× the minimum, CPU target 10–90% [^sa-38].
  - Graph limits: 250 property graphs per database, 100 joins per graph query, quantified path depth 100 [^sa-37].
  - Omni: sized per vCPU (4 GB RAM and 500 GB storage per vCPU; local disks not supported) [^sa-4]. Geo-partitioning and tiered storage are not available on Omni [^sa-7].
- **R/W performance (desk only; not benchmarked here).**
  - No Spanner Graph traversal or write benchmark was found in the sources reviewed, and we ran none.
  - Graph algorithms (managed, Preview): "scale up to tens of billions of edges with runtimes from minutes to tens of minutes" [^sb-4]. **Vendor-published.**
  - Commit wait "typically takes a few milliseconds" [^sa-34]. **Vendor-published.**
- **Reliability, HA & SLA.**
  - Managed regional: 3 read-write replicas in 3 zones, 99.99% [^sa-35].
  - Managed dual-region (Enterprise Plus): 6 replicas, 99.999%, zero RPO, in six named geographies [^sa-35]. Multi-region (Enterprise Plus): "Up to 99.999% availability SLA" [^sa-35][^sb-1]. The SLA page itself could not be read, so credit tiers were not verified.
  - Managed backups: retention up to 1 year, incremental backups (Enterprise and Enterprise Plus), cross-region and cross-project copies [^sa-39]. PITR up to 7 days [^sa-40].
  - Omni: "Spanner Omni doesn't have an SLA. Availability depends on your infrastructure and configuration" [^sa-7]. PITR up to 30 days; no incremental backups [^sa-7]. Backups go to external storage including Azure Blob; other targets were not verified [^sb-11].
- **Security.**
  - **Managed:** IAM at project, instance and database level, with separate backup IAM policies [^sa-16]. Fine-grained access control combines IAM with SQL roles (up to 100 roles per database) [^sa-17]. **The FGAC privilege matrix has no property-graph entry, and how graph queries interact with FGAC is not documented** [^sa-18].
  - Encryption at rest by default; CMEK via Cloud KMS, including Cloud EKM, chosen at database creation [^sa-19]. TLS managed and enforced by Google [^sb-7].
  - Audit logs: Admin Activity and Data Access (`ExecuteSql`, `Read`, `Commit`) [^sa-21]. VPC Service Controls listed as supported (from a summarised page) [^sa-22].
  - Compliance: on the HIPAA-covered services list [^sa-24]. ISO/SOC/PCI rows for Spanner and FedRAMP status were not extracted [^sa-25].
  - Post-quantum: hybrid `X25519MLKEM768` key exchange on `*.googleapis.com` per a Google Cloud blog post; no start date and no Spanner-specific statement [^sa-26].
  - **Omni:** TLS 1.3 client-server and mTLS server-server must be configured; included in the Developer edition [^sa-7][^sa-2]. Password (OPAQUE) or client-certificate auth [^sa-29]. Internal IAM-like roles, separate from Google Cloud IAM, with no custom roles [^sa-29]. Default `admin`/`admin` user [^sa-29]. "Built-in encryption at rest isn't provided"; disk or filesystem encryption is needed [^sa-7].
- **Operations.**
  - Managed: "Google Cloud fully manages the service… deployment, patching, backups, and maintenance", with updates applied without downtime [^sb-7]. Cloud Monitoring, including a Spanner Graph feature-usage metric [^sb-1]. Edition changes take "approximately 10 minutes" with no downtime; downgrading from Enterprise requires deleting all property graph schemas [^sb-1].
  - Omni: the operator installs, patches, backs up and maintains. Upgrades are manual, with no downtime for scale-out deployments [^sb-7][^sb-6]. `2026.r3-beta` was a mandatory upgrade step [^sa-2]; `2026.r4-lts.3` changed trace export to TLS only (breaking) [^sb-11]. OpenTelemetry traces, metrics and health-check endpoints; a Prometheus format was not verified [^sb-11]. Commercial licences require a monthly usage report "by the 5th of the following month" [^sa-6].
  - Omni release history: Preview 2026-04-22, GA 2026-09-30 with LTS `2026.r4-lts`; no formal release cadence documented [^sa-2].
- **Licensing & cost.**
  - **Managed:** Spanner Graph requires Enterprise or Enterprise Plus [^sb-2]. List prices per node-hour, all replicas included (us-central1): Enterprise $1.23, Enterprise Plus $1.71; multi-region nam3 Enterprise Plus $2.964 [^sb-3]. Committed-use discounts: 20% (1 year), 40% (3 years) [^sb-1]. SSD storage $0.30/GiB-month regional [^sb-3]. Graph algorithms are billed separately in Data Boost serverless processing units [^sb-4].
  - **Omni:** Developer edition at no charge for non-production. A single server with ≤4 vCPUs does not expire; larger deployments disable writes after 90 days unless a free perpetual key is installed, which removes backup and restore [^sa-5]. Commercial edition (required for production): annual per-vCPU subscription, or a 90-day quarterly proof-of-concept licence; **no price list is published** ("contact Google") [^sa-5][^sb-5]. Infrastructure is paid separately [^sb-7].
  - Benchmark terms: Service Specific Terms §7 lets the account holder run benchmarks, and publish them only if the disclosure includes everything needed to replicate the tests and Google may benchmark the publisher's own public products in return [^sa-10]. Whether §7 applies to Omni, which the terms define as "Software" rather than "Services", is not documented; no Omni licence page was found [^sa-10][^sa-5].
- **Ecosystem.**
  - Spanner Studio graph visualisation; open-source Spanner Graph notebook (also for Omni); third-party gdotv, Graphistry, Kineviz GraphXR and Linkurious [^sb-16][^sb-17].
  - GraphRAG via LangChain graph store and Graph QA [^sb-9][^sb-12].
  - Managed: BigQuery federation, Data Boost and reverse ETL [^sb-1]. None of these, nor Gemini Enterprise Agent Platform integration or ML functions, are available on Omni [^sa-7].
  - Clients: Java, Go, Python, C#, Ruby, PHP, C++ and Node.js on managed; Java, Go and Python only on Omni [^sb-13][^sa-7].
- **Lock-in.** GQL is an ISO standard and graphs sit on ordinary relational tables. Lock-in comes from the GoogleSQL dialect, the Spanner client APIs (gRPC/REST, no openCypher or Bolt), IAM, and managed-only features (graph algorithms, BigQuery integration). Omni reduces hosting lock-in (four environments) but not engine or vendor lock-in, and Commercial terms are by contract [^sa-5].
- **ehgraph vs Spanner Graph.** Spanner Graph is a horizontally scaled, strongly consistent graph layer over a distributed relational database, with a managed option on Google Cloud (up to 99.999%) and a self-managed option for on-premises, AWS and Azure. Its graph algorithms are Preview and managed-only. ehgraph is single-node, Apache-2.0, embeddable and has no HA, aimed at graphs of about 10^6 elements. Spanner Graph is relevant where graph and relational data must share one transactional store at large scale. ehgraph is relevant where a small, rebuildable topology store without a cloud or commercial dependency is preferred.

[^sa-31]: Spanner Graph overview — https://docs.cloud.google.com/spanner/docs/graph/overview — accessed 2026-12-11
[^sa-32]: Spanner Graph schema overview — https://docs.cloud.google.com/spanner/docs/graph/schema-overview — accessed 2026-12-11
[^sb-17]: Explore graph data with the Spanner Graph notebook (Spanner Omni) — https://docs.cloud.google.com/spanner-omni/graph-notebook — accessed 2026-12-11

---

## 6. Commentary on the initial shortlist ranking

The ranking's methodology was not shared, and we make no assumptions about how its scores were derived. The full weighted scoring rubric is in §1.2, and the side-by-side final ranking is in §6.2 below. This section only tests the *order* against the documentary evidence gathered above, and lists factors that any single-score ranking can obscure.

### 6.1 Where the evidence supports or challenges the order

| Rank | Product | Supports the placement | Challenges the placement |
|---|---|---|---|
| 1 | TigerGraph | The only candidate with LDBC-audited results, which cover SNB BI up to SF10000 [8]. Native MPP with horizontal scaling, cross-region replication, row-level policies and point-in-time restore [3][11][13][14][15]. | Every one of those capabilities is Enterprise. Community is capped at 300 GB, forbids benchmarking, and its single-server terms are contradictory across pages [3][10]. No built-in encryption at rest [16]. Savanna is AWS-only [20]. |
| 2 | NebulaGraph | Distributed, Raft-replicated, shared-nothing design aimed at very large graphs [31][32]. Apache 2.0 core [42]. | The open-source core has had no release since 3.8.0 (2024) [25]. GQL, vectors and fine-grained security are in closed Enterprise 5.x [29][30]. No audited benchmarks [8][24]. Community backup has significant restrictions [35]. |
| 3 | Neo4j | Most mature ecosystem: GDS, GraphRAG package, Kafka/CDC, Helm charts, documented GQL conformance, rolling upgrades [47][61][63][64][66][67]. Three-cloud managed service with compliance attestations [55][60]. | HA, RBAC, online backup, metrics and audit logs are Enterprise [50][53][57][58][62]. Write scale-out (Infinigraph) needs a separate subscription [52]. |
| 4 | Memgraph | High in-memory performance claims (vendor-published) [76]. Replication in Community [74]. Strong AI/GraphRAG focus [72]. | BSL 1.1 licence [85]. Automatic failover, RBAC and metrics are Enterprise [75]. No sharding. The on-disk mode is experimental [73]. |
| 5 | FalkorDB | Low-latency, matrix-based engine; GraphRAG SDK; multi-tenant scale-out [90][93][103]. | A single graph cannot be sharded [93]. Vendor benchmarks disagree with each other [94][95]. SSPL/AGPL licensing [102]. Limited native security [97]. |
| 6 | Stardog | RDF, reasoning and virtual graphs; strongly consistent HA; geo replicas [106][107][109][110]. | No sharding [109]. HA, backup and LDAP are Enterprise [113]. The free licence is evaluation-only or registration-gated [118][119]. |
| 7 | JanusGraph | Truly open (Apache 2.0); effectively unbounded storage scale via Cassandra, ScyllaDB or HBase [140][149][152]. | Eventual consistency and opt-in locking [144]. Stale-index failure mode [145]. No built-in RBAC [147]. No Prometheus [148]. Two distributed systems to operate. Slow release cadence (1.1.0 in November 2024, then 1.2.0 in October 2026) [137]. |
| 8 | ArcadeDB | Free Raft HA, multi-model and multi-protocol, active monthly releases, Apache 2.0 [153][157][164]. | Full replication only, with no sharding [158]. Benchmarks are vendor-published [159]. No encryption at rest or audit logging found in the ArcadeDB docs [^vg1-26]. Smaller ecosystem. |
| 9 | Cosmos DB Gremlin | Global distribution, multi-region writes, continuous backup, Azure compliance [176][178][181]. | Documentation steers new and migrating Gremlin workloads elsewhere [168]. Gremlin subset with no transactions [170]. Hard query limits [173]. Graph-unfriendly partition model [171]. |
| 10 | Amazon Neptune | 99.99% Multi-AZ SLA, documented failover times, Global Database with stated RPO/RTO, broad compliance, three query languages, Analytics with GraphRAG [185][193][194][196][200][205]. | Single writer per cluster; AWS-only; no local build; IAM-only authentication [190][197]. |
| 11 | GraphDB | Standards-based RDF with reasoning, encryption at rest, statement-level access control, audit trail [123][128][129][131]. | Cluster, fine-grained access control and enterprise authentication are Enterprise-only. The Free edition is restricted and needs a vendor-issued licence [130]. Its licence forbids publishing evaluation results without written permission [229], so it cannot be independently benchmarked in public. |

**Overall reading:**

- The evidence broadly supports TigerGraph at or near the top **for large-scale analytical traversal**.
- It is weaker support for NebulaGraph at #2 *as a self-hosted open-source choice*, given the stagnant open-source line.
- Neptune at #10 is arguably understated for an AWS-hosted organisation. It publishes more operational guarantees (SLA, failover times, RPO/RTO) than most self-hosted products.
- Cosmos DB Gremlin's position should be read alongside Microsoft's own steering banner.

### 6.2 Final weighted ranking vs. initial shortlist ranking

The final score is the §1.2 weighted total (weights are a proposed baseline). The initial shortlist scores ("v2" / "now") come from §2.1; their method was not shared, so the two sets of numbers use different scales and should not be compared as values, only by order. Spanner Graph and ehgraph were not in the initial shortlist. Stardog and GraphDB are RDF/semantic stores outside the property-graph baseline and were not scored (§1.2).

| Final rank | Product (scored edition) | Final score (§1.2) | Initial shortlist rank / score ("v2" / "now") | Key reason for shift or placement |
|---|---|---:|---|---|
| 1 | Google Cloud Spanner Graph (managed, Enterprise / Enterprise Plus; desk only) | 78 | Not in initial shortlist (added in revision 5) | Managed HA up to 99.999%, automatic write scale-out and published prices; performance capped at 2 because it was not measured (§1.2) |
| 2 | Amazon Neptune (managed) | 72 | #10 — 47 / 47 | Rises: 99.99% Multi-AZ SLA, Global Database with stated RPO/RTO, managed operations; held back by a single writer and AWS-only hosting (§1.2, §6.1) |
| 3 | Neo4j Enterprise / Aura | 71 | #3 — 59 / 61 | Stays near the top: measured traversal speed, best ecosystem score; TCO score low (EE by quote) (§1.2) |
| 4 (tie) | NebulaGraph (Enterprise; OSS core) | 62 | #2 — 73 / 75 | Falls: open-source core stalled since 3.8.0, DR not evidenced, security partly low confidence (§1.2, §6.1) |
| 4 (tie) | ArcadeDB (Apache-2.0) | 62 | #8 — 45 / 50 | Rises: Apache-2.0 with no enterprise edition, free Raft HA, fast measured shortest path; no sharding, security gaps (§1.2, §6.1) |
| 6 | TigerGraph Enterprise (desk only) | 60 | #1 — 78 / 78 | Falls: licence and benchmark restrictions carry weight here (Lic 1), performance not measured by us (capped at 2) (§1.2) |
| 7 | Memgraph Enterprise | 58 | #4 — 56 / 61 | Slips: BSL licence, in-memory with no sharding; strong security and measured latency (§1.2) |
| 8 | JanusGraph (Apache-2.0) | 56 | #7 — 51 / 51 | Roughly holds: Apache-2.0 and backend-driven scale; weak default security, slowest measured shortest path, two systems to operate (§1.2) |
| 9 | Cosmos DB for Apache Gremlin | 54 | #9 — 50 / 50 | Holds: multi-region writes, but no transactions (fails F1), account-key auth for Gremlin (§1.2, §6.1) |
| 10 | FalkorDB (SSPL/AGPL; Cloud) | 51 | #5 — 52 / 55 | Falls: SSPL/AGPL, limited native security, single graph not sharded; best measured 1-hop latency (§1.2) |
| 11 | ehgraph 0.1.0 | 41 | Not in initial shortlist | Apache-2.0, but single-node with no replica and no native TLS; fails the HA and scale Musts (R1/S1) (§1.2) |
| — | Spanner Omni (self-managed) | 55 (indicative) | Not in initial shortlist (added in revision 5) | Not ranked separately: no SLA, Commercial edition by quote (§1.2) |
| — | Stardog | Not scored | #6 — 49 / 54 | RDF/semantic store; outside the property-graph baseline (§1.2) |
| — | GraphDB | Not scored | #11 — 41 / 46 | RDF/semantic store; outside the property-graph baseline (§1.2) |

Gaps under about 5 points should be treated as ties, and hosting is a gate that comes before scores (§1.2). The revision 6 benchmark rerun changed no score and no rank, so this table is unchanged (Section 0). Section 6.3 lists factors a single-score ranking can miss.

### 6.3 What a single-score ranking can miss

1. **Workload fit.**
   - RDF and reasoning stores (Stardog, GraphDB) and property-graph engines solve different problems. Ranking them on one axis hides that.
   - In-memory single-writer engines (Memgraph, FalkorDB) can excel at low-latency OLTP and still be unsuitable for graphs larger than RAM.
2. **Edition gating.** The capabilities that matter most in production are often absent from the edition anyone can download and test: HA, RBAC/SSO, online backup and point-in-time restore, metrics and audit. A ranking that does not distinguish *Community-as-tested* from *Enterprise-as-deployed* can mislead in either direction.
3. **Licence type and obligations.** The candidates span six licence models, each with different implications for SaaS or embedded use:
   - Apache 2.0 (ArcadeDB, JanusGraph, NebulaGraph OSS, ehgraph);
   - GPLv3 (Neo4j Community);
   - BSL 1.1 (Memgraph);
   - SSPL/AGPL (FalkorDB);
   - proprietary free tiers with caps (TigerGraph, GraphDB, Stardog);
   - pure consumption pricing (Cosmos DB, Neptune).
4. **Operational cost.**
   - JanusGraph's cost includes running Cassandra or ScyllaDB and Elasticsearch.
   - TigerGraph and NebulaGraph clusters carry multi-component control planes.
   - Managed services move that cost into consumption pricing and reduce control.
5. **Managed versus self-hosted.** Managed offerings differ greatly in cloud coverage:
   - Aura: AWS, Azure and Google Cloud [55].
   - Savanna: AWS only [20].
   - Memgraph Cloud: AWS [87].
   - Neptune: AWS. Cosmos DB: Azure.
6. **Vendor and project trajectory.** Release cadence and where features land (open or closed) affect long-term risk. Compare NebulaGraph's open-source line [25] with ArcadeDB's monthly releases [153], or Cosmos DB Gremlin's steering banner [168].
7. **Benchmark provenance.** Almost every published performance figure here is vendor-published, uses a different dataset or version, and is not comparable across vendors. Only TigerGraph's SNB BI results are audited, and they were measured on TigerGraph 3.7.0 [8][230]–[234]. Licence terms also limit independent measurement. TigerGraph Community and GraphDB Free prohibit benchmarking or publishing results, and Stardog Free is evaluation-only (Section 2.4). The products a ranking places highest are therefore not necessarily the ones that can be independently checked.

Google Cloud Spanner Graph (managed Spanner and Spanner Omni) was not in the initial shortlist ranking. It was added in revision 5 when the evaluation scope was extended, so it has no rank or score in §6.1 and the order above is unaffected. Section 5.13 gives its desk-research profile.

---

## 7. Strategy: designing, deploying and operating graph technology at scale

### 7.1 Reference architecture

```
             ┌────────────────────────────────────────────────────────────┐
             │                Systems of record (RDBMS, apps,             │
             │                  event streams, CMDB, files)               │
             └───────────────┬───────────────────────────┬────────────────┘
                             │ CDC (e.g. Debezium)        │ domain events
                             ▼                            ▼
                 ┌────────────────────────────────────────────────┐
                 │   Streaming backbone (Kafka / equivalent)      │
                 │   - canonical graph-change topics              │
                 │   - schema registry, replayable retention      │
                 └───────┬──────────────────────┬─────────────────┘
                         │ idempotent upserts   │ batch/stream export
                         ▼                      ▼
     ┌───────────────────────────────┐   ┌──────────────────────────────────┐
     │ Graph OLTP serving layer      │   │ Graph analytics layer            │
     │ (HA cluster: 3 core + N read) │   │ (algorithms, GDS/Analytics,      │
     │ - traversals, fraud, APIs     │   │  Spark/GraphX, embeddings)       │
     └──────────────┬────────────────┘   └──────────────┬───────────────────┘
                    │ results / features                │ scores, communities
                    ▼                                   ▼
          Applications, APIs, GraphRAG retrieval, BI, ML feature store
```

**Principles:**

1. **The graph is usually a serving projection, not the system of record.**
   - Keep authoritative data in the existing transactional systems.
   - Project it into the graph through change data capture (e.g. Debezium [226]) or domain events.
   - This makes the graph *rebuildable*. That is the strongest DR control available, and it decouples engine choice from source systems, reducing lock-in.
2. **Make the sync idempotent and ordered per key.**
   - Use upsert/`MERGE` semantics keyed by stable business IDs.
   - Carry a source version or LSN so replays and out-of-order delivery are safe.
   - Some engines provide CDC *out* of the graph, which helps close the loop: Neo4j Enterprise [55][66], and ehgraph's versioned log [211].
3. **Separate OLTP from analytics.** Long-running algorithms (PageRank, community detection, embeddings) should not share compute with latency-sensitive traversals. Options include:
   - dedicated read replicas or secondaries (Neo4j [50], Memgraph [74], Neptune [185], ArcadeDB [157]);
   - a separate analytics engine (Neptune Analytics [188], Neo4j GDS [64], SparkGraphComputer [150], NebulaGraph Algorithm on Spark [45]);
   - exporting to a lakehouse.
4. **Polyglot by design.**
   - Graph for relationships and traversals.
   - Search engine for full text; several engines integrate one, e.g. JanusGraph [140] and GraphDB [134].
   - Vector index for semantic retrieval, which is increasingly in-engine: Neo4j [65], TigerGraph [1], Memgraph [86], ArcadeDB [165], NebulaGraph EE [26], Neptune Analytics [207].
   - Columnar store for aggregates.

   Avoid forcing one engine to do everything.
5. **Treat RDF and semantic layers separately from property-graph serving.** Where ontologies, reasoning or standards (SPARQL, SHACL) are required, an RDF store (GraphDB, Stardog, Neptune SPARQL) should sit beside, not replace, the operational property graph.

### 7.2 Selection criteria and shortlists by use case

| Use case | Decisive criteria | Recommended shortlist (PoC 2–3) | Notes |
|---|---|---|---|
| **Real-time traversal / fraud / recommendations (OLTP)** | p99 latency at 2–4 hops under concurrent writes; ACID; HA with fast failover; RBAC | Neo4j EE, Memgraph EE, TigerGraph EE (Neptune if AWS-managed) | In-memory engines need RAM ≥ working set. Validate write latency in the HA mode you will run (e.g. Memgraph SYNC or STRICT_SYNC [78]; Neo4j Raft commit [50]). |
| **Knowledge graph / semantic (RDF, ontologies, reasoning)** | SPARQL 1.1/1.2, reasoning profiles, SHACL, named-graph or statement-level security, virtualization | GraphDB EE, Stardog EE, Neptune (SPARQL) | Stardog virtual graphs suit federation [106]. GraphDB provides statement-level access control and encryption at rest [129][131]. |
| **GraphRAG / AI retrieval** | Vector plus graph hybrid queries, LLM-framework integrations, MCP, ingestion pipelines | Neo4j, FalkorDB, Memgraph, Neptune Analytics plus Bedrock | Neo4j GraphRAG package [67]; FalkorDB GraphRAG SDK [103]; Bedrock Knowledge Bases GraphRAG [205]. Check vector-index limits (e.g. Neptune Analytics index fixed at creation [207]). |
| **Network / IT / infrastructure topology** | Path queries, impact analysis, temporal/versioned state, modest size, embeddability | Neo4j, Memgraph, ArcadeDB; **ehgraph** for bounded, embedded, platform-internal topology | ehgraph is purpose-built here but single-node, with no HA or TLS [210][212]. Neo4j or Memgraph if HA and enterprise security are required now. |
| **Deep-link analytics at very large scale (≫ single-node RAM)** | Horizontal partitioning, MPP query execution, audited scale evidence, bulk load | TigerGraph EE, NebulaGraph EE, Neo4j Infinigraph; JanusGraph if strict OSS is mandatory | Only TigerGraph has audited SNB BI results (TigerGraph 3.7.0; Section 5.1.1) [8]. JanusGraph trades consistency and operational simplicity for scale [144]. |
| **Embedded / edge** | In-process library, small footprint, permissive licence, offline operation | ArcadeDB (JVM embedded), ehgraph (Rust embedded), FalkorDB (Redis module) | Check licence compatibility for redistribution. Memgraph BSL prohibits redistribution [85]; FalkorDB SSPL/AGPL has network-service obligations [102]. |
| **Cloud-native, low-operations** | Managed HA, SLA, compliance attestations, regional coverage | Neptune (AWS), AuraDB (multi-cloud), TigerGraph Savanna (AWS) | Revisit Cosmos DB Gremlin only after confirming the roadmap with Microsoft [168]. |

### 7.3 Data modeling guidance

- **Model for the queries.** Start from the top 10–20 query patterns and the latency budget for each. Keep relationship types specific (`TRANSFERRED_TO` rather than `RELATED_TO`) so traversals prune early.
- **Supernodes (very high-degree vertices).**
  - Detect them early (degree histograms during the PoC).
  - Mitigations:
    - split by time bucket or category (`ACCOUNT -[:TXN_2026_12]->`);
    - introduce intermediate "hub" nodes;
    - move low-value fan-out into properties or a side table;
    - use engine features where they exist. JanusGraph vertex cuts are explicitly "not production-ready" [141], so do not rely on them.
  - In distributed engines, supernodes also cause partition hot spots.
- **Partitioning keys (distributed and partitioned engines).**
  - **Cosmos DB:** the partition key must be chosen up front. `out()` traversals stay in-partition, but `in()` fans out [171]. Model the dominant traversal direction accordingly, and respect the 20 GB logical-partition limit [172].
  - **NebulaGraph:** partition count and replica factor are fixed at `CREATE SPACE` [33]. Size them for the target cluster, not the PoC.
  - **TigerGraph:** hash-bucket count affects skew [6].
  - **General rule:** cross-partition hops become network round trips. Co-locate what is traversed together, or accept the latency.
- **Indexes.**
  - Create uniqueness constraints or indexes on every lookup key used to *start* traversals.
  - Add property indexes only for selective predicates.
  - Use full-text or vector indexes for search entry points.
  - Validate with query plans (`EXPLAIN` / `PROFILE`) on production-sized data.
  - Some engines lack secondary property indexes today; ehgraph scans by label [216]. Measure this.
- **Temporal and versioned data.** Choose one of three patterns explicitly:
  - (a) validity intervals as edge or node properties (`valid_from`, `valid_to`) with indexed filters;
  - (b) state nodes chained in time (`(:Device)-[:HAS_STATE]->(:State {at})`);
  - (c) an engine-native versioned log with as-of reads. ehgraph keeps graph versions and soft-deleted history [212]. TigerGraph point-in-time restore is a *recovery* tool, not a query feature [13].

  Separate "current-state" queries (hot path) from historical analytics.
- **Identifiers.** Use stable external business IDs, not engine-internal IDs. Neptune requires string IDs [187]. Internal IDs may be reused after deletion in some engines (not tested per engine in this evaluation; test it).
- **Schema governance.** Version the graph schema alongside the CDC mapping. Prefer engines that enforce constraints for critical invariants. Automate schema migrations in CI.

### 7.4 Deployment blueprint

#### 7.4.1 Kubernetes

| Concern | Recommendation |
|---|---|
| Controller | Use the vendor **operator** where one exists and is production-grade: TigerGraph Operator [19], NebulaGraph Operator [40]. Memgraph's operator is still work in progress [79]. Otherwise use the official **Helm chart**: Neo4j [61], Memgraph [83], ArcadeDB [162], GraphDB [133], Stardog [116]. Both create StatefulSets for stable identity and storage [220]. |
| Storage | SSD-backed `StorageClass` with `volumeBindingMode: WaitForFirstConsumer` and `allowVolumeExpansion: true` [225]. Use a retain reclaim policy for data volumes. Size IOPS for log/WAL fsync latency, not just capacity. |
| Placement | Spread consensus members across nodes and zones with pod anti-affinity and topology spread constraints [221][222]. Never co-locate two members of the same Raft group on one node. |
| Disruption | PodDisruptionBudget allowing at most one unavailable consensus member [223]. Coordinate node drains with the operator's rolling-upgrade procedure. |
| Resources | Guaranteed QoS (requests = limits) for memory-resident engines (Memgraph, FalkorDB, ehgraph). An OOM kill is a full-graph reload. Set JVM heap and page cache explicitly for JVM engines. |
| Network | Default-deny NetworkPolicies, with only application namespaces allowed to reach query ports [224]. Separate cluster-internal replication ports. |
| Singletons | For single-writer engines without HA (ehgraph today), use `replicas: 1` with a ReadWriteOnce volume, a data-directory lock and tested restore automation. ehgraph's own deployment uses exactly this pattern [211][214]. |

#### 7.4.2 HA topologies

| Pattern | Engines | Write availability | Notes |
|---|---|---|---|
| Raft core (3 or 5) + async read replicas | Neo4j EE [50], ArcadeDB [157], GraphDB EE [124], Memgraph EE (Raft coordinators + MAIN/REPLICA) [78] | Survives a minority failure | Reads scale with replicas. Async replicas can be stale; use bookmarks or causal reads [50] or read-your-writes modes [157]. |
| Partitioned, replicated per partition | TigerGraph EE [6], NebulaGraph [32] | Survives a minority failure per partition | Replication factor 3 recommended for production [33]. Plan for repartitioning operations. |
| Shared-storage single writer + replicas (managed) | Neptune [185] | Failover typically < 120 s [194] | Writer capacity is the ceiling. |
| Backend-delegated | JanusGraph on Cassandra/ScyllaDB [143] | Depends on consistency level | Tune quorum reads and writes. Understand locking limits [144]. |
| Redis-style async replicas + Sentinel | FalkorDB [92][100] | Async; possible loss of the last writes | Pair with AOF and an explicit RPO. |
| Single primary + backup shipping | ehgraph [214] | None (restore-based) | RPO ≈ 60 s with the example config; RTO not measured [214]. |

#### 7.4.3 Multi-region

- **Default: active/passive.** A primary region with a synchronous in-region HA cluster, plus asynchronous replication to a DR region. Options:
  - TigerGraph cross-region replication [14];
  - Neptune Global Database [191];
  - GraphDB secondary clusters [125];
  - Stardog geo replicas [110];
  - Neo4j secondaries or backup shipping.

  The RPO equals the async lag. Measure it and alert on it.
- **Active/active** multi-writer graph is rarely available and rarely worth it:
  - Cosmos DB offers multi-region writes, but not with strong consistency [184].
  - TigerGraph 4.2.7 adds a region-aware mode for three-region HA, which the Kubernetes Operator does not support [1].

  Prefer partitioning writes by region at the application level.
- **Rebuild-from-source as DR.** Because the graph is a CDC projection (Section 7.1), a DR region can also be rebuilt from the replayable event log. That gives a cheap, engine-independent DR path with a larger RTO.

#### 7.4.4 Backups

- Use **online** backups where licensed: Neo4j EE [53], TigerGraph EE [12], GraphDB [127], ArcadeDB [160], Stardog EE [112].
- Add **incremental or differential** backups plus **point-in-time restore** where available: Neo4j [54], TigerGraph [13], Neptune [195], Cosmos DB [178].
- Ship to object storage in another region or account with immutability (object lock) and lifecycle retention.
- Back up **schema, users and roles, and installed queries** as well as data. TigerGraph point-in-time restore restores schema and RBAC only to the nearest backup [13].
- **Test restores** at least quarterly, timing the full restore to a clean environment. The recorded time is your real RTO. Several products publish no RTO, and ehgraph explicitly states its RTO is unmeasured [214].

### 7.5 Operating model

#### 7.5.1 Example SLOs

These are illustrative starting points to be calibrated in the PoC; they are not vendor figures.

| SLI | Example target (OLTP serving) | Measurement |
|---|---|---|
| Availability (successful queries / total) | 99.9% monthly (99.95% for Tier-1) | Load-balancer and driver success rates |
| Read latency, 1–3 hop point traversal | p99 ≤ 50 ms; p50 ≤ 10 ms | Client-side histogram per query class |
| Write latency, single-entity upsert | p99 ≤ 100 ms (including replication ack) | Client-side |
| CDC freshness (source commit → graph visible) | p99 ≤ 5 s | End-to-end marker events |
| DR | RPO ≤ 5 min, RTO ≤ 1 h (Tier-1); tighten only with evidence | Restore drills |

Set the SLO in the HA mode you run. Synchronous replication increases write latency (e.g. Memgraph STRICT_SYNC two-phase commit [78]).

Set it at the durability level you run, too. In our measured runs each engine used its default durability setting. ehgraph, Neo4j and JanusGraph make every commit durable; Memgraph, FalkorDB, NebulaGraph and ArcadeDB do not sync every write by default (Section 3.3). Measured write latencies therefore compare different guarantees. Before calibrating a write-latency SLO from them, re-measure with the durability configuration you will deploy.

**Calibration from our measurements.** These are single-node, Community-edition, loopback measurements with no replication (Section 3). They are a floor, not a forecast.

- **Read latency (example: 1–3 hop p99 ≤ 50 ms).**
  - At M, every engine's 1-hop and 2-hop p99 was below 10 ms on both hosts.
  - 3-hop p99 exceeded 50 ms for two engines: ehgraph (53.6 ms amd64, 60.2 ms arm64) and JanusGraph (53.1 ms and 83.3 ms). NebulaGraph on arm64 came close (48.5 ms).
  - A 3-hop SLO on a graph this size is therefore engine-dependent even before replication and network hops are added.
- **Write latency (example: single-entity p99 ≤ 100 ms).**
  - Every engine's single-write p99 at M was below 20 ms on both hosts, through its main interface.
  - On the 2026-12-09 build, ehgraph's single Cypher writes over Bolt reached 715 ms p99 (amd64, S); on `e53f879` they took 2.79 ms p99, but at size M the Bolt run was OOM-killed during the write workload (Section 3.9). The interface and the build matter as much as the engine.
  - Re-measure with replication acknowledgement and the production durability setting.
- **Shortest-path queries** varied by more than three orders of magnitude between engines at M (0.57 ms to 2,913 ms p50 on amd64). Give path queries their own SLI and SLO, separate from fixed-depth traversals.

#### 7.5.2 Monitoring and alerting

- **Metrics.** Scrape Prometheus endpoints:
  - Neo4j EE [62], Memgraph EE [84], ArcadeDB [163], GraphDB [121], Stardog [117], ehgraph [214];
  - NebulaGraph via its exporter [41];
  - TigerGraph via the Operator's monitoring stack [19].
  - JanusGraph needs a JMX exporter [148].
- **Golden signals.**
  - Query rate, errors and latency by query class.
  - Transaction conflicts and retries.
  - Replication lag and Raft leader changes.
  - Heap, page cache or resident memory versus limit.
  - Disk fsync latency.
  - Backup age and success. ehgraph ships ready-made backup-lag alerts [214].
- **Query logging.** Enable slow-query logging (Neo4j `query.log` is EE [58]) and capture query plans for regressions. Keep logs that may contain parameters (PII) under data-protection controls.
- **Synthetic probes.** Run canary traversals end to end through the same drivers and routing the applications use.

#### 7.5.3 Capacity planning

- **Memory-to-graph ratio.** Measure bytes per node and per relationship *with the target property profile* during the PoC. Derive RAM per 100M elements and storage per 100M elements.
  - In-memory engines must hold the full working set: Memgraph [73], FalkorDB, ehgraph (project measurement: about 1,660 bytes per element for its reference shape [214]).
  - Disk-based engines need enough page cache for the hot set.
- **Headroom.** Plan for 12–24 months of growth plus 30–50% headroom (an illustrative planning rule, not a vendor figure). Account for licence metrics: TigerGraph data capacity [3][10], Memgraph memory [75], GraphDB cores [123].
- **Write throughput.** Single-writer architectures (Neo4j cluster leader per database, Memgraph MAIN, Neptune writer, ArcadeDB leader) cap sustained writes at one node. Measure peak CDC write rates against this ceiling, with the durability setting (fsync per commit or not) you will run in production. Our measured runs used each engine's differing defaults (Section 3.3).

**Measured footprint (Section 3.8).** At size M (100,009 nodes, 999,954 edges), RSS after load on amd64 was:

| Engine | RSS after load (MiB) | Notes |
|---|---:|---|
| ArcadeDB | 133 | cgroup peak during load 6,226 MiB |
| FalkorDB | 153 | |
| NebulaGraph | 313 | |
| Memgraph | 800 | |
| Neo4j | 3,833 | mostly pre-reserved heap and page cache (3,632 MiB idle) |
| ehgraph | 4,119 | 7,137 MiB after the benchmark |
| JanusGraph | 5,528 | mostly pre-reserved heap (5,301 MiB idle) |

Two lessons for capacity planning:

- **Measure growth, not one snapshot.** Size containers for load peaks and post-workload growth, not only for the after-load figure. ArcadeDB's load peak and ehgraph's growth during the benchmark were both far above their after-load RSS.
- **Read reserved-memory engines differently.** For JVM and page-cache engines, RSS reflects configuration. Measure data-driven growth by comparing sizes; for example, Neo4j's RSS after load moved only from 3,707 MiB at S to 3,833 MiB at M on amd64.

#### 7.5.4 Security hardening checklist

1. **TLS everywhere.** Client, intra-cluster and replication traffic. Disable plaintext listeners. For engines without native TLS (ehgraph [212]), terminate TLS in a sidecar or proxy and restrict to loopback or the pod network.
2. **SSO/OIDC for humans, workload identity for services.** OIDC or LDAP where licensed (Neo4j EE [56], TigerGraph EE [15], GraphDB EE [130], Memgraph EE [75]). IAM on Neptune [197]. Avoid shared static passwords and keys.
3. **Least-privilege RBAC.** Use separate roles for application read, application write, CDC writer, analytics and admin. Use fine-grained (label, property, row or statement) controls where data sensitivity requires them: Neo4j [57], TigerGraph row policies [15], GraphDB [129], Stardog [114].
4. **Secrets.** Store them in an external secrets manager, rotate them, and never bake them into images or Helm values.
5. **Network.** Use private endpoints or VPCs (Neptune is VPC-only [190]; Cosmos DB private endpoints [179]) and default-deny network policy [224].
6. **Encryption at rest.** Native (GraphDB [131], managed services) or volume-level. TigerGraph relies on OS or disk encryption [16].
7. **Audit.** Enable security and audit logs (Neo4j [58], TigerGraph [17], Neptune [199], GraphDB [128]) and forward them to the SIEM.
8. **Supply chain.** Pin image digests, scan images, and track vendor security advisories. For example, GraphDB 11.5.3 fixed an MCP authorization bypass [121]; treat AI/MCP endpoints as privileged interfaces.

#### 7.5.5 DR drills and upgrade strategy

- **DR drills.** Hold quarterly drills covering:
  - single-node loss;
  - leader loss;
  - zone loss;
  - region failover;
  - restore-from-backup to a clean cluster.

  Record achieved RPO and RTO against targets.
- **Upgrades.**
  - Track LTS lines where offered (Neo4j 5.26 LTS [48], TigerGraph 4.2 LTS [1]).
  - Use rolling upgrades via operator or Helm (Neo4j [63], TigerGraph Operator [1], NebulaGraph within the same X.Y [40]).
  - Read release notes for **one-way format changes** (ArcadeDB 26.12.1 [153]; ehgraph format marker [218]) and **query-semantics changes** (TinkerPop 3.8 in JanusGraph 1.2 and Neptune 1.5 [138][186]).
  - Always rehearse on a restored production copy, and keep a tested rollback plan, which is usually restore from a pre-upgrade backup.
  - Managed services force upgrades after end of life (Neptune [186]), so schedule ahead.

#### 7.5.6 Cost management

- Compare **total cost**:
  - licence or subscription;
  - infrastructure (RAM-heavy instances for in-memory engines);
  - operations headcount (multi-system stacks such as JanusGraph);
  - managed-service consumption: Neptune I/O versus I/O-Optimized [203], Cosmos DB RU/s and multi-region multipliers [175].
- Right-size read replicas to real read load. Pause or auto-scale non-production environments (Neptune Serverless [189]; paused Neptune Analytics graphs bill at a reduced rate [203]).
- Watch licence-metric drift as data grows: data capacity, memory and cores.

### 7.6 Phased rollout plan

| Phase | Scope | Key activities | Exit criteria |
|---|---|---|---|
| **0 – Requirements & workload capture** (2–4 weeks) | Business use cases, data sources, constraints | Catalogue the top 20 queries with latency targets. Size the data (nodes, edges, properties, growth). Define write rates and CDC sources. Gather compliance, hosting and budget constraints. Draft SLOs. | Signed-off workload profile and SLOs. Shortlist of 2–3 engines per use case (Section 7.2). Licence pre-check (Enterprise pricing requested). |
| **1 – PoC with production data** (4–6 weeks) | 2–3 shortlisted engines, production-like data sample (≥ 10% or full if feasible) | Load via the intended CDC or bulk path. Run the query catalogue at target concurrency. Measure p50/p99, load time, memory per element, and a failure test (kill a member). Validate security features in the *licensed* edition. | Each engine scored against SLOs and TCO. One primary and one fallback engine selected. Data model validated (supernode strategy, indexes). |
| **2 – Pilot in production-like HA** (6–8 weeks) | Primary engine, full HA topology, non-critical consumer | Deploy via operator or Helm on Kubernetes or a managed service. Enable TLS, SSO, RBAC and audit. Set up monitoring and alerts, and CDC end to end. Run first DR drill and a rolling upgrade rehearsal. | SLOs met for 4 consecutive weeks. RPO/RTO demonstrated in a drill. Security review passed. Runbooks written. |
| **3 – Production** | Tier-1 consumers | Phased traffic cut-over (shadow reads, then canary, then full). Error-budget policy. On-call rotation. Quarterly DR drills. | 99.9%+ availability over a quarter. No Sev-1 caused by the graph layer. Capacity forecast in place. |
| **4 – Scale-out / multi-region** | Growth beyond a single cluster or region | Add DR region (async). Add analytics separation (replicas or a separate engine). Evaluate sharding (TigerGraph or NebulaGraph partitions, Neo4j Infinigraph) only when measurements show single-cluster limits. | Cross-region RPO/RTO met in a drill. Cost per query within budget. Documented scaling triggers. |

---

## 8. Risks and open questions for review

| # | Question / risk | Why it matters |
|---|---|---|
| 1 | **Workload profile.** Read/write ratio, typical hop depth, query mix (point lookups, multi-hop OLTP, global analytics), concurrency at peak. | Determines single-writer versus distributed, and in-memory versus disk-based engines. |
| 2 | **Data size and growth.** Current and 3-year node, edge and property volumes; property payload size; presence of supernodes. | Decides whether the graph fits one machine's RAM, which governs the Memgraph, FalkorDB and ehgraph options and licence costs. |
| 3 | **Latency SLOs.** Required p99 for reads and writes; freshness tolerance for CDC-synced data. | Drives the HA replication mode (sync versus async) and the topology. |
| 4 | **Hosting.** Cloud provider(s), on-premises, sovereign or air-gapped requirements. | Neptune is AWS-only and Cosmos DB is Azure-only. Savanna is AWS-only [20]. Air-gapped installs favour engines with operator support for them [19]. |
| 5 | **Compliance.** Required attestations (SOC 2, ISO 27001, HIPAA, PCI, FedRAMP), data residency, field-level access control, audit retention. | Narrows the choice to engines or editions with fine-grained security and audit, and to managed services with matching attestations. |
| 6 | **Budget and licensing appetite.** Willingness to buy Enterprise subscriptions. Constraints on copyleft or source-available licences (GPL, AGPL, SSPL, BSL). | HA, RBAC and online backup are paid features for most vendors. Some licences restrict SaaS or redistribution [85][102]. |
| 7 | **Graph model.** Is RDF/semantic interoperability (ontologies, SPARQL, reasoning) required, or a property graph? | Splits the shortlist into two families with different engines. |
| 8 | **AI/GraphRAG plans.** Vector search needs, LLM framework, MCP or agent integration. | Favours engines with native vector and GraphRAG tooling. |
| 9 | **Operational capacity.** In-house SRE/DBA skills; appetite for operating multi-component systems. | JanusGraph and self-hosted distributed engines carry significant operational load. Managed services reduce it. |
| 10 | **Vendor risk.** Tolerance for closed-core roadmaps or products the vendor is steering away from. | NebulaGraph open-source stagnation [25]; Cosmos DB Gremlin banner [168]; GraphDB 12 transition [122]. |
| 11 | **Benchmark representativeness.** Our measured results come from single-node Community editions in rootless podman containers, each capped at 8 CPUs and 8 GiB. They ran on two specific machines with generated power-law graphs of 10k and 100k nodes, using each engine's default durability settings, which differ. TigerGraph, GraphDB and Stardog were not measured, for licence reasons. | Enterprise HA modes, durability settings, network latency between cluster members, and real data shapes can change results materially. Phase 1 must re-measure on the organisation's data. Where a licence restricts benchmarking, get the vendor's written permission or run the PoC under a commercial evaluation agreement. |
| 12 | **ehgraph adoption.** If ehgraph is considered for topology workloads: acceptance of single-node, no-TLS, pre-1.0 status, and dependence on the project's roadmap for replicas [216]. | Suitable only behind a TLS proxy, for bounded, rebuildable topology data, with a tested restore path. |
| 13 | **Spanner Graph maturity and terms.** Omni has been GA only since 2026-09-30, has no SLA, and its Commercial pricing and licence terms are by quote [^sa-2][^sa-7][^sa-5]. Managed graph algorithms are Preview and not on Omni [^sb-4][^sa-7]. FGAC for property graphs is not documented [^sa-18]. | Managed-versus-Omni parity, availability and cost cannot be confirmed from public documentation. Get written Commercial terms (including benchmark and publication rights) and a PoC on the organisation's data before relying on either option [^sa-10]. |

---


[^vg1-1]: Memgraph BSL.txt on master (change date 2030-09-12, commit of 9 Dec 2026) — https://github.com/memgraph/memgraph/blob/master/licenses/BSL.txt — accessed 2026-12-11
[^vg1-2]: Memgraph BSL.txt at tag v3.9.0 (malformed change date "2030-17-02") — https://github.com/memgraph/memgraph/blob/v3.9.0/licenses/BSL.txt — accessed 2026-12-11
[^vg1-3]: Memgraph BSL.txt commit history (each release updates the change date) — https://github.com/memgraph/memgraph/commits/master/licenses/BSL.txt — accessed 2026-12-11
[^vg1-4]: Neo4j cloud agreement (last updated 17 Jun 2026) — https://neo4j.com/legal-terms/cloud-agreement/ — accessed 2026-12-11
[^vg1-5]: Neo4j Aura self-serve terms of service (last updated 18 Mar 2026) — https://neo4j.com/legal-terms/aura-selfserve-terms/ — accessed 2026-12-11
[^vg1-6]: Memgraph client repositories: mgclient, pymgclient, rsmgclient, nodemgclient (Apache-2.0); mgconsole (GPL-3.0) — https://github.com/memgraph — accessed 2026-12-11
[^vg1-7]: nebula-python pyproject.toml (license "Apache 2.0") and LICENSES/Apache-2.0.txt — https://github.com/vesoft-inc/nebula-python — accessed 2026-12-11
[^vg1-8]: NebulaGraph website Terms of Service (website use only; last updated 1 Oct 2020) — https://www.nebula-graph.io/terms-of-service — accessed 2026-12-11
[^vg1-9]: JFalkorDB LICENSE (BSD-3-Clause) — https://github.com/FalkorDB/JFalkorDB — accessed 2026-12-11
[^vg1-10]: FalkorDB website (footer links only Pricing and Privacy Policy; /terms-of-service/, /terms-and-conditions/, /legal/ return 404) — https://www.falkordb.com/ — accessed 2026-12-11
[^vg1-11]: TigerGraph JDBC driver pom.xml (Apache License 2.0) — https://github.com/tigergraph/ecosys/blob/master/tools/etl/tg-jdbc-driver/tg-jdbc-driver/pom.xml — accessed 2026-12-11
[^vg1-12]: ArcadeData GitHub organisation (arcadedb-python and arcadedb-drivers, Apache-2.0) — https://github.com/orgs/ArcadeData/repositories — accessed 2026-12-11
[^vg1-13]: AWS Service Terms (last updated 4 Dec 2026; no Neptune-specific section) — https://aws.amazon.com/service-terms/ — accessed 2026-12-11
[^vg1-14]: aws/neptune-gremlin-client (Apache-2.0) — https://github.com/aws/neptune-gremlin-client — accessed 2026-12-11
[^vg1-15]: ArcadeDB GlobalConfiguration.java at 26.12.1 (arcadedb.txWalFlush default 0 = no flush) — https://github.com/ArcadeData/arcadedb/blob/26.12.1/engine/src/main/java/com/arcadedb/GlobalConfiguration.java — accessed 2026-12-11
[^vg1-16]: JanusGraph BerkeleyJEStoreManager.java at v1.2.0 (sets isolation level only, no durability override) — https://github.com/JanusGraph/janusgraph/blob/v1.2.0/janusgraph-berkeleyje/src/main/java/org/janusgraph/diskstorage/berkeleyje/BerkeleyJEStoreManager.java — accessed 2026-12-11
[^vg1-17]: Oracle Berkeley DB JE Durability.SyncPolicy javadoc (SYNC: flush log on commit; "This is the default") — https://docs.oracle.com/cd/E17277_02/html/java/com/sleepycat/je/Durability.SyncPolicy.html — accessed 2026-12-11
[^vg1-18]: Amazon Neptune user guide, What is Neptune ("fully managed graph database service") — https://docs.aws.amazon.com/neptune/latest/userguide/intro.html — accessed 2026-12-11
[^vg1-19]: Azure Cosmos DB emulator, develop locally (Docker variant "doesn't support ... API for Apache Gremlin"; Windows emulator /EnableGremlinEndpoint) — https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-develop-emulator — accessed 2026-12-11
[^vg1-20]: Neo4j 2026.11.0 release notes (release date 10 Dec 2026) — https://neo4j.com/release-notes/database/neo4j-2026-11-0/ — accessed 2026-12-11
[^vg1-21]: Neo4j 5.26.35 release notes (release date 8 Dec 2026) — https://neo4j.com/release-notes/database/neo4j-5-26-35/ — accessed 2026-12-11
[^vg1-22]: Memgraph release notes (v3.15.0, 9 Dec 2026) — https://memgraph.com/docs/release-notes — accessed 2026-12-11
[^vg1-23]: FalkorDB GitHub releases (Latest v6.2.1, 24 Nov 2026; v4.24.0, 10 Dec 2026; v4.22.6, 2 Dec 2026) — https://github.com/FalkorDB/FalkorDB/releases — accessed 2026-12-11
[^vg1-24]: ArcadeDB GitHub releases (Latest 26.12.1, 8 Dec 2026) — https://github.com/ArcadeData/arcadedb/releases — accessed 2026-12-11
[^vg1-25]: JanusGraph GitHub releases (Latest v1.2.0, 25 Oct 2026) — https://github.com/JanusGraph/janusgraph/releases — accessed 2026-12-11
[^vg1-26]: ArcadeDB documentation (Security section: Users, Groups, Security Policy, Handling Secrets, Gremlin Security) — https://docs.arcadedb.com/ — accessed 2026-12-11
[^vg1-27]: TigerGraph Enterprise, Enterprise Evaluation and Community Edition License Agreement (updated 5 Mar 2026), §3.8 Benchmark Testing — https://www.tigergraph.com/license-agreement/ — accessed 2026-12-11
[^vg2-1]: Neo4j Operations Manual: Single sign-on (OIDC) integration — https://neo4j.com/docs/operations-manual/current/authentication-authorization/sso-integration/ — accessed 2026-12-11
[^vg2-2]: Neo4j Operations Manual: Logging (log files table) — https://neo4j.com/docs/operations-manual/current/monitoring/logging/ — accessed 2026-12-11
[^vg2-3]: Neo4j Operations Manual: Authentication and authorization — https://neo4j.com/docs/operations-manual/current/authentication-authorization/ — accessed 2026-12-11
[^vg2-5]: Neo4j pricing (Aura tier comparison) — https://neo4j.com/pricing/ — accessed 2026-12-11
[^vg2-6]: Neo4j Aura docs: Single sign-on — https://neo4j.com/docs/aura/security/single-sign-on/ — accessed 2026-12-11
[^vg2-7]: Neo4j Aura API: Authentication — https://neo4j.com/docs/aura/api/authentication/ — accessed 2026-12-11
[^vg2-8]: Neo4j Aura docs: Secure connections — https://neo4j.com/docs/aura/security/secure-connections/ — accessed 2026-12-11
[^vg2-10]: TigerGraph docs 4.3: SSO with Kerberos — https://docs.tigergraph.com/tigergraph-server/4.3/user-access/sso-with-kerberos — accessed 2026-12-11
[^vg2-11]: TigerGraph docs: API authentication — https://www.tigergraph.com/docs/tigergraph-server/current/api/authentication — accessed 2026-12-11
[^vg2-12]: TigerGraph docs: GSQL endpoints (/gsql/v1/tokens) — https://www.tigergraph.com/docs/tigergraph-server/current/api/gsql-endpoints — accessed 2026-12-11
[^vg2-13]: FalkorDB docs: Enterprise security — https://docs.falkordb.com/enterprise/security.md — accessed 2026-12-11
[^vg2-14]: FalkorDB GitHub: build/docker/run.sh (with build/docker/Dockerfile) — https://github.com/FalkorDB/FalkorDB/blob/master/build/docker/run.sh — accessed 2026-12-11
[^vg2-15]: ArcadeDB GitHub: GlobalConfiguration.java — https://github.com/ArcadeData/arcadedb/blob/main/engine/src/main/java/com/arcadedb/GlobalConfiguration.java — accessed 2026-12-11
[^vg2-16]: ArcadeDB docs: High availability — https://docs.arcadedb.com/arcadedb/concepts/high-availability — accessed 2026-12-11
[^vg2-20]: Memgraph docs: Configuration (flags) — https://memgraph.com/docs/database-management/configuration — accessed 2026-12-11
[^vg2-21]: Memgraph docs: Data durability (LUKS) — https://memgraph.com/docs/fundamentals/data-durability — accessed 2026-12-11
[^vg2-22]: Memgraph docs: Auth system integrations — https://memgraph.com/docs/database-management/authentication-and-authorization/auth-system-integrations — accessed 2026-12-11
[^vg2-23]: Memgraph docs: How high availability works — https://memgraph.com/docs/database-management/clustering/high-availability/how-high-availability-works — accessed 2026-12-11
[^vg2-24]: Memgraph pricing — https://memgraph.com/pricing — accessed 2026-12-11
[^vg2-25]: NebulaGraph 3.8 docs: NebulaGraph Console (SSL two-way auth) — https://docs.nebula-graph.io/3.8.0/nebula-console/ — accessed 2026-12-11
[^vg3-1]: GraphDB 11.5 documentation, Requirements — https://graphdb.ontotext.com/documentation/11.5/requirements.html — accessed 2026-12-11
[^vg3-2]: Graphwise Trust Center — https://trust.graphwise.ai/ — accessed 2026-12-11
[^vg3-3]: Amazon Neptune User Guide, Encrypting connections using TLS/SSL — https://docs.aws.amazon.com/neptune/latest/userguide/security-ssl.html — accessed 2026-12-11
[^vg3-5]: JanusGraph documentation, Installation (Java requirements) — https://docs.janusgraph.org/getting-started/installation/ — accessed 2026-12-11
[^vg3-6]: Azure Monitor, Supported resource log categories for Microsoft.DocumentDB/databaseAccounts — https://learn.microsoft.com/en-us/azure/azure-monitor/reference/supported-logs/microsoft-documentdb-databaseaccounts-logs — accessed 2026-12-11
[^vg3-7]: Microsoft Security Blog, Quantum-safe security: progress towards next-generation cryptography (2025-08-20) — https://www.microsoft.com/en-us/security/blog/2025/08/20/quantum-safe-security-progress-towards-next-generation-cryptography/ — accessed 2026-12-11
[^vg3-8]: Azure compliance, Cloud services in audit scope — https://learn.microsoft.com/en-us/azure/compliance/offerings/cloud-services-in-audit-scope — accessed 2026-12-11
[^vg3-9]: JanusGraph documentation, Apache Cassandra storage backend (Setting up SSL/TLS) — https://docs.janusgraph.org/storage-backend/cassandra/ — accessed 2026-12-11
[^vg3-10]: FalkorDB GitHub, build/docker/Dockerfile — https://github.com/FalkorDB/FalkorDB/blob/master/build/docker/Dockerfile — accessed 2026-12-11
[^vg3-11]: FalkorDB GitHub, build/docker/run.sh — https://github.com/FalkorDB/FalkorDB/blob/master/build/docker/run.sh — accessed 2026-12-11
[^vg3-12]: redis/docker-library-redis, debian/Dockerfile (v8.10.2) — https://raw.githubusercontent.com/redis/docker-library-redis/v8.10.2/debian/Dockerfile — accessed 2026-12-11
[^vg3-13]: Stardog Platform release notes — https://docs.stardog.com/release-notes/stardog-platform — accessed 2026-12-11
[^vg3-14]: Stardog documentation, Logging (audit log) — https://docs.stardog.com/operating-stardog/server-administration/logging — accessed 2026-12-11
[^vg3-15]: Stardog Trust Center — https://trust.stardog.com/ — accessed 2026-12-11
[^vg4-1]: Azure Cosmos DB for Apache Gremlin overview — https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/introduction — accessed 2026-12-11
[^vg4-2]: Azure Cosmos DB for Apache Gremlin: regional endpoints — https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/use-regional-endpoints — accessed 2026-12-11
[^vg4-3]: Choosing instance types for Amazon Neptune — https://docs.aws.amazon.com/neptune/latest/userguide/instance-types.html — accessed 2026-12-11
[^vg4-4]: NebulaGraph 3.8 storage service architecture — https://docs.nebula-graph.io/3.8.0/1.introduction/3.nebula-graph-architecture/4.storage-service/ — accessed 2026-12-11
[^vg4-5]: NebulaGraph 3.5.0 load balance — https://docs.nebula-graph.io/3.5.0-sc/8.service-tuning/load-balance — accessed 2026-12-11
[^vg4-6]: What is NebulaGraph (3.8) — https://docs.nebula-graph.io/3.8.0/1.introduction/1.what-is-nebula-graph/ — accessed 2026-12-11
[^vg4-7]: TigerGraph bare-metal install — https://www.tigergraph.com/docs/tigergraph-server/current/installation/bare-metal-install — accessed 2026-12-11
[^vg4-8]: TigerGraph hardware and software requirements — https://www.tigergraph.com/docs/tigergraph-server/current/installation/hw-and-sw-requirements — accessed 2026-12-11
[^vg4-9]: NebulaGraph Cloud product page — https://nebula-graph.io/nebulagraph-cloud — accessed 2026-12-11
[^vg4-10]: NebulaGraph Cloud on AWS Marketplace — https://aws.amazon.com/marketplace/pp/prodview-wctboqxrwqkjy — accessed 2026-12-11
[^vg4-11]: NebulaGraph 3.8 resource preparations — https://docs.nebula-graph.io/3.8.0/4.deployment-and-installation/1.resource-preparations/ — accessed 2026-12-11
[^vg4-12]: Amazon Neptune limits — https://docs.aws.amazon.com/neptune/latest/userguide/limits.html — accessed 2026-12-11
[^vg4-13]: Neo4j Operations Manual: Sharded property databases overview — https://neo4j.com/docs/operations-manual/current/scalability/sharded-property-databases/overview/ — accessed 2026-12-11
[^vg4-14]: Neo4j Operations Manual: Managing databases in a cluster — https://neo4j.com/docs/operations-manual/current/clustering/databases/ — accessed 2026-12-11
[^vg4-15]: Neo4j Operations Manual: Scaling with Neo4j — https://neo4j.com/docs/operations-manual/current/scalability/scaling-with-neo4j/ — accessed 2026-12-11
[^vg4-16]: Stardog capacity planning — https://docs.stardog.com/operating-stardog/server-administration/capacity-planning — accessed 2026-12-11
[^vg4-17]: GraphDB 11.0 cluster basics — https://graphdb.ontotext.com/documentation/11.0/cluster-basics.html — accessed 2026-12-11
[^vg4-18]: Stardog deployment options — https://www.stardog.com/deployment/ — accessed 2026-12-11
[^vg4-19]: Stardog Docker install — https://docs.stardog.com/install-stardog/server/docker — accessed 2026-12-11
[^vg4-20]: GraphDB Enterprise Edition (ARM) on AWS Marketplace — https://aws.amazon.com/marketplace/pp/prodview-olwenuewg35g2 — accessed 2026-12-11
[^vg4-21]: Graphwise GraphDB product page — https://graphwise.ai/components/graphdb/ — accessed 2026-12-11
[^vg4-22]: ontotext/graphdb tags on Docker Hub — https://hub.docker.com/r/ontotext/graphdb/tags — accessed 2026-12-11
[^vg4-23]: GraphDB 11.0 requirements — https://graphdb.ontotext.com/documentation/11.0/requirements.html — accessed 2026-12-11
[^vg4-24]: FalkorDB cluster operations — https://docs.falkordb.com/operations/cluster — accessed 2026-12-11
[^vg4-25]: FalkorDB graph size calculator — https://falkordb.com/graph-database-graph-size-calculator/ — accessed 2026-12-11
[^vg4-26]: JanusGraph home page — https://janusgraph.org/ — accessed 2026-12-11
[^vg4-27]: ArcadeDB High Availability concepts — https://docs.arcadedb.com/arcadedb/concepts/high-availability — accessed 2026-12-11
[^vg4-28]: FalkorDB Cloud docs — https://docs.falkordb.com/cloud/ — accessed 2026-12-11
[^vg4-29]: JanusGraph GitHub organisation repositories — https://github.com/JanusGraph — accessed 2026-12-11
[^vg4-30]: ArcadeDB Kubernetes how-to — https://docs.arcadedb.com/arcadedb/how-to/operations/kubernetes — accessed 2026-12-11
[^vg4-31]: ArcadeDB home page — https://arcadedb.com/ — accessed 2026-12-11
[^vg4-32]: ArcadeDB requirements — https://docs.arcadedb.com/arcadedb/reference/requirements — accessed 2026-12-11
[^vg5-1]: ehgraph wiki, Embedding.md (Upgrades and rollbacks) — ~/projects/ehgraph-wiki-sync/Embedding.md — accessed 2026-12-11
[^vg5-2]: ehgraph wiki, Lifecycle-Playbooks.md — ~/projects/ehgraph-wiki-sync/Lifecycle-Playbooks.md — accessed 2026-12-11
[^vg5-3]: Azure Cosmos DB, Periodic backup and restore introduction — https://learn.microsoft.com/en-us/azure/cosmos-db/periodic-backup-restore-introduction — accessed 2026-12-11
[^vg5-4]: Azure Cosmos DB, Continuous backup with point-in-time restore — https://learn.microsoft.com/en-us/azure/cosmos-db/continuous-backup-restore-introduction — accessed 2026-12-11
[^vg5-5]: Azure Cosmos DB, Monitoring data reference — https://learn.microsoft.com/en-us/azure/cosmos-db/monitor-reference — accessed 2026-12-11
[^vg5-6]: Amazon Neptune, Backing up and restoring a DB cluster — https://docs.aws.amazon.com/neptune/latest/userguide/backup-restore.html — accessed 2026-12-11
[^vg5-7]: Amazon Neptune, Managing engine updates — https://docs.aws.amazon.com/neptune/latest/userguide/engine-maintenance-management.html — accessed 2026-12-11
[^vg5-8]: Amazon Neptune, Monitoring using Amazon CloudWatch — https://docs.aws.amazon.com/neptune/latest/userguide/cloudwatch.html — accessed 2026-12-11
[^vg5-9]: Memgraph, Backup and restore — https://memgraph.com/docs/database-management/backup-and-restore — accessed 2026-12-11
[^vg5-10]: AWS Marketplace, Memgraph Enterprise — https://aws.amazon.com/marketplace/pp/prodview-aoojxaibwv73e — accessed 2026-12-11
[^vg5-11]: FalkorDB, Managing FalkorDB on Kubernetes with KubeBlocks — https://docs.falkordb.com/operations/kubeblocks — accessed 2026-12-11
[^vg5-12]: FalkorDB Cloud, Monitoring Dashboard — https://docs.falkordb.com/cloud/operations/monitoring-dashboard — accessed 2026-12-11
[^vg5-13]: FalkorDB Cloud documentation — https://docs.falkordb.com/cloud/ — accessed 2026-12-11
[^vg5-14]: AWS Marketplace, FalkorDB Cloud — https://aws.amazon.com/marketplace/pp/prodview-hefmyw6peybmc — accessed 2026-12-11
[^vg5-15]: AWS Marketplace, FalkorDB Enterprise — https://aws.amazon.com/marketplace/pp/prodview-sgm6zzleeofms — accessed 2026-12-11
[^vg5-16]: Microsoft Marketplace, FalkorDB — https://marketplace.microsoft.com/en-us/product/falkordb.falkordb001 — accessed 2026-12-11
[^vg5-17]: Stardog, Server backup and restore — https://docs.stardog.com/operating-stardog/server-administration/backup-and-restore — accessed 2026-12-11
[^vg5-18]: Stardog, Database backup and restore — https://docs.stardog.com/operating-stardog/database-administration/backup-and-restore — accessed 2026-12-11
[^vg5-19]: Stardog, Upgrading the Server — https://docs.stardog.com/operating-stardog/server-administration/upgrading-the-server — accessed 2026-12-11
[^vg5-20]: Stardog, Server Monitoring — https://docs.stardog.com/operating-stardog/server-administration/server-monitoring — accessed 2026-12-11
[^vg5-21]: Stardog, Deployment options — https://www.stardog.com/deployment/ — accessed 2026-12-11
[^vg5-22]: AWS Marketplace, Stardog Enterprise Knowledge Graph Platform — https://aws.amazon.com/marketplace/pp/prodview-ulfm6fel7xgjq — accessed 2026-12-11
[^vg5-23]: Stardog, AWS Marketplace setup — https://docs.stardog.com/install-stardog/server/aws-marketplace — accessed 2026-12-11
[^vg5-24]: Stardog, Azure Marketplace setup — https://docs.stardog.com/install-stardog/server/azure-marketplace — accessed 2026-12-11
[^vg5-25]: TigerGraph 4.3, Backup and Restore — https://www.tigergraph.com/docs/tigergraph-server/current/backup-and-restore/ — accessed 2026-12-11
[^vg5-26]: TigerGraph 4.3, Upgrading an Existing Installation — https://www.tigergraph.com/docs/tigergraph-server/current/installation/upgrade — accessed 2026-12-11
[^vg5-27]: TigerGraph, RESTPP and Informant Built-in Endpoints — https://www.tigergraph.com/docs/tigergraph-server/current/API/built-in-endpoints — accessed 2026-12-11
[^vg5-28]: TigerGraph Operator, Monitor with Prometheus and Grafana — https://github.com/tigergraph/ecosys/blob/master/k8s/docs/05-monitor/tigergraph-monitor-with-prometheus-grafana.md — accessed 2026-12-11
[^vg5-29]: TigerGraph Savanna FAQs — https://www.tigergraph.com/docs/savanna/main/resources/faqs — accessed 2026-12-11
[^vg5-30]: AWS Marketplace, TigerGraph Savanna — https://aws.amazon.com/marketplace/pp/prodview-txouq7rtexndc — accessed 2026-12-11
[^vg5-31]: AWS Marketplace, TigerGraph Cloud Classic — https://aws.amazon.com/marketplace/pp/prodview-5rpjtqdqixmds — accessed 2026-12-11
[^vg5-32]: Azure Marketplace, TigerGraph Cloud — https://azuremarketplace.microsoft.com/en-us/marketplace/apps/tigergraph.tigergraph-cloud — accessed 2026-12-11
[^vg5-33]: NebulaGraph 3.8.0, Query NebulaGraph metrics — https://docs.nebula-graph.io/3.8.0/6.monitor-and-metrics/1.query-performance-metrics/ — accessed 2026-12-11
[^vg5-34]: NebulaGraph 3.8.0, What is NebulaGraph Dashboard Community Edition — https://docs.nebula-graph.io/3.8.0/nebula-dashboard/1.what-is-dashboard/ — accessed 2026-12-11
[^vg5-35]: NebulaGraph Cloud — https://nebula-graph.io/nebulagraph-cloud — accessed 2026-12-11
[^vg5-36]: AWS Marketplace, NebulaGraph Cloud — https://aws.amazon.com/marketplace/pp/prodview-wctboqxrwqkjy — accessed 2026-12-11
[^vg5-37]: AWS Marketplace, NebulaGraph Enterprise — https://aws.amazon.com/marketplace/pp/prodview-kvpxjh5b4dfno — accessed 2026-12-11
[^vg5-38]: Azure Marketplace, Nebula Graph Cloud — https://azuremarketplace.microsoft.com/en-us/marketplace/apps/vesoftcompanylimited1625556994617.nebula_graph_cloud — accessed 2026-12-11
[^vg5-39]: NebulaGraph 3.8.0, Storage Service — https://docs.nebula-graph.io/3.8.0/1.introduction/3.nebula-graph-architecture/4.storage-service/ — accessed 2026-12-11
[^vg5-40]: NebulaGraph 3.8.0, CREATE SPACE — https://docs.nebula-graph.io/3.8.0/3.ngql-guide/9.space-statements/1.create-space/ — accessed 2026-12-11
[^vg5-41]: JanusGraph GitHub repositories — https://github.com/orgs/JanusGraph/repositories — accessed 2026-12-11
[^vg5-42]: JanusGraph, Failure & Recovery — https://docs.janusgraph.org/operations/recovery/ — accessed 2026-12-11
[^vg5-43]: ArcadeDB, Running ArcadeDB on Kubernetes — https://docs.arcadedb.com/arcadedb/how-to/operations/kubernetes — accessed 2026-12-11
[^vg5-44]: ArcadeDB, Backup — https://docs.arcadedb.com/arcadedb/how-to/operations/backup — accessed 2026-12-11
[^vg5-45]: ArcadeDB, Upgrade ArcadeDB — https://docs.arcadedb.com/arcadedb/how-to/operations/upgrade — accessed 2026-12-11
[^vg5-46]: ArcadeDB, Monitoring — https://docs.arcadedb.com/arcadedb/how-to/operations/monitoring — accessed 2026-12-11
[^vg5-47]: AWS Marketplace, ArcadeDB Community Edition (x86_64) — https://aws.amazon.com/marketplace/pp/prodview-sweps2e65ru3i — accessed 2026-12-11
[^vg5-48]: AWS Marketplace, ArcadeDB Community Edition (arm64) — https://aws.amazon.com/marketplace/pp/prodview-nv32aps7bkclw — accessed 2026-12-11
[^vg5-49]: GraphDB 11.5, Backup and restore — https://graphdb.ontotext.com/documentation/11.5/backup-and-restore.html — accessed 2026-12-11
[^vg5-50]: GraphDB 11.5, Migrating GraphDB configurations — https://graphdb.ontotext.com/documentation/11.5/migrating-graphdb-configurations.html — accessed 2026-12-11
[^vg5-51]: GraphDB 11.5, System monitoring — https://graphdb.ontotext.com/documentation/11.5/system-monitoring.html — accessed 2026-12-11
[^vg5-52]: AWS Marketplace, GraphDB Managed Evaluation — https://aws.amazon.com/marketplace/pp/prodview-es5xupioynhd4 — accessed 2026-12-11
[^vg5-53]: AWS Marketplace, GraphDB Enterprise Edition (x86) — https://aws.amazon.com/marketplace/pp/prodview-kp53t5cg2jciq — accessed 2026-12-11
[^vg5-54]: Azure Marketplace, GraphDB Enterprise 12-core cluster — https://azuremarketplace.microsoft.com/en-us/marketplace/apps/ontotextad1692361256062.graphdb_enterprise_12_core_cluster — accessed 2026-12-11
[^vg6-1]: Memgraph BSL licence file (master) — https://github.com/memgraph/memgraph/blob/master/licenses/BSL.txt — accessed 2026-12-11
[^vg6-2]: Memgraph, Enterprise-ready features — https://memgraph.com/blog/enterprise-ready — accessed 2026-12-11
[^vg6-3]: Memgraph docs, Backup and restore — https://memgraph.com/docs/database-management/backup-and-restore — accessed 2026-12-11
[^vg6-4]: Memgraph pricing — https://memgraph.com/pricing — accessed 2026-12-11
[^vg6-5]: FalkorDB pricing — https://www.falkordb.com/pricing/ — accessed 2026-12-11
[^vg6-6]: FalkorDB docs, Enterprise monitoring — https://docs.falkordb.com/enterprise/operations/monitoring — accessed 2026-12-11
[^vg6-7]: Neo4j Aura docs, Billing dimensions — https://neo4j.com/docs/aura/billing/billing-dimensions/ — accessed 2026-12-11
[^vg6-8]: TigerGraph pricing — https://www.tigergraph.com/pricing/ — accessed 2026-12-11
[^vg6-9]: TigerGraph Savanna docs, Pricing — https://www.tigergraph.com/docs/savanna/main/overview/pricing — accessed 2026-12-11
[^vg6-10]: TigerGraph GSQL reference 4.2, Query modes — https://www.tigergraph.com/docs/gsql-ref/4.2/querying/query-modes — accessed 2026-12-11
[^vg6-11]: LDBC SNB Interactive audited results — https://ldbcouncil.org/benchmarks/snb/interactive/ — accessed 2026-12-11
[^vg6-12]: LDBC SNB BI audited results — https://ldbcouncil.org/benchmarks/snb/bi/ — accessed 2026-12-11
[^vg6-13]: Neo4j AuraDB product page — https://neo4j.com/product/auradb/ — accessed 2026-12-11
[^vg6-14]: JanusGraph docs, Failure & Recovery — https://docs.janusgraph.org/operations/recovery/ — accessed 2026-12-11
[^vg6-15]: Apache TinkerPop Gremlin Server Settings javadoc 3.8.2 — https://tinkerpop.apache.org/javadocs/3.8.2/full/org/apache/tinkerpop/gremlin/server/Settings.html — accessed 2026-12-11
[^vg6-17]: Graphwise Trust Center — https://trust.graphwise.ai/ — accessed 2026-12-11
[^vg6-18]: Amazon Neptune Service Level Agreement — https://aws.amazon.com/neptune/sla/ — accessed 2026-12-11
[^vg6-19]: Azure Cosmos DB, Distribute data globally — https://learn.microsoft.com/en-us/azure/cosmos-db/distribute-data-globally — accessed 2026-12-11
[^vg6-20]: Azure Cosmos DB for Apache Gremlin overview — https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/overview — accessed 2026-12-11
[^vg6-21]: Azure reliability guide, Cosmos DB for NoSQL — https://learn.microsoft.com/en-us/azure/reliability/reliability-cosmos-db — accessed 2026-12-11
[^vg6-22]: Azure Cosmos DB FAQ (data-plane RBAC) — https://learn.microsoft.com/en-us/azure/cosmos-db/faq — accessed 2026-12-11
[^vg6-23]: Azure Cosmos DB for Apache Gremlin, Response headers (x-ms-total-request-charge) — https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/headers — accessed 2026-12-11
[^vg6-24]: Azure Cosmos DB, Periodic backup and restore — https://learn.microsoft.com/en-us/azure/cosmos-db/periodic-backup-restore-introduction — accessed 2026-12-11
[^vg6-25]: Azure Cosmos DB for Apache Gremlin, Partitioning — https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/partitioning — accessed 2026-12-11
[^vg6-26]: Azure Cosmos DB, Continuous backup introduction — https://learn.microsoft.com/en-us/azure/cosmos-db/continuous-backup-restore-introduction — accessed 2026-12-11
[^vg6-27]: ArcadeDB docs, Settings reference — https://docs.arcadedb.com/arcadedb/reference/settings — accessed 2026-12-11
[^vg6-28]: ArcadeDB docs, High availability — https://docs.arcadedb.com/arcadedb/concepts/high-availability — accessed 2026-12-11
[^vg6-29]: ArcadeDB docs, Kubernetes — https://docs.arcadedb.com/arcadedb/how-to/operations/kubernetes — accessed 2026-12-11
[^vg6-30]: ArcadeDB docs, Monitoring — https://docs.arcadedb.com/arcadedb/how-to/operations/monitoring — accessed 2026-12-11
[^vg6-31]: NebulaGraph docs, What is BR — https://docs.nebula-graph.io/3.8.0/backup-and-restore/nebula-br/1.what-is-br/ — accessed 2026-12-11
[^vg6-32]: NebulaGraph docs, Data security, SSL encryption — https://docs.nebula-graph.io/3.8.0/7.data-security/4.ssl — accessed 2026-12-11
[^vg6-33]: ArcadeDB GitHub issue #1749, Fully support for Encryption at REST — https://github.com/ArcadeData/arcadedb/issues/1749 — accessed 2026-12-11

## 9. References

All URLs were accessed in December 2026. ehgraph references point to the public repository and wiki; facts were read from a local checkout of the repository and of the wiki.

**TigerGraph**

1. TigerGraph 4.2 release notes — https://www.tigergraph.com/docs/tigergraph-server/4.2/release-notes/
2. TigerGraph 4.3 release notes — https://tigergraph.com/docs/tigergraph-server/4.3/release-notes/
3. TigerGraph comparison of editions (4.2) — https://www.tigergraph.com/docs/tigergraph-server/4.2/intro/comparison-of-editions
4. TigerGraph transactions and ACID — https://www.tigergraph.com/docs/tigergraph-server/4.2/intro/transaction-and-acid
5. TigerGraph internal architecture — https://www.tigergraph.com/docs/tigergraph-server/4.2/intro/internal-architecture
6. TigerGraph HA / replication and partitioning — https://docs.tigergraph.com/tigergraph-server/current/ha/
7. TigerGraph repartition a cluster — https://www.tigergraph.com/docs/tigergraph-server/4.3/cluster-and-ha-management/repartition-a-cluster
8. LDBC SNB Business Intelligence audited results — https://ldbcouncil.org/benchmarks/snb/bi/
9. TigerGraph benchmark page (vendor-published) — https://www.tigergraph.com/benchmark/
10. TigerGraph license agreement (Community Edition; updated 5 March 2026; Section 3, item 8 "Benchmark Testing") — https://www.tigergraph.com/license-agreement/
11. TigerGraph HA overview — https://www.tigergraph.com/docs/tigergraph-server/4.2/cluster-and-ha-management/ha-overview
12. TigerGraph backup and restore — https://www.tigergraph.com/docs/tigergraph-server/4.2/backup-and-restore/
13. TigerGraph point-in-time restore — https://www.tigergraph.com/docs/tigergraph-server/4.2/backup-and-restore/point-in-time-restore
14. TigerGraph cross-region replication — https://www.tigergraph.com/docs/tigergraph-server/4.2/cluster-and-ha-management/crr-index
15. TigerGraph user access management — https://www.tigergraph.com/docs/tigergraph-server/4.2/user-access/
16. TigerGraph encrypting data at rest — https://www.tigergraph.com/docs/tigergraph-server/4.2/security/encrypting-data-at-rest
17. TigerGraph audit log — https://tigergraph.com/docs/tigergraph-server/4.2/troubleshooting/audit-log
18. TigerGraph compliance — https://tigergraph.com/compliance/
19. TigerGraph Kubernetes Operator (ecosys/k8s) — https://github.com/tigergraph/ecosys/tree/master/k8s
20. TigerGraph Savanna FAQs — https://tigergraph.com/docs/savanna/main/resources/faqs
21. TigerGraph Savanna quota policy — https://www.tigergraph.com/docs/savanna/main/resources/quota_policy
22. TigerGraph load from Spark DataFrame — https://www.tigergraph.com/docs/tigergraph-server/4.2/data-loading/load-from-spark-dataframe
23. TigerGraph GraphRAG — https://github.com/tigergraph/graphrag
24. LDBC SNB Interactive audited results — https://ldbcouncil.org/benchmarks/snb/interactive/

**NebulaGraph**

25. NebulaGraph releases (GitHub) — https://github.com/vesoft-inc/nebula/releases
26. NebulaGraph Enterprise v5.2 announcement — https://www.download.nebula-graph.io/posts/NebulaGraph_Enterprise_v5.2_Powers_the_Next_Generation_of_AI_Applications
27. What is NebulaGraph (3.8.0) — https://docs.nebula-graph.io/3.8.0/1.introduction/1.what-is-nebula-graph/
28. nGQL overview (3.8.0) — https://docs.nebula-graph.io/3.8.0/3.ngql-guide/1.nGQL-overview/1.overview/
29. NebulaGraph Enterprise 5.0 GA announcement — https://www.download.nebula-graph.io/posts/enterprise_5.0_GA_announcement
30. NebulaGraph pricing / editions — https://www.nebula-graph.io/pricing
31. NebulaGraph architecture overview — https://docs.nebula-graph.io/3.8.0/1.introduction/3.nebula-graph-architecture/1.architecture-overview/
32. NebulaGraph storage service — https://docs.nebula-graph.io/3.8.0/1.introduction/3.nebula-graph-architecture/4.storage-service/
33. NebulaGraph CREATE SPACE — https://docs.nebula-graph.io/3.8.0/3.ngql-guide/9.space-statements/1.create-space/
34. NebulaGraph 3.5.0 benchmark report (vendor-published) — https://www.nebula-graph.io/posts/nebulagraph-benchmark-3.5.0
35. NebulaGraph BR (backup & restore) — https://docs.nebula-graph.io/3.8.0/backup-and-restore/nebula-br/1.what-is-br/
36. NebulaGraph Enterprise features — https://www.download.nebula-graph.io/enterprise
37. NebulaGraph built-in roles — https://docs.nebula-graph.io/3.8.0/7.data-security/1.authentication/3.role-list/
38. NebulaGraph LDAP authentication (Enterprise) — https://docs.nebula-graph.io/3.5.0/7.data-security/1.authentication/4.ldap/
39. NebulaGraph SSL/TLS — https://docs.nebula-graph.io/3.8.0/7.data-security/4.ssl/
40. NebulaGraph Operator — https://github.com/vesoft-inc/nebula-operator
41. nebula-stats-exporter — https://github.com/vesoft-inc/nebula-stats-exporter
42. NebulaGraph repository (Apache 2.0) — https://github.com/vesoft-inc/nebula
43. NebulaGraph Enterprise on AWS Marketplace — https://aws.amazon.com/marketplace/pp/prodview-kvpxjh5b4dfno
44. NebulaGraph Cloud latest version — https://www.download.nebula-graph.io/posts/NebulaGraph_Cloud_Latest_Version
45. NebulaGraph Algorithm — https://docs.nebula-graph.io/3.8.0/graph-computing/nebula-algorithm/

**Neo4j**

46. Neo4j 2026.10.2 release notes — https://neo4j.com/release-notes/database/neo4j-2026-10-2/
47. Cypher GQL conformance — https://neo4j.com/docs/cypher-manual/current/appendix/gql-conformance/
48. Neo4j Operations Manual: introduction (editions) — https://neo4j.com/docs/operations-manual/current/introduction/
49. Neo4j store formats — https://neo4j.com/docs/operations-manual/current/database-internals/store-formats/
50. Neo4j clustering introduction — https://neo4j.com/docs/operations-manual/current/clustering/introduction/
51. Neo4j composite databases — https://neo4j.com/docs/operations-manual/current/scalability/composite-databases/concepts/
52. Neo4j sharded property databases (Infinigraph) — https://neo4j.com/docs/operations-manual/current/scalability/sharded-property-databases/overview/
53. Neo4j backup and restore — https://neo4j.com/docs/operations-manual/current/backup-restore/
54. Neo4j restore a backup (point in time) — https://neo4j.com/docs/operations-manual/current/backup-restore/restore-backup/
55. Neo4j pricing — https://neo4j.com/pricing/
56. Neo4j authentication and authorization — https://neo4j.com/docs/operations-manual/current/authentication-authorization/
57. Neo4j manage privileges — https://neo4j.com/docs/operations-manual/current/authentication-authorization/manage-privileges/
58. Neo4j logging — https://neo4j.com/docs/operations-manual/current/monitoring/logging/
59. Neo4j Aura encryption — https://neo4j.com/docs/aura/security/encryption/
60. Neo4j Trust Center — https://trust.neo4j.com/
61. Neo4j Helm charts — https://github.com/neo4j/helm-charts
62. Neo4j metrics expose — https://neo4j.com/docs/operations-manual/current/monitoring/metrics/expose/
63. Neo4j in-place rolling upgrade (2025–2026) — https://neo4j.com/docs/upgrade-migration-guide/current/version-2025-2026/upgrade/in-place-rolling/
64. Neo4j Graph Data Science introduction — https://neo4j.com/docs/graph-data-science/current/introduction/
65. Neo4j vector indexes — https://neo4j.com/docs/cypher-manual/current/indexes/semantic-indexes/vector-indexes/
66. Neo4j Connector for Kafka — https://neo4j.com/labs/kafka/current/
67. Neo4j GraphRAG for Python — https://github.com/neo4j/neo4j-graphrag-python
68. Neo4j Aura tiers and limits — https://neo4j.com/docs/aura/products-tiers-and-limits/
69. Neo4j 2026.05.0 release notes — https://neo4j.com/release-notes/database/neo4j-2026-05-0/

**Memgraph**

70. Memgraph release notes — https://memgraph.com/docs/release-notes
71. Memgraph differences in Cypher implementations — https://memgraph.com/docs/querying/differences-in-cypher-implementations
72. Memgraph advanced algorithms (MAGE) — https://memgraph.com/docs/advanced-algorithms
73. Memgraph storage modes and memory usage — https://memgraph.com/docs/fundamentals/storage-memory-usage
74. Memgraph replication — https://memgraph.com/docs/clustering/replication
75. Memgraph Enterprise features — https://memgraph.com/docs/database-management/enabling-memgraph-enterprise
76. Memgraph benchmark (vendor-published) — https://memgraph.com/benchmark
77. Memgraph vs Neo4j performance comparison, 2022 (vendor-published) — https://memgraph.com/blog/memgraph-vs-neo4j-performance-nchmark-comparison
78. How Memgraph high availability works — https://memgraph.com/docs/clustering/high-availability/how-high-availability-works
79. Memgraph high availability — https://memgraph.com/docs/clustering/high-availability
80. Memgraph backup and restore — https://memgraph.com/docs/database-management/backup-and-restore
81. Memgraph authentication and authorization — https://memgraph.com/docs/database-management/authentication-and-authorization
82. Memgraph SSL encryption — https://memgraph.com/docs/database-management/ssl-encryption
83. Memgraph Helm charts — https://github.com/memgraph/helm-charts
84. Memgraph monitoring — https://memgraph.com/docs/database-management/monitoring
85. Memgraph BSL 1.1 licence text — https://raw.githubusercontent.com/memgraph/memgraph/master/licenses/BSL.txt
86. Memgraph pricing — https://memgraph.com/pricing
87. Memgraph Cloud — https://memgraph.com/docs/memgraph-cloud/
88. Memgraph write-speed comparison, 2024 (vendor-published) — https://memgraph.com/blog/memgraph-or-neo4j-analyzing-write-speed-performance

**FalkorDB**

89. FalkorDB releases — https://github.com/FalkorDB/FalkorDB/releases
90. FalkorDB design — https://docs.falkordb.com/design.md
91. FalkorDB Cypher known limitations — https://docs.falkordb.com/cypher/known-limitations
92. FalkorDB replication — https://docs.falkordb.com/operations/replication.md
93. FalkorDB cluster — https://docs.falkordb.com/operations/cluster.md
94. FalkorDB vs Neo4j benchmark (vendor-published) — https://www.falkordb.com/blog/graph-database-performance-benchmarks-falkordb-vs-neo4j/
95. FalkorDB homepage (vendor claims) — https://www.falkordb.com/
96. FalkorDB durability — https://docs.falkordb.com/operations/durability
97. FalkorDB ACL — https://docs.falkordb.com/commands/acl
98. FalkorDB Cloud plans — https://www.falkordb.com/plans/
99. FalkorDB SOC 2 Type II announcement — https://www.falkordb.com/news-updates/soc2-type-2-certification/
100. FalkorDB Kubernetes support — https://docs.falkordb.com/operations/k8s-support.md
101. FalkorDB on KubeBlocks — https://docs.falkordb.com/operations/kubeblocks.md
102. FalkorDB license — https://docs.falkordb.com/references/license.md
103. FalkorDB GraphRAG SDK — https://docs.falkordb.com/graphrag/index.md
104. FalkorDB Bolt support — https://docs.falkordb.com/integration/bolt-support.md

**Stardog**

105. Stardog platform release notes — https://docs.stardog.com/release-notes/stardog-platform
106. Stardog virtual graphs — https://docs.stardog.com/virtual-graphs/
107. Stardog inference engine — https://docs.stardog.com/inference-engine/
108. Stardog Voicebox — https://docs.stardog.com/voicebox/
109. Stardog high availability cluster — https://docs.stardog.com/high-availability-cluster/
110. Stardog geo replica nodes — https://docs.stardog.com/high-availability-cluster/operating-the-cluster/geo-replica-nodes
111. Stardog loading a million triples per second (vendor-published) — https://stardog.com/labs/blog/loading-a-million-triples-per-second-on-commodity-hardware/
112. Stardog backup and restore — https://docs.stardog.com/operating-stardog/server-administration/backup-and-restore
113. Stardog pricing — https://www.stardog.com/pricing/
114. Stardog security — https://docs.stardog.com/operating-stardog/security/
115. Stardog compliance — https://www.stardog.com/trust-security-center/compliance/
116. kube-stardog-stack Helm chart — https://github.com/stardog-oss/kube-stardog-stack
117. Stardog server monitoring — https://docs.stardog.com/operating-stardog/server-administration/server-monitoring
118. Stardog Free license agreement (Sections 1 and 3(b)) — https://www.stardog.com/legal/stardog-free/
119. Stardog get started (Cloud Free) — https://www.stardog.com/get-started/
120. Stardog license request — https://www.stardog.com/license-request

**GraphDB**

121. GraphDB 11.5 release notes — https://graphdb.ontotext.com/documentation/11.5/release-notes.html
122. Graphwise announcement of GraphDB 12 (2026-12-02) — https://graphwise.ai/news/graphwise-launches-major-upgrades-across-its-context-platform-to-help-enterprises-scale-reliable-hallucination-free-ai/
123. GraphDB product page (editions) — https://graphwise.ai/components/graphdb/
124. GraphDB cluster basics — https://graphdb.ontotext.com/documentation/11.5/cluster-basics.html
125. GraphDB multi-region cluster availability — https://graphdb.ontotext.com/documentation/11.5/multi-region-cluster-availability.html
126. GraphDB benchmarks (vendor-published) — https://graphdb.ontotext.com/documentation/11.5/benchmark.html
127. GraphDB backup and restore — https://graphdb.ontotext.com/documentation/11.5/backup-and-restore.html
128. GraphDB security — https://graphdb.ontotext.com/documentation/11.5/security.html
129. GraphDB fine-grained access control — https://graphdb.ontotext.com/documentation/11.5/fine-grained-access-control.html
130. GraphDB licensing — https://graphdb.ontotext.com/documentation/11.5/licensing.html
131. GraphDB encryption — https://graphdb.ontotext.com/documentation/11.5/encryption.html
132. Graphwise Trust Center — https://graphwise.ai/trust-center/
133. GraphDB Helm chart — https://github.com/Ontotext-AD/graphdb-helm
134. GraphDB connectors — https://graphdb.ontotext.com/documentation/11.5/connectors.html
135. GraphDB Talk to Your Graph — https://graphdb.ontotext.com/documentation/11.5/talk-to-graph.html
136. GraphDB GraphQL — https://graphdb.ontotext.com/documentation/11.5/graphql.html

**JanusGraph**

137. JanusGraph releases — https://github.com/JanusGraph/janusgraph/releases
138. JanusGraph changelog — https://docs.janusgraph.org/changelog/
139. JanusGraph documentation — https://docs.janusgraph.org/
140. JanusGraph storage backends — https://docs.janusgraph.org/storage-backend/
141. JanusGraph partitioning — https://docs.janusgraph.org/advanced-topics/partitioning/
142. Performance evaluation of JanusGraph backends, 2017 (published by ScyllaDB, storage vendor) — https://www.scylladb.com/2017/12/21/performance-evaluation-scylla-4-janusgraph/
143. JanusGraph Cassandra backend — https://docs.janusgraph.org/storage-backend/cassandra/
144. JanusGraph eventual consistency — https://docs.janusgraph.org/advanced-topics/eventual-consistency/
145. JanusGraph failure and recovery — https://docs.janusgraph.org/operations/recovery/
146. JanusGraph Server — https://docs.janusgraph.org/operations/server/
147. Apache TinkerPop reference: authorization — https://tinkerpop.apache.org/docs/current/reference/#authorization
148. JanusGraph monitoring — https://docs.janusgraph.org/operations/monitoring/
149. JanusGraph licence — https://github.com/JanusGraph/janusgraph/blob/master/LICENSE.txt
150. JanusGraph with Hadoop/Spark — https://docs.janusgraph.org/advanced-topics/hadoop/
151. Running JanusGraph with Bigtable — https://cloud.google.com/bigtable/docs/running-janusgraph-with-bigtable
152. JanusGraph technical limitations — https://docs.janusgraph.org/advanced-topics/technical-limitations/

**ArcadeDB**

153. ArcadeDB releases — https://github.com/ArcadeData/arcadedb/releases
154. ArcadeDB documentation — https://docs.arcadedb.com/arcadedb/
155. ArcadeDB API and integration — https://docs.arcadedb.com/arcadedb/api-integration
156. ArcadeDB homepage (vendor claims) — https://arcadedb.com/
157. ArcadeDB high availability concepts — https://docs.arcadedb.com/arcadedb/concepts/high-availability
158. ArcadeDB HA operations — https://docs.arcadedb.com/arcadedb/how-to/operations/ha
159. ArcadeDB benchmarks (vendor-published) — https://arcadedb.com/benchmarks.html
160. ArcadeDB backup — https://docs.arcadedb.com/arcadedb/how-to/operations/backup
161. ArcadeDB groups and permissions — https://docs.arcadedb.com/arcadedb/how-to/operations/groups
162. ArcadeDB Helm chart — https://github.com/ArcadeData/arcadedb-helm
163. ArcadeDB monitoring — https://docs.arcadedb.com/arcadedb/how-to/operations/monitoring
164. ArcadeDB pricing / support — https://arcadedb.com/pricing.html
165. ArcadeDB vector search — https://docs.arcadedb.com/arcadedb/concepts/vector-search
166. ArcadeDB repository (Apache 2.0) — https://github.com/ArcadeData/arcadedb
167. Independent comparative preprint including ArcadeDB (arXiv) — https://arxiv.org/pdf/2611.07971

**Azure Cosmos DB for Apache Gremlin**

168. Cosmos DB for Apache Gremlin overview (with guidance banner) — https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/introduction
169. Graph in Microsoft Fabric overview — https://learn.microsoft.com/en-us/fabric/graph/overview
170. Cosmos DB Gremlin support and compatibility — https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/support
171. Cosmos DB Gremlin partitioning — https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/partitioning
172. Cosmos DB service quotas and limits — https://learn.microsoft.com/en-us/azure/cosmos-db/concepts-limits
173. Cosmos DB Gremlin limits — https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/limits
174. Cosmos DB overview — https://learn.microsoft.com/en-us/azure/cosmos-db/overview
175. Cosmos DB pricing (standard provisioned) — https://azure.microsoft.com/en-us/pricing/details/cosmos-db/standard-provisioned/
176. Cosmos DB Gremlin regional endpoints — https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/use-regional-endpoints
177. Reliability in Azure Cosmos DB — https://learn.microsoft.com/en-us/azure/reliability/reliability-cosmos-db
178. Cosmos DB continuous backup and point-in-time restore — https://learn.microsoft.com/en-us/azure/cosmos-db/continuous-backup-restore-introduction
179. Cosmos DB Gremlin security — https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/security
180. Cosmos DB Gremlin diagnostic queries — https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/diagnostic-queries
181. Azure services in FedRAMP audit scope — https://learn.microsoft.com/en-us/azure/azure-government/compliance/azure-services-in-fedramp-auditscope
182. Cosmos DB emulator — https://learn.microsoft.com/en-us/azure/cosmos-db/emulator
183. Cosmos DB Gremlin bulk executor (.NET) — https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/bulk-executor-dotnet
184. Cosmos DB multi-region writes — https://learn.microsoft.com/en-us/azure/cosmos-db/multi-region-writes

**Amazon Neptune**

185. What is Amazon Neptune — https://docs.aws.amazon.com/neptune/latest/userguide/intro.html
186. Neptune engine releases — https://docs.aws.amazon.com/neptune/latest/userguide/engine-releases.html
187. Neptune Gremlin implementation differences — https://docs.aws.amazon.com/neptune/latest/userguide/access-graph-gremlin-differences.html
188. What is Neptune Analytics — https://docs.aws.amazon.com/neptune-analytics/latest/userguide/what-is-neptune-analytics.html
189. Neptune Serverless — https://docs.aws.amazon.com/neptune/latest/userguide/neptune-serverless.html
190. Neptune limits — https://docs.aws.amazon.com/neptune/latest/userguide/limits.html
191. Neptune Global Database — https://docs.aws.amazon.com/neptune/latest/userguide/neptune-global-database.html
192. Neptune features (vendor claims) — https://aws.amazon.com/neptune/features/
193. Neptune SLA — https://aws.amazon.com/neptune/sla/
194. Neptune fault tolerance — https://docs.aws.amazon.com/neptune/latest/userguide/backup-restore-overview-fault-tolerance.html
195. Neptune backup and restore — https://docs.aws.amazon.com/neptune/latest/userguide/backup-restore.html
196. Neptune Global Database disaster recovery — https://docs.aws.amazon.com/neptune/latest/userguide/neptune-gdb-disaster-recovery.html
197. Neptune IAM authentication — https://docs.aws.amazon.com/neptune/latest/userguide/iam-auth.html
198. Neptune IAM data-access policies — https://docs.aws.amazon.com/neptune/latest/userguide/iam-data-access-policies.html
199. Neptune audit logs — https://docs.aws.amazon.com/neptune/latest/userguide/auditing.html
200. AWS services in scope: SOC — https://aws.amazon.com/compliance/services-in-scope/SOC/
201. AWS HIPAA-eligible services — https://aws.amazon.com/compliance/hipaa-eligible-services-reference/
202. AWS services in scope: FedRAMP — https://aws.amazon.com/compliance/services-in-scope/FedRAMP/
203. Neptune pricing — https://aws.amazon.com/neptune/pricing/
204. Neptune ML — https://docs.aws.amazon.com/neptune/latest/userguide/machine-learning.html
205. Bedrock Knowledge Bases GraphRAG GA (2025) — https://aws.amazon.com/about-aws/whats-new/2025/03/amazon-bedrock-knowledge-bases-graphrag-generally-available
206. Graph Explorer — https://github.com/aws/graph-explorer
207. Neptune Analytics vector index — https://docs.aws.amazon.com/neptune-analytics/latest/userguide/vector-index.html
208. AWS services in scope: PCI DSS — https://aws.amazon.com/compliance/services-in-scope/PCI/

**ehgraph**

209. ehgraph repository (README.md, LICENSE, Cargo.toml, Dockerfile, deploy/, specs/) — https://github.com/noetl/ehgraph
210. ehgraph wiki: Home — https://github.com/noetl/ehgraph/wiki/Home
211. ehgraph wiki: Architecture — https://github.com/noetl/ehgraph/wiki/Architecture
212. ehgraph wiki: Cypher — https://github.com/noetl/ehgraph/wiki/Cypher
213. ehgraph wiki: Transactions — https://github.com/noetl/ehgraph/wiki/Transactions
214. ehgraph wiki: Operations — https://github.com/noetl/ehgraph/wiki/Operations
215. ehgraph wiki: Performance — https://github.com/noetl/ehgraph/wiki/Performance
216. ehgraph wiki: Roadmap — https://github.com/noetl/ehgraph/wiki/Roadmap
217. ehgraph wiki: Backups — https://github.com/noetl/ehgraph/wiki/Backups
218. ehgraph wiki: Embedding — https://github.com/noetl/ehgraph/wiki/Embedding
219. ehgraph wiki: API and MCP — https://github.com/noetl/ehgraph/wiki/API-and-MCP

**Kubernetes and integration**

220. Kubernetes StatefulSets — https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/
221. Kubernetes: assigning pods to nodes (affinity/anti-affinity) — https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/
222. Kubernetes topology spread constraints — https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/
223. Kubernetes: configure a PodDisruptionBudget — https://kubernetes.io/docs/tasks/run-application/configure-pdb/
224. Kubernetes network policies — https://kubernetes.io/docs/concepts/services-networking/network-policies/
225. Kubernetes storage classes — https://kubernetes.io/docs/concepts/storage/storage-classes/
226. Debezium documentation — https://debezium.io/documentation/reference/stable/index.html

**Licence review**

227. Neo4j licence (GPL v3 for Community) — https://github.com/neo4j/neo4j/blob/dev/LICENSE.txt
228. Memgraph Enterprise Licence Agreement (Global Version, 1 January 2026), Section 3.2 — https://github.com/memgraph/memgraph/blob/master/licenses/MEL.pdf
229. GraphDB Free licence agreement, Article 15.3 — https://graphdb.ontotext.com/LICENSE-GraphDB-Free.txt

**LDBC SNB BI audit disclosures (TigerGraph; test sponsor TigerGraph, auditor organisation Pometry)**

230. LDBC SNB BI audit, TigerGraph 3.7.0, SF1000, report date 2022-11-09: full disclosure report — https://ldbcouncil.org/docs/audits/snb/LDBC_SNB_BI_20221109_SF1000_tigergraph.pdf; executive summary — https://ldbcouncil.org/docs/audits/snb/LDBC_SNB_BI_20221109_SF1000_tigergraph-executive_summary.pdf
231. LDBC SNB BI audit, TigerGraph 3.7.0, SF100, report date 2023-04-06: full disclosure report — https://ldbcouncil.org/docs/audits/snb/LDBC_SNB_BI_20230406_SF100_tigergraph.pdf; executive summary — https://ldbcouncil.org/docs/audits/snb/LDBC_SNB_BI_20230406_SF100_tigergraph-executive_summary.pdf
232. LDBC SNB BI audit, TigerGraph 3.7.0, SF1000, report date 2023-04-06: full disclosure report — https://ldbcouncil.org/docs/audits/snb/LDBC_SNB_BI_20230406_SF1000_tigergraph.pdf; executive summary — https://ldbcouncil.org/docs/audits/snb/LDBC_SNB_BI_20230406_SF1000_tigergraph-executive_summary.pdf
233. LDBC SNB BI audit, TigerGraph 3.7.0, SF10000, report date 2023-04-06: full disclosure report — https://ldbcouncil.org/docs/audits/snb/LDBC_SNB_BI_20230406_SF10000_tigergraph.pdf; executive summary — https://ldbcouncil.org/docs/audits/snb/LDBC_SNB_BI_20230406_SF10000_tigergraph-executive_summary.pdf
234. LDBC SNB BI audit, TigerGraph 3.7.0, SF1000, report date 2024-10-10: full disclosure report — https://ldbcouncil.org/docs/audits/snb/LDBC_SNB_BI_20241010_SF1000_tigergraph.pdf; executive summary — https://ldbcouncil.org/docs/audits/snb/LDBC_SNB_BI_20241010_SF1000_tigergraph-executive_summary.pdf

**ehgraph issue tracker**

235. ehgraph issue #33, "Bolt: ~40 ms per request (no TCP_NODELAY, multi-write replies)" (closed 2026-12-10 by PR #35, https://github.com/noetl/ehgraph/pull/35) — https://github.com/noetl/ehgraph/issues/33

**Measurement harness and durability defaults**

236. ehgraph graph database benchmark harness, `bench/graph-db-eval/README.md` and result files (pull request #34) — https://github.com/noetl/ehgraph/pull/34
237. Neo4j Operations Manual: database internals and transactional behavior — https://neo4j.com/docs/operations-manual/current/database-internals/
238. Memgraph documentation: data durability — https://memgraph.com/docs/fundamentals/data-durability
239. Memgraph documentation: configuration settings (`--storage-wal-file-flush-every-n-tx`) — https://memgraph.com/docs/database-management/configuration
240. Redis 7.4 self-documented configuration file, `redis.conf` (`appendonly`, `save`, `appendfsync`) — https://raw.githubusercontent.com/redis/redis/7.4/redis.conf
241. Redis documentation: persistence — https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/
242. FalkorDB documentation: Docker — https://docs.falkordb.com/operations/docker
243. NebulaGraph v3.8.0 source, `src/kvstore/wal/FileBasedWal.cpp` (`wal_sync` flag) — https://github.com/vesoft-inc/nebula/blob/v3.8.0/src/kvstore/wal/FileBasedWal.cpp
244. NebulaGraph v3.8.0 source, `src/kvstore/RocksEngineConfig.cpp` (`rocksdb_wal_sync` flag) — https://github.com/vesoft-inc/nebula/blob/v3.8.0/src/kvstore/RocksEngineConfig.cpp

**Added in revision 2 (engine release status; products not covered)**

245. NebulaGraph releases (v3.8.0, source archive dated 2024-05-17) — https://github.com/vesoft-inc/nebula/releases
246. Microsoft Learn: What is graph in Microsoft Fabric? — https://learn.microsoft.com/en-us/fabric/graph/overview
247. Google Cloud: Spanner Graph overview — https://docs.cloud.google.com/spanner/docs/graph/overview
248. Apache AGE: Graph Database for PostgreSQL — https://age.apache.org/
249. Dgraph documentation — https://docs.dgraph.io/
250. Aerospike Graph Service documentation — https://aerospike.com/docs/graph/
251. PuppyGraph — https://www.puppygraph.com/

---

## Appendix A. Reproducing the measurements

The harness, its documentation and the result files behind Section 3 are in the `bench/graph-db-eval/` directory of the ehgraph repository, https://github.com/noetl/ehgraph, added in pull request #34 [236].

- **Requirements.** A Linux host with cgroup v2 and rootless podman, running natively. The harness refuses to run under a VM-backed podman, such as on macOS. No Python packages are needed on the host; the client runs in a container built from the included `Containerfile`.
- **Run.**
  - `./run.sh all S` and `./run.sh all M` run every enabled engine at each size with the default limits (8 CPUs, 8 GiB).
  - `--host-tag` labels results per host.
  - `GDBE_*` environment variables override limits, timeouts and workloads.
- **Report.** `report.py`, run inside the client image, produces `summary.md`, `summary.csv` and the charts used here.
- **Published results.** From revision 6 the result set used here is `bench/graph-db-eval/results-2026-12-13/` [^r6-8]; the previous set, used by revisions 1–5.1 and compared in Section 3.12, is `bench/graph-db-eval/results-2026-12-09/`. Each per-run JSON file records the exact queries, image digests, database version, host details, limits and percentile summaries, so a rerun can be compared field by field. For the 2026-12-09 set, raw per-operation samples are not committed because of their size; `run.sh` regenerates them.
- **Disabled engines.** TigerGraph and GraphDB are disabled in the harness for licence reasons (Section 2.4). They have no adapter and no image.
