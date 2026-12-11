# Graph Database Evaluation — Strategy, Scaling, Performance, HA and Security

| | |
|---|---|
| **Date** | 2026-12-14 |
| **Prepared** | 2026-12-10 |
| **Revised** | 2026-12-11 (revision 3: every point previously marked "not verified" re-checked against live primary sources and replaced with a cited fact or an explicit "not publicly disclosed"; neutral wording throughout. Revision 2 added the executive-summary requirements, licensing, security, scaling, runtime, operations and TCO sections) |
| **Desk research** | Verified against vendor documentation and official sources as of 9–10 December 2026 |
| **Measurements** | Single-node container benchmark on one amd64 and one arm64 host, run 2026-12-09 22:13–23:03 PST (2026-12-10 06:13–07:03 UTC) (Section 3) |

---

## 1. Executive summary

This summary starts with the legally binding licensing picture, then the proposed baseline requirements and weighted scoring, followed by security, scaling, runtime, operations and an illustrative TCO. Section 1.8 gives the overall findings, recommendations and headline measured results. New facts in Sections 1.1–1.7 are cited as footnotes; "not verified" marks claims we could not confirm from a current primary source, and "by quote" marks prices that are not public.

### 1.1 License comparison

**Profiles.** P1 = permissive licence, free to use internally (Apache-2.0, MIT, BSD). P2 = commercial or proprietary: a subscription, a capacity- or node-based licence, managed-service pay-as-you-go, or a $0 proprietary "free" edition with contractual limits. P3 = copyleft or source-available with use restrictions (GPL-3.0, AGPL-3.0, SSPL-1.0, BSL 1.1). One product can fall into more than one profile, depending on the edition.

#### Profile summary

| Profile | Products (edition) | Public pricing |
|---|---|---|
| **P1 permissive** | ehgraph (Apache-2.0) [^lic1]; NebulaGraph open source (Apache-2.0) [^lic19]; ArcadeDB (Apache-2.0, "No enterprise edition") [^lic38][^lic39]; JanusGraph (Apache-2.0 code, CC-BY-4.0 docs) [^lic40] | $0. ArcadeDB sells support subscriptions only [^lic39]. |
| **P2 commercial / proprietary** | Neo4j Enterprise and AuraDB [^lic4]; Memgraph Enterprise [^lic10][^lic11]; NebulaGraph Enterprise and Cloud [^lic20]; FalkorDB Cloud [^lic35]; TigerGraph Enterprise, Savanna and Community ($0) [^lic14][^lic17]; Stardog Enterprise, Cloud and Free ($0, evaluation only) [^lic24][^lic25][^lic27]; GraphDB Enterprise and Free ($0) [^lic29][^lic30][^lic31]; Amazon Neptune (pay-as-you-go) [^lic43]; Azure Cosmos DB for Apache Gremlin (pay-as-you-go) [^lic46] | Published: AuraDB Professional $0.09/GB/hour and Business Critical $0.20/GB/hour [^lic4]. TigerGraph Savanna $45 per GB/month, Business Critical $126 per GB/month [^lic17]. FalkorDB Cloud Startup from $73/1 GB/month, Pro from $350/8 GB/month [^lic35]. Neptune db.r5.large on demand $0.348/hour, storage $0.10/GB-month, I/O $0.20 per million requests, US East (N. Virginia) (pricing-page example; no page date) [^lic43]. Cosmos DB provisioned throughput $0.008 per 100 RU/s per hour, storage $0.25/GB-month, East US (Azure Retail Prices API, effective from 2016-04-01) [^lic46]. **By quote:** Neo4j EE, Memgraph EE (priced by memory capacity), NebulaGraph EE, TigerGraph EE (annual licence priced by data capacity), Stardog, GraphDB, FalkorDB Enterprise [^lic4][^lic11][^lic16][^lic20][^lic27][^lic31][^lic35]. |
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

#### Notes

- **Benchmark-clause outcome.** Free editions that forbid benchmarking or publication: TigerGraph Community (§3.8) and GraphDB Free (Art. 15.3). Stardog Free is evaluation-only. Commercial terms that forbid publication: TigerGraph EE (may run, may not publish), TigerGraph Cloud (no benchmarking), Memgraph EE (§3.2(v)) and Neo4j's online trial (§4(v)). The public Neo4j Software Agreement and Stardog Enterprise Agreement contain no such clause. AWS allows benchmarking with a duty to disclose how to replicate it; Microsoft's clause is reciprocal. None of the open-source licences (Apache-2.0, GPL, AGPL, SSPL, BSL) contains a benchmark clause.
- **Client drivers** are permissive (Apache-2.0 or MIT) for every vendor checked, including the copyleft servers (Neo4j, FalkorDB, Memgraph). Linking an application to a driver therefore does not, on its own, bring the server's copyleft terms into the application [^lic7][^lic36][^lic13].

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
  - P4: lowest 3-hop (1.21 ms) and near-best shortest path (0.54 ms; ArcadeDB 0.53 ms) with durable writes (0.80 ms) [^req1] (§1).
  - O4: Helm; Aura on three clouds [^req4] (§2).
  - E5: GDS, CDC/Kafka, GQL [^req1] (§6.1).
  - T2: EE by quote; Aura Business Critical R1 $1.41M [^req5].
- **NebulaGraph.**
  - L3: Apache-2.0 core frozen at 3.8.0; new features ship in closed EE [^req1] (§1)[^req2].
  - S3 (lc): EE adds property-level permissions, LDAP and audit; no at-rest encryption documented (data-security docs cover SSL only) [^vg6-32]; OSS has auth off by default [^req3].
  - H3 (lc): Raft replicas; DR not evidenced [^req4] (§1).
  - Sc4 (lc): distributed partitions; `BALANCE DATA` is EE [^req4] (§1).
  - P3: fastest load (208k elements/s), but 3-hop 5.05 ms and 15.8k ops/s [^req1] (§1).
  - O3: operator; backup and restore in Community [^req4] (§3).
  - E2: no audited benchmarks; OSS line stalled [^req1] (§6.1).
  - T3: $0 OSS (R2 $960k); EE by quote [^req5].
- **ArcadeDB.**
  - L5: Apache-2.0, no enterprise edition [^req2].
  - S2 (lc): root password enforced, type-level permissions; SSL off by default; no LDAP or audit logging documented [^req3][^vg6-27].
  - H3 (lc): free Raft HA; Raft via Apache Ratis, majority write quorum by default [^req4][^vg6-28] (§1).
  - Sc2: full copy per node, no sharding [^req1] (§6.1).
  - P4: shortest path 0.53 ms, 135 MiB RSS [^req1] (§1).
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
  - P4: among the lowest write and point-read latencies (FalkorDB lower on amd64; Memgraph lowest on arm64), but writes not fsynced, and shortest path 96 ms [^req1] (§1).
  - O3: HA Helm chart; metrics are EE [^req4] (§3).
  - E3: GraphRAG focus [^req1] (§6.1).
  - T2 (lc): by quote; R2 infrastructure not costed [^req5].
- **JanusGraph.**
  - L5: Apache-2.0 [^req2].
  - S1: no auth by default, no authorizer [^req3].
  - H3 (lc): through the backend; eventual consistency [^req1] (§6.1).
  - Sc5: Cassandra, Scylla or HBase [^req4] (§1).
  - P1: slowest shortest path (3,987 ms) and 5.6k ops/s, measured on BerkeleyDB [^req1] (§1).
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
  - P4: best 1-hop (0.089 ms) and 75.5k ops/s; writes not synced [^req1] (§1).
  - O3: needs Redis skills [^req4] (§3).
  - E3: GraphRAG SDK [^req1] (§6.1).
  - T3 (lc): Cloud from $350 per 8 GB; not costed at R1/R2 [^req5].
- **ehgraph.**
  - L5: Apache-2.0 [^req2].
  - S1: no TLS; static tokens; unauthenticated metrics [^req3].
  - H0: no replica [^req4] (§1).
  - Sc1: single node; design point about 10^6 elements [^req4] (§2).
  - P3: strong point and 1-hop reads, weak 3-hop, shortest path and writes [^req1] (§1).
  - O2: StatefulSet, playbooks, Prometheus, backup to GCS; own team only [^req4] (§3).
  - E1: pre-1.0, no vendor.
  - T3 (lc): not costed [^req5].
  - **Fails R1/S1.**

**Sensitivity** (weights renormalised to 100):

- **Licensing weight doubled.** Neptune 70.4, Neo4j 69.6, ArcadeDB 67.0, NebulaGraph and JanusGraph 61.7, Memgraph 55.7, TigerGraph and Cosmos DB 54.8, FalkorDB 49.6, ehgraph 48.7.
  - Apache-2.0 products rise; ArcadeDB moves to third.
  - TigerGraph falls from fifth to joint seventh.
- **Performance weight doubled.** Neo4j 72.2, Neptune 67.8, ArcadeDB 64.3, NebulaGraph 61.7, Memgraph 60.9, TigerGraph 57.4, FalkorDB 54.8, JanusGraph 51.3, Cosmos DB 49.6, ehgraph 43.5.
  - Neo4j takes first place.
  - JanusGraph drops to eighth.
- **Stable in both:** the top two (Neptune and Neo4j, within about 4 points of each other) and the bottom place (ehgraph). Gaps under about 5 points should be treated as ties.
- **Gates come before scores.** If the target deployment is not on AWS, Neptune is out. If F1 is a Must, Cosmos DB Gremlin is out.

**Relation to the initial shortlist ranking ("v2"/"now").** The initial shortlist ranking puts TigerGraph (78) and NebulaGraph (75) first and Neptune tenth (47) [^req1] (§2.1). Its method was not shared, and we do not infer one.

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
| **NebulaGraph 3.8 (open source)** (benchmarked) | Native only. **Authentication is disabled by default**: root plus any password is accepted until `--enable_authorize=true` [^sec21]. LDAP is Enterprise [^sec23] | mTLS: the NebulaGraph Operator lists mTLS [^sec28]. Engine-level: `ca_path`/`cert_path`/`key_path`, two-way client certs supported in Console [^sec24][^vg2-25] | Built-in roles per graph space (GOD, ADMIN, DBA, USER, GUEST). "Does not support custom roles" [^sec22] | SSL client↔graphd and between graph/meta/storage. `enable_ssl` defaults to false [^sec24] | Not native; none documented in the 3.8 docs | No; the audit log is Enterprise [^sec23][^sec25] | No PQC documented as of Dec 2026 | n/a |
| **NebulaGraph Enterprise 5.x** | LDAP and RBAC [^sec25]. The pricing page lists SAML 2.0 and OIDC [^sec27] (Enterprise only; not Open source or Cloud [^sec27]). Kerberos: not documented for the engine | API tokens and mTLS not documented (pricing lists REST API only) [^sec27] | Fine-grained "down to the property level" [^sec26] | TLS (as open source) [^sec24][^sec27] | Not documented; pricing lists only transmission encryption [^sec27] | Audit log [^sec25] | No PQC documented as of Dec 2026 | No certifications published on pricing page or site [^sec27] |
| **TigerGraph Community** (not benchmarked; licence) | Password only. "LDAP and SSO": No [^sec29]. Auth is **off by default**; default superuser `tigergraph`/`tigergraph` [^sec30][^sec31] | REST tokens via `/requesttoken` [^sec31] | "Built-in roles only" [^sec29] | **No TLS**: "Data in-transit encryption (TLS) is not available" [^sec34] | Listed as "Encryption at rest" [^sec29]. Done at disk or kernel level, "invisible to TigerGraph" [^sec36] | Audit log exists, disabled by default [^sec37] (edition not stated) | No (no TLS) | n/a |
| **TigerGraph Enterprise / Savanna** | Password, LDAP [^sec32], SAML 2.0 SSO [^sec34], OIDC [^sec33]. Kerberos (SPNEGO) SSO for GraphStudio and Admin Portal from 4.3.0 [^vg2-10] | REST bearer tokens via `/requesttoken` [^sec31]; default lifetime 1 month (JWT `/gsql/v1/tokens`: one week); no rotation feature documented, revocation via `DELETE` [^vg2-11][^vg2-12]. LDAP client certs not supported [^sec32] | RBAC with object privileges and **vertex-level row policies** (not edges) [^sec30][^sec39] | TLS 1.2/1.3. TLS 1.3 is the default for client and internal cluster traffic [^sec35] | Disk, kernel or FUSE encryption, not native [^sec36]. Compliance page: "AES 256 Encryption at Rest" [^sec38] | `System.Audit.Enable` (off by default) [^sec37] | **Yes (client-facing).** TLS 1.3 X25519MLKEM768 from 4.2.3. Not for intra-cluster, LDAP/SSO, Kafka or Java clients [^sec35] | Savanna: SOC 2 Type 2. DB: PCI-DSS [^sec29][^sec34]. ISO 27001 [^sec38]. HIPAA and FedRAMP: not listed on the compliance page [^sec38] |
| **FalkorDB (SSPL/OSS)** (benchmarked) | Redis/Valkey `AUTH` and ACL users [^sec40][^sec45]. Default Redis user `on nopass` [^sec45]. Auth only with `--requirepass` [^sec41]. No LDAP, SSO or Kerberos documented; Enterprise docs list password auth only [^vg2-13] | Redis TLS is mutual by default (`tls-auth-clients`) when built with TLS [^sec46]. Official image (based on `redis`) enables TLS only with `TLS=1` (default 0), self-generated certs and `--tls-auth-clients no` [^vg2-14] | Command ACL plus per-graph read/write key patterns (`%R~`, `%W~`; `GRAPH.RO_QUERY`) [^sec40]. No property level | Redis `tls-port`, `tls-replication`, `tls-cluster` [^sec46] (image: `TLS=1` enables client TLS [^vg2-14]) | Not native; none documented [^vg2-13] | `ACL LOG` only (auth attempts and rule changes) [^sec40] | No PQC documented [^vg2-13]. Redis documents `tls-groups` but no PQC [^sec46] | n/a |
| **FalkorDB Cloud** | Not documented; no SSO stated on plans, Trust Center or enterprise security pages [^sec42][^vg2-13] | mTLS and API tokens not documented [^vg2-13] | "Graph Access Control" on all tiers [^sec42] | TLS on Startup tier and above; not on Free. VPC on Enterprise [^sec42] | Encrypted at rest; keys in the cloud KMS, "rotated annually" [^sec44] | Trust Center lists "Audit Logging" [^sec44] | No PQC documented [^sec44][^vg2-13] | SOC 2 Type II [^sec43][^sec44]. HIPAA (listed) [^sec44]. ISO 27001 and FedRAMP: not listed on the Trust Center [^sec44] |
| **ArcadeDB** (single Apache-2.0 edition; "no separate enterprise edition" [^sec52]) (benchmarked) | Native users. **Root password required** at first start (PBKDF2-hashed) [^sec48][^sec49]. No LDAP, SSO or Kerberos settings in the server configuration [^vg2-15] | HA shared cluster token (`arcadedb.ha.clusterToken`, default derived from cluster name and root password) and optional Raft mTLS (`arcadedb.ha.tls.mutualAuth`) [^vg2-15][^vg2-16] | Users and groups per database, permissions down to **type level** (create/read/update/delete records) [^sec50]. Property level: not found | SSL disabled by default ("Consider enabling") [^sec49]. HA peer transfers encrypted when `arcadedb.ssl.enabled=true` [^sec51] | No built-in encryption at rest documented [^vg2-15] | No audit log documented [^vg2-15] | No PQC documented (JVM: see note) | n/a (support subscriptions only [^sec52]) |
| **JanusGraph** (Gremlin Server, Apache 2.0) (benchmarked) | **No auth by default** ("allow all requests") [^sec54]. `JanusGraphSimpleAuthenticator` (HTTP basic/SASL) [^sec53]. Kerberos through TinkerPop [^sec54]. No LDAP or SSO authenticator is shipped; the docs list only simple/SASL-HMAC (JanusGraph) and Simple/Kerberos (TinkerPop) [^sec53][^sec54] | Client certs: `ssl.needClientAuth=REQUIRE` [^sec54]. HMAC session tokens, 1 h expiry by default [^sec53] | **None built in.** "Gremlin Server is not shipped with `Authorizer` implementations" [^sec54] | `ssl.enabled` defaults to false [^sec54]. Client-to-backend TLS is configurable, e.g. `storage.cql.ssl.enabled` [^vg3-9]. No JanusGraph internode encryption documented (storage-backend concern) | None built in; not covered in the JanusGraph docs (storage-backend concern) | `enableAuditLog` (default false) logs the user, address and query [^sec54] | No PQC statement documented; tested on Java 11, 17, 21 and 25 [^vg3-5] (JVM: see note) | n/a |
| **Stardog** (Free / Enterprise / Cloud) (not benchmarked) | Native (default `admin`/`admin`, "minimal and insecure") [^sec77], LDAP [^sec78], Kerberos [^sec79], OAuth 2.0 JWT (Entra ID, Okta) [^sec80]. **Free: no LDAP** [^sec85] | JWT bearer tokens [^sec80]. mTLS: not in current docs (a client-certificate option appears only in the 4.0 release notes) [^vg3-13] | RBAC [^sec77]. Named-graph security (off by default) [^sec81]. Property-level masking (off by default, "not production-ready") [^sec82] | Client TLS (`--enable-ssl`/`--require-ssl`) [^sec83]. Cluster TLS: "SSL for intra-cluster communication" since 7.3.1 (release notes only) [^vg3-13] | **None:** "Remove encryption at rest support" in 11.0.0; use disk encryption [^vg3-13] | Audit log, off by default (`logging.audit.enabled`); edition not stated [^vg3-14] | None documented; Java 21 since 12.0.0 [^vg3-13] (JVM: see note) | Cloud: SOC 2 **Type I** report [^sec84]. Trust center also lists SOC 2 Type 2 [^vg3-15]. ISO 27001 and HIPAA are not listed [^sec84][^vg3-15] |
| **GraphDB Free** (not benchmarked) | **Security off by default**; `admin`/`root` [^sec86]. Basic and GDB token auth [^sec87]. LDAP, OpenID/OAuth and Kerberos are **Enterprise only** [^sec88] | GDB tokens [^sec87]. X.509 client certs: Enterprise only [^sec88] | Per-repository read/write roles (ROLE_USER etc.) [^sec87]. FGAC: Enterprise [^sec88][^sec89] | HTTPS for client and cluster [^sec90] | Native AES-256-GCM per repository DEK [^sec90] (edition not stated) | Audit trail via `graphdb.audit.role` [^sec91] (edition not stated) | None documented; GraphDB 11 requires JDK 21 and "does not officially support Java versions above 21" [^vg3-1], so JDK 27 hybrid ML-KEM is not on a supported stack | n/a |
| **GraphDB Enterprise** | Local, LDAP, OpenID Connect/OAuth, Kerberos [^sec87][^sec88] | X.509 client certificates [^sec88]; GDB tokens [^sec87] | Hierarchical RBAC plus statement-level FGAC (subject/predicate/object/context). Default policy is allow; admins bypass [^sec89] | HTTPS for client and cluster [^sec90] | Native AES-256-GCM, chosen at repository creation [^sec90] | Audit trail [^sec91] | None documented; supported JDK is 21 only [^vg3-1] | Graphwise: SOC 2 Type 2, ISO/IEC 27001:2022 (scope not stated) [^sec92]. HIPAA: not listed on the trust center [^vg3-2] |
| **Amazon Neptune** (managed) | No native DB users found. IAM SigV4 when IAM DB auth is enabled; federation via IAM Identity Center [^sec56] | IAM roles (workload identity), SigV4 [^sec56]. mTLS: not documented (Neptune provides server certificates only; client auth is SigV4) [^vg3-3] | IAM actions `ReadDataViaQuery`, `WriteDataViaQuery`, `DeleteDataViaQuery` on the database resource [^sec57][^sec58]. No property level found | **TLS required** (HTTPS only), TLS ≥ 1.2, TLS 1.3 from engine 1.3.2.0 [^sec59] | KMS; you can supply your own key (default `aws/rds`). Fixed at creation [^sec60] | `neptune_enable_audit_log` (IAM ARN, payload) [^sec61] | **None documented.** AWS names hybrid ML-KEM for CloudFront, IAM, KMS, S3, ACM and Secrets Manager endpoints, not Neptune [^sec66]. Neptune's TLS page lists only classical ECDHE suites [^vg3-3] | SOC [^sec62], ISO 27001 [^sec63], HIPAA-eligible [^sec64], FedRAMP Moderate and High (GovCloud) [^sec65] |
| **Azure Cosmos DB for Apache Gremlin** (managed) | Account key used as password (username `/dbs/<db>/colls/<graph>`) [^sec68]. No per-user identities. Entra data-plane RBAC is documented for NoSQL only [^sec70]; **not supported for Gremlin** (only the NoSQL API supports data-plane RBAC [^vg6-22]) | Primary/secondary key rotation [^sec69]. Managed identities recommended [^sec67]. Disabling keys (`disableLocalAuth`) is documented for NoSQL only [^sec70] | Account-level keys. No property level | Minimum TLS 1.2. TLS 1.3 enabled since 31 March 2025 [^sec73] | AES-256 always on; customer-managed keys at account creation [^sec71][^sec72] | Resource (data-plane) logs to Log Analytics [^sec74] in the `GremlinRequests` category (`CDBGremlinRequests` table) [^vg3-6] | None documented for Cosmos DB. Microsoft targets early quantum-safe adoption by 2029 and completion by 2033 [^vg3-7] | FedRAMP High (Cosmos DB) [^sec75]. SOC 2, ISO 27001 and HIPAA BAA: the Learn pages do not list per-service scope. It is in Appendices A and B of the Azure Compliance Offerings PDF on the Service Trust Portal [^sec76][^vg3-8] |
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


Scope note: we benchmarked only single-node containers of Community/free editions (ehgraph, Neo4j Community, Memgraph, FalkorDB, ArcadeDB, NebulaGraph OSS, JanusGraph on BerkeleyDB) on one amd64 and one arm64 host [^ops41]. TigerGraph, GraphDB and Stardog were not benchmarked. Neptune and Cosmos DB are managed-only. Everything in this section about clustering, sharding, cloud services and sizing comes from vendor documentation. None of it was tested by us. "CE" = Community/free edition, "EE" = Enterprise/commercial edition.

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
| **GraphDB** Free / EE | Single server | Cluster: "requires a GraphDB Enterprise license" [^ops37] | No sharding documented; cluster nodes each hold a full replica (quorum replication) [^vg4-17] | n/a | LDBC SNB Interactive audited at SF30 [^ops39] |
| **ehgraph** 0.1.0 (Apache 2.0 [^ops46]) | Single process; whole graph resident in RAM [^ops43] | None: "There is no replica, no election, and no sharding" [^ops42] | None [^ops42] | n/a | Vendor-reported: about 670–1,660 B per element; 10^6 elements ≈ 1.6 GiB [^ops43] |

Notes:
- **Memgraph formula:** the per-node and per-edge figures came through a summarised page fetch, not verbatim text. Re-check them before quoting externally.
- **LDBC:** among the products in scope, only TigerGraph (BI, SF10000) and GraphDB (Interactive, SF30) have audited LDBC SNB results [^ops39][^ops40].

### 1.5 Runtime environments

| Product | Self-managed on-prem | Kubernetes (official) | Managed cloud service (clouds) | CPU architectures | Hardware guidance for ~100M nodes / ~1B edges | Our measured footprint at M, amd64 / arm64 (RSS MiB; disk MiB) [^ops41] |
|---|---|---|---|---|---|---|
| TigerGraph | 64-bit Linux tarball installer (no RPM/DEB documented) [^vg4-7] | TigerGraph Kubernetes Operator [^ops33] | Savanna: AWS only per its FAQ (the same page also says "AWS, Azure, GCP") [^ops32] | x86_64 only ("runs on x86_64 CPUs"; ARM not listed) [^vg4-8] | CE cannot hold it if data exceeds 300 GB [^ops31]. Generic production spec: ≥32 cores, ≥64 GB RAM; no per-graph-size sizing [^vg4-8] | not benchmarked |
| NebulaGraph | Yes (OSS) | NebulaGraph Operator [^ops34] | NebulaGraph Cloud (trial offered) [^vg4-9]; AWS Marketplace listing [^vg4-10]; Azure Marketplace listing [^vg5-38]; GCP not found | Measured amd64 and arm64 [^ops41] | Production spec 48 cores, 256 GB RAM, 2 × 1.6 TB NVMe; memory ≈ (nodes+edges) × 16 B + RocksDB buffers/cache, × 120% [^vg4-11] | 320 / 344; 172 / 173 |
| Neo4j | Yes (CE and EE) | Official Neo4j Helm charts, "the recommended way to run Neo4j on Kubernetes" [^ops9] | AuraDB on AWS, Azure and Google Cloud, "over 60 global regions" [^ops10] | Measured amd64 and arm64 [^ops41] | Page cache ≈ 1.2 × (store plus index size) [^ops6]. Store size at this scale: not measured (we measured size M only; see last column) | 3,824 / 3,804; 900 / 900 |
| Memgraph | Yes | Official Helm charts (standalone, Lab, HA) [^ops15] | Memgraph Cloud on AWS, 6 regions [^ops16] | Measured amd64 and arm64 [^ops41] | Formula gives ≈ 11 GB (nodes) + 140 GB (edges) ≈ 151 GB RAM **before properties and indexes** [^ops14] | 811 / 754; 141 / 141 |
| FalkorDB | Yes (Redis module/container) | Bitnami Redis Helm chart with the FalkorDB module; no dedicated chart [^ops19] | FalkorDB Cloud [^ops20]: AWS and GCP; Azure on Enterprise [^vg4-28] | Measured amd64 and arm64 [^ops41] | In-memory: RAM ≥ dataset. No published per-node/edge sizing; vendor calculator gives 3,326 MB for 1M nodes / 50M edges [^vg4-25] | 164 / 484; 0.00 / 0.00 (no snapshot written yet; not a real footprint) |
| Stardog | Yes (EE) | Old Helm chart archived; replaced by kube-stardog-stack [^ops36] | Stardog Cloud on AWS (us-west-2, us-east-1, eu-central-1); Azure listed as planned [^vg4-18] | Docs: x86-64 only, ARM not supported [^vg4-19] (Docker Hub tags also list arm64) | Docs: 1B triples → 64 GB RAM; 10B → 128 GB; ≥8 CPUs for production [^vg4-16] | not benchmarked |
| JanusGraph | Yes (JVM, plus a backend cluster) | No official chart or K8s docs (third-party charts only) [^vg4-29] | None from the project | Measured amd64 and arm64 (BerkeleyDB backend) [^ops41] | Sized by the backend (Cassandra/Scylla/HBase); backend sizing at this scale not measured (we measured BerkeleyDB at size M only; see last column) | 5,470 / 5,665; 103 / 111 |
| ArcadeDB | Yes | Official Helm chart (repo helm.arcadedb.com, StatefulSet) [^vg4-30] | No managed service; self-run AWS/Azure Marketplace images [^vg4-31] | Measured amd64 and arm64 [^ops41] | Only profile baselines (default 800 MB RAM); no sizing by data volume [^vg4-32] | 135 / 135; 78.3 / 95.9 |
| Cosmos DB Gremlin | No (managed only) | n/a | Azure only [^ops26] | n/a | Throughput is RU-based; capacity via partitions [^ops25] | not benchmarked |
| Amazon Neptune | No (managed only) | n/a | AWS only [^ops22] | n/a | Instance sizing: AWS guidance, about two thirds of instance memory goes to the buffer-pool cache; scale up if cache hit rate stays below 99.9% [^vg4-3]. Storage up to 128 TiB [^ops21]; no limit on vertex/edge count [^vg4-12] | not benchmarked |
| GraphDB | Yes | Official GraphDB Helm chart (12.7.3) [^ops38] | AWS Marketplace (AMIs and 12-core cluster SaaS) [^vg4-20]; vendor also states Azure Marketplace SaaS [^vg4-21] | amd64 and arm64 Docker images [^vg4-22]; Arm AMI [^vg4-20] | Docs: 1.5B statements → 43 GB RAM; 3B → 74 GB [^vg4-23] | not benchmarked |
| ehgraph | Container (multi-arch amd64/arm64 index on GHCR) [^ops44] | Plain StatefulSet template, 1 replica, ReadWriteOnce volume; no operator [^ops43] | None | amd64 and arm64 images [^ops44]; measured on both [^ops41] | ≈ 670 B/element bare to ≈ 1,660 B/element with properties, plus about 20% allocator overhead [^ops43]. For 1.1B elements that is ≈ 0.7–1.8 TB RAM on one node before allocator overhead (≈ 0.9–2.2 TB with it). Its design point is ~10^6 elements [^ops41] | 4,080 / 4,129; 297 / 297 |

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
| GraphDB | DBA; RDF skills | Official Helm [^ops38] | Backup/restore REST API incl. cloud backup to S3, Azure Blob, GCS [^vg5-49]; version-specific migration steps, no automatic revert [^vg5-50] | Prometheus-scrapable `/rest/monitor/*` endpoints [^vg5-51] | GraphDB Managed Evaluation (non-production SaaS) [^vg5-52] | AWS: Enterprise BYOL AMIs (x86, ARM) and Managed Evaluation [^vg5-53][^vg5-52]; Azure: Enterprise 12-core cluster listing [^vg5-54]; no GCP listing found | Vendor-assisted for EE cluster [^ops37] |
| ehgraph | Own team (Rust/K8s); single node | StatefulSet template plus NoETL lifecycle playbooks (deploy, backup, restore, status) [^ops43] | `ehgraph backup` / admin API to filesystem or GCS prefix; restore Job [^ops42][^ops43][^ops45]. Upgrade: `redeploy` lifecycle playbook (new image); no migration tool, on-disk files carry strict `format` markers so an older build refuses to open newer data (roll forward or restore a backup) [^vg5-1][^vg5-2] | Prometheus `/metrics` incl. backup lag [^ops43] | None | None | Own team only (no vendor) |

**Recommendations on operating model:**
- **HA, backup and metrics often need Enterprise.** Neo4j (online backup, Prometheus, clustering) [^ops4][^ops7][^ops8], Memgraph (HA, metrics) [^ops12][^ops17], NebulaGraph (data rebalance) [^ops1] and GraphDB (cluster) [^ops37] reserve these for paid editions. Budget an EE subscription, or a managed service, for any production HA requirement.
- **Graphs that fit one machine's RAM:** run a single self-managed node with the free edition and scheduled offline backups. This is a small own-team workload (Neo4j CE, Memgraph, FalkorDB, ArcadeDB, ehgraph).
- **About 1B edges or more with write scale-out:** only TigerGraph EE/Savanna [^ops30], NebulaGraph (static hash partitioning on vertex ID, `partition_num` fixed per space [^vg5-39][^vg5-40]; data rebalance is EE [^ops1]), JanusGraph on a distributed backend [^ops27], and Cosmos DB [^ops25] document native partitioning. Of these, JanusGraph carries the highest own-team burden. Neptune scales reads to 15 replicas and storage to 128 TiB with a single writer [^ops21][^ops22].
- **Default to managed** (AuraDB, Savanna, Memgraph Cloud, Neptune, Cosmos DB) unless the team already runs JVM and distributed-storage operations. The cloud coverage differs: AuraDB runs on all three clouds; Memgraph Cloud on AWS only; Savanna on AWS only per its FAQ (GCP and Azure are listed as in progress) [^vg5-29]; the product page's "AWS, Azure, GCP" refers to cloud integrations, and Azure/GCP users are pointed to TigerGraph Cloud Classic [^ops10][^ops16][^ops32].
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


### 1.7 Illustrative 3-year TCO

> **ILLUSTRATIVE — NOT A QUOTE.** These figures are list prices fetched on 2026-12-10, multiplied by the stated assumptions. Real costs depend on workload sizing, negotiated discounts, reserved or committed-use pricing and support tiers. Every "by quote" licence has to be priced by the vendor. None of these numbers come from our benchmark, which tested only single-node Community/free editions, and no TigerGraph benchmark figures are used.

#### Reference deployments

| Ref | Graph | Raw size | Topology | Region | Availability target |
|---|---|---|---|---|---|
| **R1** Small HA production | ~50M nodes / 500M edges | ~200 GB | 3-node HA cluster or managed equivalent | 1 region (AWS us-east-1 / Azure East US) | 99.9% |
| **R2** Large | ~1B edges | ~1–2 TB (1.5 TB used below) | Horizontal scale or large single nodes, HA | 1 region | 99.95% |

#### Assumptions (all are parameters, none are sourced facts)

| # | Assumption | Value |
|---|---|---|
| A1 | Hours | 730 h/month, 8,760 h/year, 36 months |
| A2 | Pricing basis | On-demand / pay-as-you-go list prices. No reserved instances, savings plans, committed-use or EDP discounts. No tax. |
| A3 | Egress / data transfer / cross-AZ traffic | Excluded |
| A4 | Stored size including indexes and overhead | 1.5 × raw: R1 = 300 GB, R2 = 2,250 GB |
| A5 | Backup / snapshot storage | Neptune: 1 × stored size. Self-managed: 400 GB (R1) / 3,000 GB (R2) of EBS snapshots. Cosmos DB: default periodic backup (every 4 h, two copies kept) is free [^vg6-24] |
| A6 | Neptune Standard I/O rate (averaged over the year) | R1 2,000 I/O/s; R2 10,000 I/O/s |
| A7 | Cosmos DB provisioned throughput (standard, single-region write, manual) | R1 20,000 RU/s; R2 100,000 RU/s. Microsoft publishes no per-traversal RU cost (charges must be measured per request; `in()` traversals fan out across partitions), so adequacy is unproven [^vg6-23][^vg6-25] |
| A8 | Neo4j AuraDB Business Critical instance memory | R1 256 GB; R2 1,024 GB. The per-GB unit is instance memory: Aura compute is billed in GB-hours of RAM capacity, with a free storage quota of 2 × RAM and extra storage billed in GB-hours [^vg6-7]. R2's 2,250 GB stored exceeds the 2,048 GB quota; the overage is not modelled |
| A9 | Self-managed VM profiles | **S1** = 3 × r7i.4xlarge + 3 × 500 GB gp3. **S2a** (sharded: NebulaGraph, JanusGraph+Cassandra) = 6 × r7i.8xlarge + 6 × 1,200 GB gp3. **S2b** (full copy per node: ArcadeDB, Neo4j EE, Stardog, GraphDB) = 3 × r7i.16xlarge + 3 × 3,000 GB gp3. gp3 runs at baseline with no extra IOPS or throughput purchased. |
| A10 | Ops staffing (**ASSUMPTION, not sourced**) | Loaded cost $200,000 per SRE FTE per year. Self-managed: 0.5 FTE (R1) and 1.0 FTE (R2). Managed services: 0.1 FTE (R1) and 0.2 FTE (R2). |
| A11 | Co-location | Control and query services (e.g. NebulaGraph metad/graphd, Cassandra for JanusGraph) run on the same VMs. No load balancer, monitoring or bastion costs. |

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

#### R1 — Small HA production (~200 GB raw), per year and 3-year

| Option | Infra/service per year (arithmetic) | Licence per year | Ops staffing per year (A10) | 3-year total |
|---|---|---|---|---|
| Amazon Neptune Standard, 3 × db.r8g.4xlarge (1 writer + 2 replicas) | $71,076: instances 3 × 2.208 × 8,760 = 58,026 + storage 300 × 0.10 × 12 = 360 + I/O 2,000/s × 31.536M s / 1M × 0.20 = 12,614 + backup 300 × 0.021 × 12 = 76 [^tco3] | Included | 0.1 FTE = $20,000 | **$273,229** |
| Amazon Neptune I/O-Optimized, 3 × db.r8g.4xlarge | $79,221: 3 × 2.9808 × 8,760 = 78,335 + 300 × 0.225 × 12 = 810 + backup 76 [^tco3] | Included | $20,000 | **$297,663** |
| Azure Cosmos DB for Apache Gremlin, 20,000 RU/s | $14,916: 200 × 0.008 × 8,760 = 14,016 + 300 × 0.25 × 12 = 900 [^tco4]. Availability-zone or multi-region surcharges not modelled. | Included | $20,000 | **$104,748** (RU/s adequacy unproven, see A7) |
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
- **Published list prices.** Among the commercial products, only the managed tiers publish prices: Neo4j AuraDB [^tco5], TigerGraph Savanna [^tco9] and FalkorDB Cloud ("from $350/8GB/month" Pro, Enterprise "tailored") [^tco12]. FalkorDB Cloud is not extrapolated to R1/R2: list prices stop at 8 GB (Startup from $73/1GB/month, Pro from $350/8GB/month) and larger deployments are Enterprise tailored pricing [^vg6-5]. Every self-managed enterprise licence is by quote [^tco5][^tco7][^tco8][^tco9][^tco10][^tco11].
- **SLAs.** Neptune's SLA is 99.99% per month for Multi-AZ clusters (99.5% for single-AZ), so the multi-instance Neptune configurations meet both targets [^vg6-18]. Microsoft states 99.999% availability for multi-region Cosmos DB accounts [^vg6-19], but the single-region percentages that apply to the configurations above are published only in the downloadable Online Services SLA, which was not checked. Only AuraDB Business Critical's 99.95% was confirmed [^tco6].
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


### 1.8 Overall findings, recommendations and headline measured results

**Bottom line.** No single graph database is "best" across all workloads. The candidates divide into clear groups:

- **Distributed native graph engines:** TigerGraph and NebulaGraph.
- **Single-writer clustered property-graph engines:** Neo4j, Memgraph, ArcadeDB and FalkorDB.
- **RDF/semantic stores:** Stardog and GraphDB.
- **A graph layer on a distributed key-value store:** JanusGraph.
- **Cloud-managed services:** Amazon Neptune and Azure Cosmos DB for Apache Gremlin.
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

   Notable exceptions are ArcadeDB, whose Raft-based HA is free under Apache 2.0 with no separate enterprise edition [157][164], and JanusGraph, which is Apache 2.0 throughout [149].

3. **Default shortlists by use case.**

   | Use case | Default shortlist |
   |---|---|
   | Real-time OLTP traversal and fraud | Neo4j Enterprise, Memgraph Enterprise, TigerGraph |
   | Deep-link analytics on very large graphs | TigerGraph, with NebulaGraph Enterprise as an alternative |
   | Semantic and knowledge graphs (RDF, reasoning) | GraphDB, Stardog |
   | AWS-native, low-operations | Amazon Neptune (Database and Analytics) |
   | GraphRAG / AI | Neo4j, FalkorDB, Memgraph, Neptune Analytics |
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

   It is a candidate only for embedded or bounded topology workloads (for example cluster or network topology inside a platform). It is not a general-purpose replacement for any of the ranked products. Our own runs also surfaced two current weaknesses:
   - its Bolt path adds about 40 ms per request because TCP_NODELAY is not set (tracked in noetl/ehgraph#33 [235]);
   - single Cypher writes are currently much slower than the `graph.upsert` tool endpoint.

#### Headline measured results

**Measured set:** ehgraph (HTTP tools/Cypher endpoint, with Bolt reported separately), Neo4j Community, Memgraph (MAGE), FalkorDB, ArcadeDB, NebulaGraph and JanusGraph. All ran single-node in containers on amd64 and arm64 hosts (Section 2.3).

- **Not measured:** TigerGraph, GraphDB and Stardog, for licence reasons (Section 2.4); Cosmos DB and Neptune, which are managed-only.
- **Durability defaults differ.** ehgraph, Neo4j and JanusGraph (BerkeleyDB JE default SYNC) make each commit durable before acknowledging it; Memgraph, FalkorDB, NebulaGraph and ArcadeDB do not sync every write to disk by default. Write-latency results are therefore not like-for-like (see the callout in Section 3.3).
- **TigerGraph's audited LDBC figures** appear only in Section 5.1.1. They are not part of these charts and tables, and they are not comparable with them.

All figures below are **our own measurements** (Section 3). Each cell shows **amd64 / arm64**, for the M dataset (100,009 nodes, 999,954 edges). Latencies are client-side medians in milliseconds, measured through a Python client and including the driver and loopback network. Throughput is 1-hop queries per second from 32 concurrent client processes. MiB = 2^20 bytes. Every engine in this table passed every correctness check on both hosts and at both sizes.

| Engine (size M) | Bulk load (elements/s) | Single write p50 (ms) † | Point read p50 (ms) | 1-hop p50 (ms) | 3-hop p50 (ms) | Shortest path p50 (ms) | 1-hop ops/s, 32 clients | RSS after load (MiB) | Disk after load (MiB) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ehgraph (HTTP) | 81,209 / 39,552 | 1.47 / 14.5 | 0.23 / 0.89 | 0.26 / 0.99 | 9.63 / 13.1 | 21.2 / 25.0 | 37,299 / 33,165 | 4,080 / 4,129 | 297 / 297 |
| Neo4j CE | 52,676 / 34,688 | 0.80 / 3.62 | 0.30 / 1.59 | 0.37 / 2.25 | 1.21 / 4.40 | 0.54 / 2.54 | 36,043 / 29,224 | 3,824 / 3,804 | 900 / 900 |
| Memgraph | 88,160 / 69,614 | 0.12 / 0.34 | 0.11 / 0.084 | 0.16 / 0.52 | 1.41 / 2.32 | 96.2 / 143 | 36,903 / 43,494 | 811 / 754 | 141 / 141 |
| FalkorDB | 35,091 / 28,353 | 0.11 / 1.50 | 0.068 / 0.95 | 0.089 / 1.16 | 2.00 / 2.31 | 28.2 / 7.38 | 75,501 / 52,737 | 164 / 484 | 0.00 / 0.00 |
| ArcadeDB | 83,060 / 84,098 | 0.49 / 1.31 | 0.32 / 1.06 | 0.42 / 1.16 | 1.75 / 2.95 | 0.53 / 1.40 | 34,334 / 29,493 | 135 / 135 | 78.3 / 95.9 |
| NebulaGraph | 208,408 / 133,415 | 0.30 / 3.48 | 0.25 / 2.04 | 0.33 / 2.27 | 5.05 / 12.9 | 2.59 / 6.67 | 15,764 / 14,524 | 320 / 344 | 172 / 173 |
| JanusGraph | 27,687 / 23,760 | 0.91 / 7.51 | 0.39 / 2.58 | 0.48 / 2.89 | 11.3 / 19.2 | 3,987 / 3,678 | 5,629 / 13,828 | 5,470 / 5,665 | 103 / 111 |

† **Write latency is not like-for-like.** ehgraph and Neo4j make each commit durable before acknowledging it. JanusGraph's BerkeleyDB JE backend keeps JE's default SYNC policy (log flushed on commit) [^vg1-16][^vg1-17]. Memgraph, FalkorDB, NebulaGraph and ArcadeDB (`arcadedb.txWalFlush` defaults to 0, no flush at commit) [^vg1-15] do not sync each write to disk by default. See the callout in Section 3.3.

FalkorDB's disk figure is 0.00 MiB because no persistence snapshot had been written when the footprint was measured. It is not a real footprint.

ehgraph was measured through its HTTP tools / Cypher endpoint; single writes use the `graph.upsert` tool. ehgraph over Bolt is reported separately in Section 3.9.

At the smaller S dataset (10,009 nodes, 99,954 edges), same layout (amd64 / arm64):

| Engine (size S) | Bulk load (elements/s) | Point read p50 (ms) | 1-hop p50 (ms) | 3-hop p50 (ms) | Shortest path p50 (ms) | 1-hop ops/s, 32 clients | RSS after load (MiB) |
|---|---:|---:|---:|---:|---:|---:|---:|
| ehgraph (HTTP) | 67,707 / 43,668 | 0.24 / 0.91 | 0.28 / 1.02 | 6.59 / 8.85 | 1.42 / 3.21 | 30,726 / 33,195 | 414 / 442 |
| Neo4j CE | 38,148 / 28,806 | 0.39 / 1.40 | 0.41 / 1.47 | 0.60 / 2.58 | 0.39 / 1.57 | 36,143 / 29,441 | 3,716 / 3,694 |
| Memgraph | 86,181 / 87,412 | 0.11 / 0.083 | 0.16 / 0.28 | 0.91 / 1.59 | 4.91 / 7.51 | 33,207 / 44,698 | 700 / 657 |
| FalkorDB | 37,019 / 28,844 | 0.078 / 1.07 | 0.10 / 1.41 | 0.59 / 2.14 | 1.38 / 2.60 | 50,962 / 54,274 | 163 / 158 |
| ArcadeDB | 48,431 / 56,753 | 0.45 / 1.04 | 0.52 / 1.14 | 2.24 / 2.86 | 0.55 / 1.41 | 31,769 / 30,093 | 129 / 129 |
| NebulaGraph | 74,416 / 66,046 | 0.25 / 2.05 | 0.31 / 2.14 | 3.46 / 10.4 | 0.96 / 4.39 | 16,170 / 15,054 | 120 / 155 |
| JanusGraph | 20,332 / 17,031 | 0.40 / 2.37 | 0.49 / 2.82 | 6.70 / 14.4 | 192 / 266 | 25,501 / 14,505 | 5,413 / 5,540 |

**Takeaways:**

1. **Every engine returned correct answers.** All seven engines passed every check through their main interface: exact counts, id sets, path lengths and PageRank scores, on both hosts and at both sizes. The only incomplete run is ehgraph over Bolt, where 8 shortest-path queries failed (Section 3.9).
2. **FalkorDB and Memgraph lead on simple reads; Neo4j and ArcadeDB lead on shortest path.**
   - On amd64 at size M, FalkorDB had the lowest point-read and 1-hop medians (0.068 ms and 0.089 ms). It also had the highest 32-client throughput on both hosts (75,501 and 52,737 ops/s).
   - ArcadeDB and Neo4j answered shortest-path queries in about half a millisecond at the median on amd64 (0.53 ms and 0.54 ms). Memgraph took 96.2 ms and JanusGraph 3,987 ms for the same queries.
   - NebulaGraph loaded fastest on both hosts (208,408 and 133,415 elements/s). Its 1-hop throughput fell from 8 to 32 clients on amd64 (19,477 to 15,764 ops/s).
3. **ehgraph is competitive on point reads, 1-hop reads and 32-client throughput. It is weak on deep traversals, single writes and memory.**
   - Point-read and 1-hop medians placed it third of seven on amd64 and second on arm64.
   - Its 32-client 1-hop throughput was second on amd64 (37,299 ops/s) and third on arm64 (33,165 ops/s).
   - Its 3-hop and shortest-path medians were well behind Neo4j and ArcadeDB (at M on amd64: 9.63 ms and 21.2 ms, against 1.21 ms and 0.54 ms for Neo4j).
   - It had the slowest single writes of the seven (1.47 ms amd64, 14.5 ms arm64). It fsyncs every write; Neo4j also syncs every commit and took 0.80 ms and 3.62 ms.
   - It held 4,080 MiB resident after loading M, against 811 MiB for Memgraph and 164 MiB for FalkorDB.
4. **The arm64 host was slower for single-client work.** The 1-hop median was higher on arm64 than on amd64 for every engine. The gap narrows at 32 clients, where Memgraph and JanusGraph were faster on arm64. Because the effect appears for every engine, it reflects the host and client setup rather than any one engine; our data does not isolate its cause (Section 3.7).
5. **Some numbers need context before use.** Write latencies reflect different durability guarantees. PageRank times reflect different stopping rules. Throughput at 32 clients is close to the client's own CPU limit for several engines (Section 3.10).

![Size M, amd64 versus arm64: load throughput, 1-hop p50, 3-hop p50 and 32-client 1-hop throughput per engine](images/graph-db-eval/compare-M-amd64-vs-arm64.png)

![amd64, size M: read latency per workload, p50 bar and p99 tick, log scale](images/graph-db-eval/amd64-M-read_latency.png)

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

We also included **ehgraph** ("Event Horizon Graph"), an open-source Rust labeled-property-graph "topology database" [209]. All facts about ehgraph come from its source repository and project wiki [209]–[219].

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

### 2.3 Tested versus desk-researched

| Category | Products | Treatment |
|---|---|---|
| Measured (free or Community edition, licence permits benchmarking) | ehgraph, Neo4j Community, Memgraph Community (MAGE image), FalkorDB, ArcadeDB, NebulaGraph (OSS), JanusGraph | Containerized single-node benchmark **plus** desk research |
| Free edition's licence prohibits benchmarking or publishing results | TigerGraph Community, GraphDB Free | **Desk research only; not run.** See Section 2.4. For TigerGraph we report LDBC-audited results published by LDBC (Section 5.1.1); we did not measure them. |
| Free licence is evaluation-only and registration-gated | Stardog | **Desk research only; not run.** See Section 2.4. |
| Managed-only services | Azure Cosmos DB for Apache Gremlin, Amazon Neptune | **Desk research only.** There is no self-hostable build. AWS documents Neptune only as a "fully managed" service, with no downloadable or local version [^vg1-18]. The Cosmos DB emulator supports Gremlin only in its Windows version (`/EnableGremlinEndpoint`); the Docker (Linux or Windows) emulator does not [^vg1-19][182]. |

**Measured versions:**

| Product | Version run |
|---|---|
| ehgraph | 0.1.0 [209]. HTTP tools / Cypher endpoint measured; Bolt listener measured and reported separately |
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
| Google Spanner Graph | Graph capability of Spanner with an ISO GQL interface that maps existing tables to property graphs without data migration [247] | not evaluated |
| Apache AGE | PostgreSQL extension adding graph database functionality to an existing relational database [248] | not evaluated |
| Dgraph | Open-source, distributed, horizontally scalable graph database [249] | not evaluated |
| Aerospike Graph | Distributed graph database built on Apache TinkerPop, queried with Gremlin [250] | not evaluated |
| PuppyGraph | Graph query engine (not a database) running openCypher and Gremlin over existing tables in place, without ETL [251] | not evaluated |

---

## 3. Measured results

This section reports our own benchmark runs. Every number comes from the per-run result files produced by the benchmark harness [236]. TigerGraph's published, audited LDBC results are a separate thing: they are in Section 5.1.1, were not measured by us, and are not comparable with anything in this section.

**When the measurements ran.** All runs took place on 2026-12-09 from 22:13 to 23:03 PST (2026-12-10 06:13–07:03 UTC). The result folder is named by the local date, `results-2026-12-09` [236]; dates elsewhere in this report that refer to 10 December 2026 use UTC.

### 3.1 Test environment and method

**Hosts.** Both hosts ran Linux on bare metal; `systemd-detect-virt` reported `none` on both.

| Host | CPU | Threads / cores | RAM | OS and kernel | Container runtime |
|---|---|---|---|---|---|
| amd64 | AMD Ryzen 9 9955HX | 32 threads | 60 GiB | Linux Mint 22.3, kernel 7.0.0-44-generic | rootless podman 4.9.3 |
| arm64 | NVIDIA DGX Spark (Arm Cortex-X925 and Cortex-A725) | 20 cores | 121 GiB | Ubuntu 24.04.5 LTS, kernel 7.0.0-1025-nvidia | rootless podman 4.9.3 |

**Isolation and limits.**

- Databases ran one at a time, each in rootless podman with a limit of **8 CPUs and 8 GiB of memory** and no swap. The CPU limit is a CFS quota, so engines that size thread pools from the visible core count still see every host core [236].
- The benchmark client ran in a Python 3.12.16 container on the **same host**, with host networking. Driver versions: neo4j 5.28.8, FalkorDB 1.8.2, redis 8.2.0, nebula3-python 3.8.3, gremlinpython 3.8.2, requests 2.34.2, aiohttp 3.14.5.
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

3-hop and shortest path run 100 operations each, so their p99 is in effect the maximum. Timed-out operations would be counted at the timeout value; none occurred in the runs reported here.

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
| ehgraph (HTTP) | ehgraph (ehgraph-gdbe) [ehgraph 0.1.0] | `ghcr.io/noetl/ehgraph:e709836` | amd64 `sha256:eb82430ada8aeb716acb6eab5253d8fc1a420c39434aa07a9d75510aa7991f41`<br>arm64 `sha256:ca6e4a78859ffbcb6ab20a1e624e4df31c635a64cc25e8d6dedb4e6371157b76` |
| Neo4j CE | Neo4j Kernel 5.26.35 community | `docker.io/library/neo4j:5.26.35-community` | `sha256:11840c0d05d796e092205eea604aec64d447e3f259fb7bde105d0adc14c8dd4f` (both hosts) |
| Memgraph | Memgraph 3.9.0 | `docker.io/memgraph/memgraph-mage:3.9.0` | `sha256:23a7c9080ce311a477c47ddee43759560f0a0154bee344c8ade1f1c1963a0c4a` (both hosts) |
| FalkorDB | FalkorDB 4.22.6 | `docker.io/falkordb/falkordb:v4.22.6` | `sha256:b5aa1d93245caaa5cf084b087b07718a681d8d47f87f99a4bf63838c0fdf06f4` (both hosts) |
| ArcadeDB | ArcadeDB 26.12.1 (build c55540759ba455cde88f8232567779a6142e9984/1796770409715/UNKNOWN) | `docker.io/arcadedata/arcadedb:26.12.1` | `sha256:6d1f66511614d59c8d696963eefb6be176bc65d23986df2c66d99871c02f4892` (both hosts) |
| NebulaGraph | nebula-graphd version 3.8.0 (Git 7458486) | `docker.io/vesoft/nebula-metad:v3.8.0`<br>`docker.io/vesoft/nebula-storaged:v3.8.0`<br>`docker.io/vesoft/nebula-graphd:v3.8.0` | `sha256:ab687bd32d3e441d436842b41427ba0961a5e169c46997ef03fa4dcfd5388b35` (both hosts)<br>`sha256:7142642ee69001a5b5c50520196538d58bb2ec3930707c067cb4c4e2be3890f9` (both hosts)<br>`sha256:1040573cc684ea6cc5e673b667422e9abab607c9d553c2c17c7bac6ad8a74e05` (both hosts) |
| JanusGraph | JanusGraph 1.2.0 / TinkerPop 3.8.2 | `docker.io/janusgraph/janusgraph:1.2.0` | `sha256:de20eecf766f639ed31c5c3d6c18e0f82669b83d9ec91f477935643eb7ea2b65` (both hosts) |

The ehgraph image is multi-architecture, so its platform-specific digest differs by host. ehgraph's Bolt run (Section 3.9) used the same image as its HTTP run.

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
> **FalkorDB disk = 0 MiB.** The FalkorDB data volume measured 0.00 MiB after load at both sizes on both hosts. No RDB snapshot had been written at measurement time, and AOF was off. The figure is **not** FalkorDB's on-disk footprint, and FalkorDB had no durable copy of the data at that point.
>
> Before using any write figure for sizing or SLOs, re-measure with the durability and replication settings you will run in production.

### 3.4 Correctness

| Engine | amd64 S | amd64 M | arm64 S | arm64 M |
|---|---|---|---|---|
| ehgraph (HTTP), Neo4j CE, Memgraph, FalkorDB, ArcadeDB, NebulaGraph, JanusGraph | pass | pass | pass | pass |
| ehgraph over Bolt | incomplete: 8 shortest-path errors | not run | incomplete: 8 shortest-path errors | not run |

"Pass" means every planned operation ran with no error, timeout or budget abort, and every answer matched the ground truth.

### 3.5 Per-workload results

Latency cells show **p50 / p99 in ms**. Throughput is in elements or operations per second. ‡ ehgraph over Bolt is affected by a known defect (Section 3.9) and was run at size S only.

**Bulk load (elements/s, higher is better)**

| Engine | amd64 M | arm64 M | amd64 S | arm64 S |
|---|---:|---:|---:|---:|
| ehgraph (HTTP) | 81,209 | 39,552 | 67,707 | 43,668 |
| Neo4j CE | 52,676 | 34,688 | 38,148 | 28,806 |
| Memgraph | 88,160 | 69,614 | 86,181 | 87,412 |
| FalkorDB | 35,091 | 28,353 | 37,019 | 28,844 |
| ArcadeDB | 83,060 | 84,098 | 48,431 | 56,753 |
| NebulaGraph | 208,408 | 133,415 | 74,416 | 66,046 |
| JanusGraph | 27,687 | 23,760 | 20,332 | 17,031 |
| ehgraph over Bolt ‡ | not run | not run | 69,593 | 43,828 |

**Single write (ms, p50 / p99, lower is better). Default durability differs (Section 3.3).**

| Engine | amd64 M | arm64 M | amd64 S | arm64 S |
|---|---:|---:|---:|---:|
| ehgraph (HTTP) | 1.47 / 2.07 | 14.5 / 19.1 | 1.60 / 2.49 | 14.1 / 19.4 |
| Neo4j CE | 0.80 / 1.80 | 3.62 / 9.08 | 1.01 / 2.72 | 4.75 / 9.65 |
| Memgraph | 0.12 / 0.30 | 0.34 / 1.01 | 0.13 / 0.99 | 0.10 / 0.76 |
| FalkorDB | 0.11 / 0.29 | 1.50 / 2.92 | 0.11 / 0.43 | 0.81 / 1.90 |
| ArcadeDB | 0.49 / 1.08 | 1.31 / 2.75 | 0.72 / 1.27 | 1.46 / 2.76 |
| NebulaGraph | 0.30 / 0.51 | 3.48 / 5.85 | 0.30 / 0.51 | 3.41 / 6.36 |
| JanusGraph | 0.91 / 1.77 | 7.51 / 10.2 | 1.26 / 3.12 | 7.15 / 9.30 |
| ehgraph over Bolt ‡ | not run | not run | 250 / 715 | 271 / 282 |

ehgraph (HTTP) writes go through the `graph.upsert` tool. ehgraph over Bolt sends a Cypher `MATCH … CREATE`.

**Point read by id (ms, p50 / p99)**

| Engine | amd64 M | arm64 M | amd64 S | arm64 S |
|---|---:|---:|---:|---:|
| ehgraph (HTTP) | 0.23 / 0.29 | 0.89 / 1.89 | 0.24 / 0.41 | 0.91 / 1.81 |
| Neo4j CE | 0.30 / 0.85 | 1.59 / 3.39 | 0.39 / 0.88 | 1.40 / 2.55 |
| Memgraph | 0.11 / 0.15 | 0.084 / 0.59 | 0.11 / 0.19 | 0.083 / 0.75 |
| FalkorDB | 0.068 / 0.14 | 0.95 / 2.18 | 0.078 / 0.16 | 1.07 / 2.36 |
| ArcadeDB | 0.32 / 0.58 | 1.06 / 2.24 | 0.45 / 0.68 | 1.04 / 1.64 |
| NebulaGraph | 0.25 / 0.39 | 2.04 / 3.75 | 0.25 / 0.35 | 2.05 / 3.77 |
| JanusGraph | 0.39 / 1.20 | 2.58 / 4.00 | 0.40 / 1.83 | 2.37 / 4.19 |
| ehgraph over Bolt ‡ | not run | not run | 41.1 / 45.0 | 41.9 / 43.2 |

**1-hop out-neighbours (ms, p50 / p99)**

| Engine | amd64 M | arm64 M | amd64 S | arm64 S |
|---|---:|---:|---:|---:|
| ehgraph (HTTP) | 0.26 / 0.41 | 0.99 / 2.24 | 0.28 / 0.41 | 1.02 / 2.06 |
| Neo4j CE | 0.37 / 0.97 | 2.25 / 3.78 | 0.41 / 0.98 | 1.47 / 2.58 |
| Memgraph | 0.16 / 0.43 | 0.52 / 1.42 | 0.16 / 0.42 | 0.28 / 0.97 |
| FalkorDB | 0.089 / 0.19 | 1.16 / 2.25 | 0.10 / 0.29 | 1.41 / 2.45 |
| ArcadeDB | 0.42 / 0.97 | 1.16 / 2.46 | 0.52 / 0.99 | 1.14 / 1.72 |
| NebulaGraph | 0.33 / 0.60 | 2.27 / 3.87 | 0.31 / 0.59 | 2.14 / 3.98 |
| JanusGraph | 0.48 / 1.21 | 2.89 / 4.90 | 0.49 / 1.04 | 2.82 / 4.73 |
| ehgraph over Bolt ‡ | not run | not run | 41.2 / 44.8 | 42.1 / 43.6 |

**2-hop distinct-node count (ms, p50 / p99)**

| Engine | amd64 M | arm64 M | amd64 S | arm64 S |
|---|---:|---:|---:|---:|
| ehgraph (HTTP) | 0.57 / 2.91 | 1.32 / 4.47 | 0.63 / 2.20 | 1.44 / 3.40 |
| Neo4j CE | 0.35 / 0.87 | 2.53 / 3.88 | 0.34 / 0.76 | 1.29 / 2.12 |
| Memgraph | 0.16 / 0.51 | 0.53 / 0.97 | 0.16 / 0.40 | 0.48 / 0.99 |
| FalkorDB | 0.10 / 0.45 | 1.08 / 2.45 | 0.10 / 0.31 | 1.14 / 2.23 |
| ArcadeDB | 0.52 / 1.31 | 1.38 / 2.68 | 0.62 / 1.19 | 1.35 / 2.01 |
| NebulaGraph | 0.69 / 2.17 | 4.07 / 7.34 | 0.61 / 1.53 | 4.06 / 6.37 |
| JanusGraph | 1.09 / 4.17 | 3.42 / 7.45 | 0.96 / 2.92 | 3.78 / 6.98 |
| ehgraph over Bolt ‡ | not run | not run | 42.0 / 44.0 | 43.0 / 45.7 |

**3-hop distinct-node count (ms, p50 / p99; 100 ops, so p99 ≈ maximum)**

| Engine | amd64 M | arm64 M | amd64 S | arm64 S |
|---|---:|---:|---:|---:|
| ehgraph (HTTP) | 9.63 / 56.2 | 13.1 / 66.8 | 6.59 / 47.0 | 8.85 / 44.9 |
| Neo4j CE | 1.21 / 4.53 | 4.40 / 8.85 | 0.60 / 1.54 | 2.58 / 5.96 |
| Memgraph | 1.41 / 6.48 | 2.32 / 10.5 | 0.91 / 2.88 | 1.59 / 4.16 |
| FalkorDB | 2.00 / 9.35 | 2.31 / 6.59 | 0.59 / 2.69 | 2.14 / 3.35 |
| ArcadeDB | 1.75 / 7.44 | 2.95 / 8.29 | 2.24 / 5.93 | 2.86 / 7.52 |
| NebulaGraph | 5.05 / 21.4 | 12.9 / 48.9 | 3.46 / 13.0 | 10.4 / 30.7 |
| JanusGraph | 11.3 / 53.3 | 19.2 / 75.5 | 6.70 / 28.9 | 14.4 / 40.3 |
| ehgraph over Bolt ‡ | not run | not run | 48.1 / 85.1 | 50.8 / 90.8 |

**Shortest directed path, max depth 6 (ms, p50 / p99; 100 ops, so p99 ≈ maximum)**

| Engine | amd64 M | arm64 M | amd64 S | arm64 S |
|---|---:|---:|---:|---:|
| ehgraph (HTTP) | 21.2 / 171 | 25.0 / 175 | 1.42 / 8.21 | 3.21 / 10.6 |
| Neo4j CE | 0.54 / 0.83 | 2.54 / 3.91 | 0.39 / 0.56 | 1.57 / 2.20 |
| Memgraph | 96.2 / 107 | 143 / 157 | 4.91 / 5.43 | 7.51 / 16.4 |
| FalkorDB | 28.2 / 57.5 | 7.38 / 13.8 | 1.38 / 2.34 | 2.60 / 3.44 |
| ArcadeDB | 0.53 / 3.27 | 1.40 / 4.70 | 0.55 / 2.97 | 1.41 / 4.03 |
| NebulaGraph | 2.59 / 15.4 | 6.67 / 29.0 | 0.96 / 11.5 | 4.39 / 17.1 |
| JanusGraph | 3,987 / 9,534 | 3,678 / 4,012 | 192 / 255 | 266 / 338 |
| ehgraph over Bolt ‡ | not run | not run | 60.1 / 167 [err 8] | 59.1 / 137 [err 8] |

**PageRank, whole graph (wall time in s), where the engine ships it.** Every engine was asked for damping 0.85, at most 50 iterations and tolerance 1e-6. The APIs accept different subsets of these parameters, so **the times measure different amounts of work and are not directly comparable**. All three engines' scores passed the accuracy check.

| Engine | amd64 M (s) | arm64 M (s) | amd64 S (s) | arm64 S (s) | Parameters the API accepted |
|---|---:|---:|---:|---:|---|
| ehgraph (HTTP) | n/a | n/a | n/a | n/a | n/a — ehgraph has no built-in PageRank |
| Neo4j CE | n/a | n/a | n/a | n/a | n/a — Neo4j Community ships no graph algorithms (GDS is a separate plugin) |
| Memgraph | 0.91 | 0.99 | 0.10 | 0.14 | damping 0.85; max_iterations 50; tolerance 1e-06 |
| FalkorDB | 1.56 | 0.51 | 0.073 | 0.078 | note algo.pageRank accepts no damping/iteration/tolerance arguments; FalkorDB defaults used |
| ArcadeDB | n/a | n/a | n/a | n/a | n/a — ArcadeDB ships no PageRank function |
| NebulaGraph | n/a | n/a | n/a | n/a | n/a — NebulaGraph PageRank needs the separate Spark-based nebula-algorithm |
| JanusGraph | 93.2 | 143 | 12.2 | 16.9 | damping 0.85; iterations 50; tolerance n/a (fixed iteration count) |

### 3.6 Charts

The charts are generated by the harness from the same result files. A grey bar would mark an incomplete or incorrect result; the only one is ehgraph over Bolt at size S.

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

**Size M**

| Engine | Host | ops/s @1 | ops/s @8 | ops/s @32 | p50 @32 (ms) | p99 @32 (ms) | Client CPU @32 (cores) |
|---|---|---:|---:|---:|---:|---:|---:|
| ehgraph (HTTP) | amd64 | 3,753 | 20,120 | 37,299 | 0.77 | 1.73 | 21.7 |
| ehgraph (HTTP) | arm64 | 893 | 10,058 | 33,165 | 0.89 | 2.11 | 14.9 |
| Neo4j CE | amd64 | 4,225 | 25,887 | 36,043 | 0.80 | 2.17 | 17.5 |
| Neo4j CE | arm64 | 573 | 7,929 | 29,224 | 1.00 | 2.72 | 11.4 |
| Memgraph | amd64 | 5,681 | 24,409 | 36,903 | 0.60 | 5.42 | 14.1 |
| Memgraph | arm64 | 2,314 | 34,748 | 43,494 | 0.62 | 2.51 | 12.7 |
| FalkorDB | amd64 | 9,303 | 57,114 | 75,501 | 0.35 | 0.89 | 9.30 |
| FalkorDB | arm64 | 942 | 21,175 | 52,737 | 0.58 | 1.18 | 7.01 |
| ArcadeDB | amd64 | 3,722 | 23,595 | 34,334 | 0.83 | 1.85 | 20.7 |
| ArcadeDB | arm64 | 1,025 | 11,318 | 29,493 | 1.00 | 2.62 | 13.5 |
| NebulaGraph | amd64 | 3,688 | 19,477 | 15,764 | 0.73 | 62.0 | 2.92 |
| NebulaGraph | arm64 | 433 | 11,299 | 14,524 | 1.10 | 46.8 | 2.48 |
| JanusGraph | amd64 | 2,972 | 4,878 | 5,629 | 5.25 | 12.3 | 3.79 |
| JanusGraph | arm64 | 321 | 5,900 | 13,828 | 2.20 | 4.28 | 5.87 |

**Size S**

| Engine | Host | ops/s @1 | ops/s @8 | ops/s @32 | p50 @32 (ms) | p99 @32 (ms) | Client CPU @32 (cores) |
|---|---|---:|---:|---:|---:|---:|---:|
| ehgraph (HTTP) | amd64 | 3,739 | 18,454 | 30,726 | 0.94 | 2.10 | 20.5 |
| ehgraph (HTTP) | arm64 | 1,024 | 10,276 | 33,195 | 0.89 | 2.11 | 15.0 |
| Neo4j CE | amd64 | 4,156 | 24,556 | 36,143 | 0.81 | 2.11 | 17.4 |
| Neo4j CE | arm64 | 825 | 8,102 | 29,441 | 0.98 | 2.71 | 11.4 |
| Memgraph | amd64 | 5,601 | 30,061 | 33,207 | 0.71 | 6.71 | 14.2 |
| Memgraph | arm64 | 2,715 | 35,088 | 44,698 | 0.60 | 2.45 | 12.9 |
| FalkorDB | amd64 | 9,658 | 41,596 | 50,962 | 0.44 | 4.21 | 7.61 |
| FalkorDB | arm64 | 772 | 22,601 | 54,274 | 0.57 | 1.14 | 7.10 |
| ArcadeDB | amd64 | 3,485 | 21,660 | 31,769 | 0.91 | 2.00 | 20.0 |
| ArcadeDB | arm64 | 1,218 | 10,845 | 30,093 | 0.97 | 2.60 | 13.6 |
| NebulaGraph | amd64 | 3,800 | 20,128 | 16,170 | 0.71 | 62.1 | 2.97 |
| NebulaGraph | arm64 | 438 | 11,690 | 15,054 | 1.06 | 46.4 | 2.53 |
| JanusGraph | amd64 | 2,280 | 15,578 | 25,501 | 1.12 | 5.67 | 8.89 |
| JanusGraph | arm64 | 340 | 6,117 | 14,505 | 2.12 | 3.69 | 6.06 |
| ehgraph over Bolt ‡ | amd64 | 23.6 | 192 | 769 | 41.1 | 43.2 | 0.51 |
| ehgraph over Bolt ‡ | arm64 | 23.8 | 190 | 763 | 41.9 | 43.3 | 0.51 |

**Observations (size M):**

- **Single client.** Every engine served fewer single-client 1-hop operations per second on arm64 than on amd64.
  - For example: FalkorDB 9,303 against 942 ops/s; Neo4j 4,225 against 573 ops/s; ehgraph 3,753 against 893 ops/s.
  - The 1-hop median was also higher on arm64 for every engine.
  - Not every single-operation figure was worse on arm64. Memgraph's point-read median was lower on arm64 (0.084 against 0.11 ms), and so was FalkorDB's shortest-path median (7.38 against 28.2 ms).
  - The data shows a host and client effect common to all engines. It does not show which part of the arm64 setup causes it.
- **32 clients.** The gap narrows or reverses at 32 clients.
  - Memgraph (43,494 against 36,903 ops/s) and JanusGraph (13,828 against 5,629 ops/s) were faster on arm64.
  - FalkorDB stayed highest on both hosts.
- **Client-limited results.** After the database's 8-CPU quota, about 24 cores remain for the client on amd64 and about 12 on arm64 [236].
  - On amd64 at 32 clients, the client used 20.7 cores for ArcadeDB, 21.7 for ehgraph and 17.5 for Neo4j. Those three engines and Memgraph form a cluster at 34,334–37,299 ops/s.
  - On arm64 the client used 11.4–14.9 cores for the same four engines, at or above the free cores.
  - **These 32-client figures are client-limited, and the ranking within the cluster should not be read as an engine ranking.**
- **Server-side limits.**
  - NebulaGraph's throughput fell from 8 to 32 clients on both sizes on amd64, with the client using under 3 cores. Its p99 at 32 clients was 62.0 ms (amd64) and 46.8 ms (arm64), the highest of the seven.
  - JanusGraph's 32-client throughput on amd64 dropped from 25,501 ops/s at S to 5,629 ops/s at M, with the client using 3.79 cores.

### 3.8 Footprint

Memory is cgroup anonymous RSS. The peak column is the cgroup's peak memory during load and includes page cache. Disk is the size of the database's data volume after load.

**Size M**

| Engine | Host | RSS idle, before load (MiB) | RSS after load (MiB) | RSS after benchmark (MiB) | cgroup memory peak during load, incl. page cache (MiB) | Data volume after load (MiB) |
|---|---|---:|---:|---:|---:|---:|
| ehgraph (HTTP) | amd64 | – | 4,080 | 7,132 | 4,637 | 297 |
| ehgraph (HTTP) | arm64 | 1 | 4,129 | 6,968 | 4,667 | 297 |
| Neo4j CE | amd64 | 3,635 | 3,824 | 3,992 | 4,458 | 900 |
| Neo4j CE | arm64 | 3,612 | 3,804 | 3,965 | 4,312 | 900 |
| Memgraph | amd64 | 527 | 811 | 780 | 1,321 | 141 |
| Memgraph | arm64 | 522 | 754 | 745 | 1,079 | 141 |
| FalkorDB | amd64 | 1 | 164 | 127 | 694 | 0.00 |
| FalkorDB | arm64 | 8 | 484 | 162 | 759 | 0.00 |
| ArcadeDB | amd64 | 89 | 135 | 261 | 6,300 | 78.3 |
| ArcadeDB | arm64 | 91 | 135 | 240 | 5,940 | 95.9 |
| NebulaGraph | amd64 | 54 | 320 | 281 | 690 | 172 |
| NebulaGraph | arm64 | 55 | 344 | 404 | 667 | 173 |
| JanusGraph | amd64 | 5,304 | 5,470 | 5,644 | 5,704 | 103 |
| JanusGraph | arm64 | 5,364 | 5,665 | 5,787 | 5,841 | 111 |

**Size S**

| Engine | Host | RSS idle, before load (MiB) | RSS after load (MiB) | RSS after benchmark (MiB) | cgroup memory peak during load, incl. page cache (MiB) | Data volume after load (MiB) |
|---|---|---:|---:|---:|---:|---:|
| ehgraph (HTTP) | amd64 | – | 414 | 766 | 471 | 29.0 |
| ehgraph (HTTP) | arm64 | 1 | 442 | 748 | 496 | 29.0 |
| Neo4j CE | amd64 | 3,635 | 3,716 | 3,913 | 4,145 | 516 |
| Neo4j CE | arm64 | 3,611 | 3,694 | 3,853 | 3,967 | 516 |
| Memgraph | amd64 | 527 | 700 | 640 | 1,292 | 14.2 |
| Memgraph | arm64 | 517 | 657 | 600 | 833 | 14.2 |
| FalkorDB | amd64 | 7 | 163 | 42 | 203 | 0.00 |
| FalkorDB | arm64 | 8 | 158 | 62 | 170 | 0.00 |
| ArcadeDB | amd64 | 56 | 129 | 251 | 1,608 | 67.5 |
| ArcadeDB | arm64 | 89 | 129 | 227 | 1,494 | 67.5 |
| NebulaGraph | amd64 | 55 | 120 | 197 | 309 | 23.1 |
| NebulaGraph | arm64 | 55 | 155 | 271 | 282 | 23.1 |
| JanusGraph | amd64 | 5,304 | 5,413 | 5,539 | 5,579 | 28.4 |
| JanusGraph | arm64 | 5,371 | 5,540 | 5,743 | 5,613 | 28.5 |

**Reading the footprint:**

- **Neo4j and JanusGraph.** Their RSS is dominated by memory they reserve at start-up, before any data is loaded. Neo4j had 3,635 MiB resident when idle on amd64 (heap set to 40% and page cache to 30% of the limit). JanusGraph had 5,304 MiB (heap set to 60%). Their RSS mostly reflects that configuration, not data size. Neo4j's volume already held 516 MiB before load.
- **ehgraph grows with the data.**
  - Its RSS after load went from 414 MiB at S to 4,080 MiB at M on amd64.
  - It grew further during the benchmark, to 7,132 MiB at M on amd64 (6,968 MiB on arm64), against an 8 GiB limit.
  - The harness gave its cached head view up to 40% of the memory limit [236].
  - It was the highest data-driven memory use in the test.
- **Smallest after-load RSS.** ArcadeDB (135 MiB at M), FalkorDB (164 MiB amd64) and NebulaGraph (320 MiB amd64). ArcadeDB's cgroup peak during load was much higher: 6,300 MiB on amd64.
- **FalkorDB disk** is 0.00 MiB for the reason given in Section 3.3.

### 3.9 ehgraph over Bolt (reported separately)

ehgraph's optional Bolt listener was measured at size S on both hosts, using the official Neo4j Python driver and the same Cypher text as Neo4j. Its results reflect a **known defect**, not the engine. The listener does not set `TCP_NODELAY` and writes each Bolt message separately, so the client's delayed ACK stalls responses by about 40 ms. The project tracks this as noetl/ehgraph#33 [235].

- **Read latency.** The median for every read workload was about 41–60 ms on both hosts. Through the HTTP endpoint, the same point reads took 0.24 ms (amd64) and 0.91 ms (arm64).
- **Throughput.** The 32-client 1-hop throughput was 769 ops/s (amd64) and 763 ops/s (arm64), with the client almost idle (0.51 cores).
- **Writes.** Single Cypher writes (`MATCH … CREATE`) had a median of 250 ms (amd64) and 271 ms (arm64). The HTTP `graph.upsert` path took 1.60 ms and 14.1 ms at the same size.
- **Shortest path was incomplete** on both hosts: 8 of 100 queries failed with "pattern expansion budget exhausted" from ehgraph's Cypher engine.
- Bulk load went through the HTTP `graph.upsert` tool and is not a Bolt measurement.

### 3.10 Caveats

- **Single node, Community/free editions.** Each engine ran as one instance with near-default settings. Clustering, replication, HA failover, enterprise security and production tuning were not exercised. Neo4j is Community 5.26.35, which has no GDS. JanusGraph used BerkeleyDB JE, which does not represent a Cassandra or ScyllaDB deployment.
- **Small graphs.** M (about 1.1 million elements) fits easily in memory for every engine. Results at production scale, or for graphs larger than RAM, may differ materially.
- **Python client overhead.** Every operation goes through a Python driver, which adds per-call cost and compresses differences below one millisecond. Client and database share the host.
  - At 32 clients, the client used up to 21.7 cores on amd64 and 14.9 cores on arm64.
  - Several 32-client results are therefore close to client-bound (Section 3.7).
  - The clients are closed-loop, which understates latency under load compared with an open arrival rate.
- **arm64 single-client latency was higher across all engines.** On arm64, the 1-hop median was higher, and single-client 1-hop throughput lower, for every engine through its main interface. This is a host and client effect common to all engines. Our data does not isolate its cause, and it should not be read as an engine-specific arm64 weakness.
- **Durability defaults differ** (Section 3.3), so write latencies are not like-for-like.
- **PageRank stopping rules differ.**
  - Memgraph honoured damping, a 50-iteration cap and a 1e-6 tolerance.
  - JanusGraph's TinkerPop `pageRank()` ran a fixed 50 iterations.
  - FalkorDB's `algo.pageRank` accepts no parameters and used its own defaults.
  - The wall times measure different amounts of work. ehgraph, Neo4j CE, ArcadeDB and NebulaGraph have no built-in PageRank.
- **Per-query timeouts are enforced differently.**
  - Neo4j, Memgraph, FalkorDB and JanusGraph cancel a timed-out query on the server.
  - ehgraph and NebulaGraph rely on the client giving up, so the server may keep working on an abandoned query.
  - ArcadeDB has a server setting applied, but its enforcement was not tested in this evaluation.
  - No query timed out in the runs reported here.
- **Memgraph and ArcadeDB had a global 30-second server timeout.** It also applied to load batches and, for Memgraph, to PageRank. No failures resulted.
- **Idiomatic queries differ.** Semantics were fixed, but each engine used its normal syntax: Cypher `WITH DISTINCT`, Memgraph `*BFS`, nGQL `GO … STEPS`, ArcadeDB `TRAVERSE`, Gremlin `repeat()`. The correctness checks confirm that all returned the same answers.
- **ehgraph over Bolt** was measured separately. It is impaired by noetl/ehgraph#33 [235], and its shortest-path workload was incomplete (8 errors per host).
- **One run per configuration.** Run-to-run variance was not measured. Treat small differences as ties.

### 3.11 Limitations and next steps

**Limitations.**

- **Single node only.** No cluster, replication or HA failover was tested.
- **Durability not normalised.** ehgraph, Neo4j and JanusGraph sync on every commit by default; Memgraph, FalkorDB, NebulaGraph and ArcadeDB do not (Section 3.3). Write results compare different guarantees.
- **Some engine versions are older than the latest.** NebulaGraph 3.8.0 dates from May 2024; it is still the release marked "Latest" on the project's GitHub releases page [245]. Versions used for the others: Neo4j CE 5.26.35, Memgraph 3.9.0, FalkorDB 4.22.6, ArcadeDB 26.12.1, JanusGraph 1.2.0, ehgraph 0.1.0 (image `e709836`) (Section 3.2). Latest releases as of 11 Dec 2026: Neo4j 2026.11.0 (10 Dec) and 5.26.35 LTS (8 Dec) [^vg1-20][^vg1-21]; Memgraph 3.15.0 (9 Dec) [^vg1-22]; FalkorDB 6.2.1 marked Latest, with 4.24.0 (10 Dec) on the 4.x line [^vg1-23]; ArcadeDB 26.12.1 [^vg1-24]; JanusGraph 1.2.0 [^vg1-25]. Neo4j (on the 5.26 LTS line), ArcadeDB and JanusGraph were current; Memgraph and FalkorDB were not.
- **32-client results are client-bound for the fastest engines** (Sections 3.7 and 3.10).
- **One run per configuration.** No repeat runs and no confidence intervals.
- **Unexplained arm64 FalkorDB anomaly.** At M, FalkorDB's shortest-path median was lower on arm64 than on amd64 (7.38 against 28.2 ms), and its RSS after load was higher on arm64 (484 against 164 MiB). We have no explanation for either.
- **No TLS or authentication.** All benchmarks ran without TLS and without authentication.

**Next steps.**

1. Proof of concept on the organisation's own workload and data.
2. Cluster and HA tests (replication, failover, read scaling) for the shortlisted engines.
3. Durability-normalised write tests (sync every commit on every engine, then the production setting).
4. Repeated runs with confidence intervals.

---

## 4. Comparison matrix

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
| **ArcadeDB** | Multi-model; SQL, Cypher, Gremlin, GraphQL, MongoDB, Redis; Bolt and PostgreSQL wire protocols [154][155] | Embedded or server; HA via Apache Ratis (Raft) [157] | None for graph data (full copy per node) [158] | Raft leader plus replicas; automatic failover [157] | Apache 2.0, no enterprise edition [164] | None (AWS Marketplace machine image) [156] | Official Helm chart [162] |
| **Cosmos DB Gremlin** | Property graph; Gremlin subset (TinkerPop 3.4-era drivers) [170] | Managed; RU-based partitioned containers [171] | Partition key required; 20 GB per logical partition [171][172] | Multi-region including multi-region writes [176] | Commercial (consumption) [175] | Managed only | n/a |
| **Amazon Neptune** | Property graph (Gremlin, openCypher) and RDF (SPARQL); Analytics: openCypher, algorithms, vectors [185][188] | Managed; one writer plus up to 15 read replicas on shared storage [185] | None (storage up to 128 TiB) [190] | Multi-AZ failover; Global Database (up to 5 secondary regions) [194][191] | Commercial (consumption) [203] | Managed only | n/a |
| **GraphDB** | RDF 1.1, SPARQL 1.1, RDF-star; reasoning; GraphQL [123][136] | Single node (Free); Raft cluster (EE) [124] | None documented (replication only) [124] | Raft leader/followers; multi-region secondary clusters (EE) [124][125] | Proprietary: Free and Enterprise [130] | SaaS on AWS and Azure marketplaces [123] | Official Helm chart [133] |
| **ehgraph** | Labeled property graph (one label per node); openCypher subset; MCP/HTTP tools; optional Bolt [212][219] | Single process; append-only log, in-memory graph; also embeddable [211][218] | Deferred by design [216] | None today; replicas and warm standby not built [210][216] | Apache 2.0 [209] | None | Plain StatefulSet manifests, `replicas: 1`; no Helm chart [211][214] |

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
  - NebulaGraph Algorithm (Spark GraphX) [45].
  - MCP server and GraphRAG offerings [26].
- **Managed.** NebulaGraph Cloud runs the 5.2 engine, with AWS documented [44]. Azure: an Azure Marketplace listing for Nebula Graph Cloud exists [^vg5-38]; GCP: no listing found.
- **Risk.** The open-source line has had no release since 3.8.0 (source archive dated May 2024) [25], while features ship in the closed 5.x line. A self-hosted open-source deployment would be on a stagnant codebase.
- **ehgraph vs NebulaGraph.** NebulaGraph is a proven distributed design for very large graphs. ehgraph offers none of its scale-out. Both are Apache 2.0 in their open forms. ehgraph's Cypher subset is closer to openCypher than OSS nGQL in some areas (e.g. Bolt support), but narrower overall [212].

**Measured results (NebulaGraph OSS 3.8.0, single pod; Section 3).**

- **Correctness.** Passed every correctness check on both hosts and at both sizes.
- **Bulk load.** Fastest of the seven engines: 208,408 elements/s at M on amd64 and 133,415 on arm64.
- **Reads (amd64, M).** Mid-field: point 0.25 ms, 1-hop 0.33 ms, 3-hop 5.05 ms and shortest path 2.59 ms (p50). On arm64 the medians were 2.04, 2.27, 12.9 and 6.67 ms.
- **Concurrency.**
  - 1-hop throughput peaked at 8 clients (19,477 ops/s on amd64) and fell at 32 clients (15,764 ops/s).
  - The client used only 2.92 cores, so the limit was on the server side.
  - Its p99 at 32 clients was the highest of the seven: 62.0 ms (amd64) and 46.8 ms (arm64).
- **Writes.** 0.30 ms p50 on amd64 and 3.48 ms on arm64. NebulaGraph does not sync its WAL on every write by default (Section 3.3), and nGQL sends each write as two statements in one request.
- **Footprint at M.** 320 MiB RSS and 172 MiB disk (amd64).
- **Timeouts** are enforced only by the client.
- **ehgraph versus NebulaGraph (measured):**
  - ehgraph had lower point and 1-hop medians on both hosts (amd64 M: 0.23 against 0.25 ms and 0.26 against 0.33 ms; arm64 M: 0.89 against 2.04 ms and 0.99 against 2.27 ms).
  - ehgraph more than doubled NebulaGraph's 32-client throughput (37,299 against 15,764 ops/s on amd64).
  - NebulaGraph was faster on 3-hop (5.05 against 9.63 ms) and shortest path (2.59 against 21.2 ms).
  - NebulaGraph loaded faster and used much less memory (320 against 4,080 MiB at M).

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
- **Deep traversal.** The strongest engine for deep traversal in our runs.
  - On amd64 at M it had the lowest 3-hop median (1.21 ms) and the lowest shortest-path p99 (0.83 ms, median 0.54 ms).
  - Its shortest-path p99 was also the lowest of the seven on arm64 (3.91 ms).
- **Simple reads (amd64, M).** Point 0.30 ms and 1-hop 0.37 ms (p50).
- **Concurrency.** 32-client 1-hop throughput was 36,043 ops/s (amd64) and 29,224 ops/s (arm64). On amd64 the client used 17.5 cores, so the result is probably client-limited (Section 3.7).
- **Writes.** 0.80 ms p50 / 1.80 ms p99 (amd64) and 3.62 / 9.08 ms (arm64), with the transaction log made durable on each commit.
- **Bulk load.** 52,676 elements/s (amd64) and 34,688 (arm64).
- **Footprint at M.**
  - RSS was 3,824 MiB, of which 3,635 MiB was already resident when idle: the configured heap and page cache.
  - Disk was 900 MiB, of which 516 MiB was present before load.
- **PageRank.** Not available in Community (no GDS).
- **ehgraph versus Neo4j (measured).** Both make every commit durable, so this is the closest like-for-like write comparison in the test.
  - Neo4j's single writes were faster (0.80 against 1.47 ms on amd64; 3.62 against 14.5 ms on arm64).
  - Neo4j was much faster on 3-hop (1.21 against 9.63 ms) and shortest path (0.54 against 21.2 ms).
  - ehgraph had lower point and 1-hop medians on both hosts (amd64: 0.23 against 0.30 ms and 0.26 against 0.37 ms).
  - 32-client throughput was similar (37,299 against 36,043 ops/s on amd64; 33,165 against 29,224 on arm64).
  - ehgraph loaded faster (81,209 against 52,676 elements/s on amd64).
  - RSS was similar at M (4,080 against 3,824 MiB), for different reasons: ehgraph's grows with the data, while Neo4j's is mostly pre-reserved.

### 5.4 Memgraph

- **Data model & query languages.** Property graph with an openCypher dialect.
  - Documented differences from Neo4j include built-in BFS/DFS/weighted shortest path in place of `shortestPath`, and some unsupported functions [71].
  - MAGE is an algorithm library of query modules (C/C++/Python) [72].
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
  - On amd64 at M: point 0.11 ms, 1-hop 0.16 ms, 2-hop 0.16 ms and 3-hop 1.41 ms (p50).
  - Its point-read median on arm64 (0.084 ms) was the lowest of any engine on that host.
- **Shortest path was slow.** The median was 96.2 ms (amd64) and 143 ms (arm64) at M, against 4.91 ms and 7.51 ms at S.
- **Concurrency.**
  - 32-client throughput was 36,903 ops/s on amd64 (client: 14.1 cores).
  - On arm64 it reached 43,494 ops/s, second only to FalkorDB.
- **Writes.** 0.12 ms p50 (amd64). By default the WAL is fsynced only every 100,000 transactions (Section 3.3).
- **Bulk load.** 88,160 elements/s (amd64) and 69,614 (arm64).
- **PageRank.** 0.91 s at M on amd64, with all three requested parameters honoured. Scores passed the accuracy check.
- **Footprint at M.** 811 MiB RSS after load (527 MiB idle) and 141 MiB disk (amd64).
- **ehgraph versus Memgraph (measured):**
  - Memgraph had lower point, 1-hop, 2-hop and 3-hop medians on both hosts.
  - 32-client throughput was similar on amd64 (37,299 against 36,903 ops/s) but higher for Memgraph on arm64 (43,494 against 33,165).
  - ehgraph's shortest-path median was lower (21.2 against 96.2 ms on amd64; 25.0 against 143 ms on arm64), but its p99 was higher (171 against 107 ms on amd64).
  - Memgraph used much less memory (811 against 4,080 MiB).
  - Write latencies are not comparable, because ehgraph fsyncs every write.

### 5.5 FalkorDB

- **Data model & query languages.**
  - Property graph represented as sparse adjacency matrices (GraphBLAS) [90].
  - openCypher with documented limitations, e.g. LIMIT does not bound eager writes [91].
  - Runs as a module of Valkey or Redis 8+, accessed over RESP or Bolt [104].
  - Range, full-text and vector indexes.
- **Architecture.**
  - A single process; each graph is one Redis key [93].
  - The v6 line replaces the 4.22 C engine. Don't mix 4.x and 6.x nodes in one replication group [89][92].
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
- **Simple reads.** The fastest engine for simple reads on amd64. At M: point 0.068 ms, 1-hop 0.089 ms and 2-hop 0.10 ms (p50).
- **Concurrency.**
  - Highest 32-client throughput on both hosts: 75,501 ops/s (amd64) and 52,737 ops/s (arm64) at M.
  - The client used 9.30 cores on amd64, well below the client limit seen for other engines.
- **arm64.** Single-client latencies were much higher (point 0.95 ms, 1-hop 1.16 ms at M), in line with the host effect seen for all engines.
- **Deeper queries.**
  - 3-hop was 2.00 ms (amd64).
  - The shortest-path median rose from 1.38 ms at S to 28.2 ms at M on amd64. On arm64 it was 7.38 ms at M.
- **Bulk load.** 35,091 elements/s (amd64), the second-slowest of the seven.
- **Writes.** 0.11 ms p50 (amd64), with no AOF and RDB snapshots only (Section 3.3).
- **PageRank.** 1.56 s at M on amd64, using FalkorDB's own defaults because the API takes no parameters. Scores passed the accuracy check.
- **Footprint at M.** 164 MiB RSS (amd64) and 484 MiB (arm64). Disk was 0.00 MiB because no snapshot had been written; FalkorDB held no durable copy at measurement time.
- **ehgraph versus FalkorDB (measured):**
  - On amd64, FalkorDB had lower medians on every read workload except shortest path at M (ehgraph 21.2 against 28.2 ms).
  - On arm64, ehgraph had slightly lower point and 1-hop medians (0.89 against 0.95 ms and 0.99 against 1.16 ms), and FalkorDB was faster on shortest path (7.38 against 25.0 ms).
  - FalkorDB's 32-client throughput was about double ehgraph's on amd64 (75,501 against 37,299 ops/s).
  - ehgraph loaded faster (81,209 against 35,091 elements/s) but used far more memory (4,080 against 164 MiB).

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
  - Official Docker image.
  - No official Helm chart or operator; a community Bitnami chart exists.
  - Metrics go to JMX, Graphite, CSV and similar, with **no native Prometheus** [148].
  - Operating JanusGraph means operating at least two distributed systems: the storage backend and the index backend.
- **Licensing & cost.**
  - Apache 2.0 (code) and CC-BY-4.0 (docs); an LF AI & Data project [149].
  - No enterprise edition. Commercial support comes from third parties only.
- **Ecosystem.**
  - SparkGraphComputer for OLAP on Cassandra or HBase data [150].
  - TinkerPop drivers for Java, Python and .NET.
  - No vector search.
- **Managed.** None first-party. It can be self-run on managed backends such as Bigtable [151].
- **ehgraph vs JanusGraph.** JanusGraph scales storage almost without limit, but with eventual-consistency trade-offs and heavy operational complexity. ehgraph gives serializable, fsync-acknowledged writes on one node [211][213], with a far simpler operational footprint, but at bounded scale.

**Measured results (JanusGraph 1.2.0 with BerkeleyDB JE; Section 3).**

- **Correctness.** Passed every correctness check on both hosts and at both sizes. The BerkeleyDB backend is single-machine and does not represent a Cassandra or ScyllaDB deployment.
- **Slowest engine on most workloads at M.**
  - Bulk load: 27,687 elements/s (amd64) and 23,760 (arm64).
  - 3-hop: 11.3 ms (amd64) and 19.2 ms (arm64).
  - Shortest path: 3,987 ms p50 and 9,534 ms p99 (amd64), 3,678 ms p50 (arm64).
- **Concurrency.**
  - 32-client throughput on amd64 fell from 25,501 ops/s at S to 5,629 ops/s at M, with the client using only 3.79 cores. The limit was on the server side.
  - On arm64 it reached 13,828 ops/s at M.
- **Writes.** 0.91 ms p50 (amd64). With the BerkeleyDB JE backend used here, JE's default SYNC policy (log flushed on commit) applies [^vg1-16][^vg1-17].
- **PageRank.** 93.2 s at M on amd64. TinkerPop's OLAP computer ran a fixed 50 iterations. Scores passed the accuracy check, but the time is not comparable with other engines.
- **Footprint.** The highest RSS of the seven: 5,470 MiB at M on amd64, of which 5,304 MiB was already resident when idle (heap set to 60% of the limit). Disk was 103 MiB.
- **ehgraph versus JanusGraph (measured):**
  - ehgraph was faster on every read workload's median, on bulk load and on 32-client throughput, on both hosts.
    - amd64 M: 1-hop 0.26 against 0.48 ms; shortest path 21.2 against 3,987 ms.
    - 32-client throughput: 37,299 against 5,629 ops/s.
  - JanusGraph had a lower 3-hop p99 on amd64 (53.3 against 56.2 ms) and faster single writes (0.91 against 1.47 ms), with unverified durability.

### 5.8 ArcadeDB

- **Data model & query languages.** Multi-model [154][155]:
  - **Models:** graph, document, key/value, time-series, vector and geospatial.
  - **Query languages:** SQL, Cypher, Gremlin, GraphQL, the MongoDB query language and Redis commands.
  - **Protocols:** HTTP/JSON, gRPC, Bolt and the PostgreSQL wire protocol, plus an MCP server.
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
  - Lowest shortest-path median of the seven on both hosts at M: 0.53 ms (amd64) and 1.40 ms (arm64).
  - Fast 3-hop: 1.75 ms (amd64).
  - Sub-millisecond point and 1-hop reads on amd64: 0.32 ms and 0.42 ms.
- **Bulk load.** 83,060 elements/s (amd64) and 84,098 (arm64), about the same on both hosts.
- **Concurrency.** 32-client throughput was 34,334 ops/s (amd64) and 29,493 (arm64). On amd64 the client used 20.7 cores, so the result is probably client-limited.
- **Writes.** 0.49 ms p50 (amd64). By default the WAL is written but not flushed at commit (`txWalFlush` = 0; 2 = fsync) [^vg6-27].
- **Footprint.**
  - The lowest RSS after load: 135 MiB at M on both hosts. Disk was 78.3 MiB (amd64).
  - The cgroup memory peak during load reached 6,300 MiB on amd64, so size the container for the load peak, not the steady state.
- **Timeouts** were enforced by the client. The server setting (`command.timeout`, default 0 = no timeout) exists [^vg6-27]. It was applied, but this run did not check that it was enforced. ArcadeDB has no built-in PageRank.
- **ehgraph versus ArcadeDB (measured):**
  - ehgraph had lower point and 1-hop medians on both hosts (amd64 M: 0.23 against 0.32 ms and 0.26 against 0.42 ms).
  - ehgraph had slightly higher 32-client throughput (37,299 against 34,334 ops/s amd64; 33,165 against 29,493 arm64).
  - ArcadeDB was much faster on 3-hop (1.75 against 9.63 ms) and shortest path (0.53 against 21.2 ms).
  - Both loaded at a similar rate on amd64 (83,060 against 81,209 elements/s), but ArcadeDB was faster on arm64 (84,098 against 39,552).
  - ArcadeDB used a fraction of the memory and disk (135 against 4,080 MiB RSS; 78.3 against 297 MiB disk).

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
  - **Bolt latency.** The Bolt listener currently adds about 40 ms to every request, because it does not set TCP_NODELAY and sends replies in several writes. The project tracks this as noetl/ehgraph#33 [235]. Until it is fixed, ehgraph's Bolt results reflect this defect rather than the engine, so we report them separately from the HTTP tools/Cypher endpoint.
  - **Cypher writes.** Single Cypher writes are currently much slower than the same writes through the `graph.upsert` tool endpoint. Bulk or CDC-style ingestion should use the tool endpoint for now.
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

Two of its current performance defects need fixing before any Bolt-based or Cypher-write-heavy use: the Bolt latency issue [235] and slow single Cypher writes.

**Measured results (ehgraph 0.1.0, image `ghcr.io/noetl/ehgraph:e709836`, HTTP tools / Cypher endpoint; Section 3).**

- **Correctness.** Passed every correctness check on both hosts and at both sizes.
- **Where it is competitive:**
  - **Point and 1-hop reads.** Medians at M were 0.23 ms and 0.26 ms on amd64, third of seven behind FalkorDB and Memgraph. On arm64 they were 0.89 ms and 0.99 ms, second behind Memgraph.
  - **Throughput under concurrency.** At M, 32-client 1-hop throughput was 37,299 ops/s on amd64 (second, behind FalkorDB) and 33,165 ops/s on arm64 (third). The client used 21.7 cores on amd64, the most of any engine, so this result is probably client-limited.
  - **Bulk load.** 81,209 elements/s on amd64 and 39,552 on arm64, fourth of seven on both hosts.
- **Where it is behind:**
  - **3-hop.** Medians at M were 9.63 ms on amd64 and 13.1 ms on arm64, sixth of seven on both hosts. Its 3-hop p99 on amd64 was the highest of the seven (56.2 ms).
  - **Shortest path.** The median rose from 1.42 ms at S to 21.2 ms at M on amd64 (p99 171 ms). That is well behind ArcadeDB (0.53 ms), Neo4j (0.54 ms) and NebulaGraph (2.59 ms), though ahead of FalkorDB (28.2 ms), Memgraph (96.2 ms) and JanusGraph (3,987 ms).
  - **Single writes.** The slowest of the seven at M: 1.47 ms p50 on amd64 and 14.5 ms on arm64, through `graph.upsert` with an fsync per write. Neo4j, the other engine that makes every commit durable, took 0.80 ms and 3.62 ms. Single Cypher writes over Bolt took 250 ms p50 at S on amd64 (Section 3.9).
  - **Memory.** RSS after load grew from 414 MiB at S to 4,080 MiB at M, and reached 7,132 MiB after the M benchmark on amd64, close to the 8 GiB limit. This is the highest data-driven memory use in the test: Memgraph held 811 MiB and FalkorDB 164 MiB for the same graph. Disk at M was 297 MiB.
- **Bolt.** Measured separately and impaired by noetl/ehgraph#33 [235]. Read medians were 41–60 ms at S, and the shortest-path workload was incomplete (Section 3.9).
- **Timeouts.** ehgraph has no server-side per-query timeout; the client enforced it.

**ehgraph's measured position against each engine (size M; details in each profile):**

| Compared with | ehgraph ahead on | ehgraph behind on |
|---|---|---|
| Neo4j CE | point and 1-hop medians; bulk load; 32-client throughput (similar on amd64) | 3-hop; shortest path; single writes (both make every commit durable) |
| Memgraph | shortest-path median | point, 1-hop, 2-hop and 3-hop medians; memory; 32-client throughput on arm64 |
| FalkorDB | bulk load; shortest-path median on amd64; point and 1-hop medians on arm64 | all other reads on amd64; 2-hop, 3-hop and shortest path on arm64; 32-client throughput; memory |
| ArcadeDB | point and 1-hop medians; 32-client throughput | 3-hop; shortest path; load on arm64; memory and disk |
| NebulaGraph | point and 1-hop medians; 32-client throughput | bulk load; 3-hop; shortest path; memory |
| JanusGraph | every read median; bulk load; 32-client throughput | single writes; 3-hop p99 on amd64 |

Write comparisons other than with Neo4j involve different durability defaults (Section 3.3).

---

## 6. Commentary on the initial shortlist ranking

The ranking's methodology was not shared, and we make no assumptions about how its scores were derived. This section only tests the *order* against the documentary evidence gathered above, and lists factors that any single-score ranking can obscure.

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

### 6.2 What a single-score ranking can miss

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
  - 3-hop p99 exceeded 50 ms for two engines: ehgraph (56.2 ms amd64, 66.8 ms arm64) and JanusGraph (53.3 ms and 75.5 ms). NebulaGraph on arm64 came close (48.9 ms).
  - A 3-hop SLO on a graph this size is therefore engine-dependent even before replication and network hops are added.
- **Write latency (example: single-entity p99 ≤ 100 ms).**
  - Every engine's single-write p99 at M was below 20 ms on both hosts, through its main interface.
  - ehgraph's single Cypher writes over Bolt reached 715 ms p99 (amd64, S), so the interface matters as much as the engine.
  - Re-measure with replication acknowledgement and the production durability setting.
- **Shortest-path queries** varied by more than three orders of magnitude between engines at M (0.53 ms to 3,987 ms p50 on amd64). Give path queries their own SLI and SLO, separate from fixed-depth traversals.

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
| ArcadeDB | 135 | cgroup peak during load 6,300 MiB |
| FalkorDB | 164 | |
| NebulaGraph | 320 | |
| Memgraph | 811 | |
| Neo4j | 3,824 | mostly pre-reserved heap and page cache (3,635 MiB idle) |
| ehgraph | 4,080 | 7,132 MiB after the benchmark |
| JanusGraph | 5,470 | mostly pre-reserved heap (5,304 MiB idle) |

Two lessons for capacity planning:

- **Measure growth, not one snapshot.** Size containers for load peaks and post-workload growth, not only for the after-load figure. ArcadeDB's load peak and ehgraph's growth during the benchmark were both far above their after-load RSS.
- **Read reserved-memory engines differently.** For JVM and page-cache engines, RSS reflects configuration. Measure data-driven growth by comparing sizes; for example, Neo4j's RSS after load moved only from 3,716 MiB at S to 3,824 MiB at M on amd64.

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
[^vg6-16]: JanusGraph configuration reference — https://docs.janusgraph.org/configs/configuration-reference/ — accessed 2026-12-11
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

235. ehgraph issue #33, "Bolt: ~40 ms per request (no TCP_NODELAY, multi-write replies)" — https://github.com/noetl/ehgraph/issues/33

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
- **Published results.** The result set used here is in `bench/graph-db-eval/results-2026-12-09/`. Each per-run JSON file records the exact queries, image digests, database version, host details, limits and percentile summaries, so a rerun can be compared field by field. Raw per-operation samples are not committed, because of their size; `run.sh` regenerates them.
- **Disabled engines.** TigerGraph and GraphDB are disabled in the harness for licence reasons (Section 2.4). They have no adapter and no image.
