# Read-Only Mmap CSR Snapshots and Multi-Tenant Architecture

Last updated 2026-12-21.

How ehgraph's read-only mmap CSR snapshots ([PR #51](https://github.com/noetl/ehgraph/pull/51), `STORE_FORMAT` 2 -> 3) compare with other kinds of graph database, why they fit a multi-tenant cloud where tenants differ a lot in size, and why a folder of immutable files is an easier backup than a database export/import.

Related: [Architecture](Architecture), [Backups](Backups), [Performance](Performance), [Graph DB Evaluation](Graph-DB-Evaluation), [Graph DB Evaluation Report](Graph-DB-Evaluation-Report).

> **Status:** [PR #51](https://github.com/noetl/ehgraph/pull/51) is merged into `main` as [`fbc9594`](https://github.com/noetl/ehgraph/commit/fbc9594d059c8e52f8b8cdd23e5b59f4a2fa3008) (2026-12-21). [PR #49](https://github.com/noetl/ehgraph/pull/49) and [PR #50](https://github.com/noetl/ehgraph/pull/50) are open and waiting for owner review (checked 2026-12-21). The multi-tenant diagram in section 3 shows the target design that combines these three pieces. The tenant-container PoC ([PR #47](https://github.com/noetl/ehgraph/pull/47), #49, #50) currently opens LadybugDB `graph.lbdb` files, not ehgraph `graph.csr`.

## 1. Why read-only mmap CSR snapshots?

A format-3 snapshot stores a ready-built adjacency index, `graph.csr`, next to `nodes.arrow` and `edges.arrow`, so a reader maps it into memory and can answer queries at once. It does not rebuild the graph from Arrow. The read-only open takes no lock and writes nothing, and it checks the files against SHA-256 digests (fs-verity compatible) or, where the filesystem supports it, kernel fs-verity. Format-2 snapshots stay readable through the Arrow rebuild path.

```mermaid
flowchart LR
    subgraph V2["Format 2 snapshot (before)"]
        direction TB
        A1["nodes.arrow + edges.arrow"] --> A2["Read + parse Arrow"] --> A3["Rebuild graph and adjacency<br/>in private heap memory"] --> A4["Ready to query"]
    end
    subgraph V3["Format 3 snapshot (PR #51)"]
        direction TB
        B0["meta.json + nodes.arrow<br/>+ edges.arrow + graph.csr"] --> B1["Verify digests (SHA-256 / fs-verity)"] --> B2["mmap graph.csr read-only<br/>no lock, no writes, no rebuild"] --> B3["Ready to query"]
    end
```

At Size M (100,009 nodes / 999,954 edges), `graph.csr` is 16.80 MB, 9.4% of the Arrow bytes (`nodes.arrow` 19.68 MB, `edges.arrow` 158.56 MB).

## 2. Comparison with graph database categories on the market

Product details come from the [Graph DB Evaluation Report](Graph-DB-Evaluation-Report) ([#32](https://github.com/noetl/ehgraph/issues/32)). The comparison is qualitative. The only measured numbers on this page are ehgraph's own, in sections 5 and 6.

| Architecture | Example products | Tenant isolation model | Memory while a tenant is idle | Getting a graph ready to query | Backup and restore unit | Fit for many tenants of very different sizes |
|---|---|---|---|---|---|---|
| **ehgraph v3 read-only mmap CSR snapshots** | ehgraph ([PR #51](https://github.com/noetl/ehgraph/pull/51)) | One immutable snapshot folder per tenant; a reader maps only the tenant it serves | None for the tenant's graph: the folder sits in object storage until a reader claims it | Map `graph.csr` read-only: ~0.22 s on Linux/amd64 at Size M | A folder of immutable files (copy + digest check) | Strong: memory is used only by active tenants, and one snapshot format serves small and large tenants |
| **Monolithic graph servers** | Neo4j (CE single instance; EE Raft cluster) | One database or instance per tenant, or labels inside a shared database | The server keeps its heap and page cache reserved (Neo4j CE: about 3.6 GiB idle at Size M, see report section 3.8) | Server stays running with the store open | Database dump / backup command, then restore or import | Weak to medium: each always-on server pays its baseline memory even when its tenants are idle |
| **Multi-model graph servers** | ArcadeDB | Separate database per tenant on one server | Server process stays resident (ArcadeDB: about 86-90 MiB idle at Size M) | Server stays running | Database export / backup, then import | Medium: several databases per server, but tenants share one process and its memory |
| **RDBMS graph extensions** | PostgreSQL + Apache AGE + pgvector | Schema or database per tenant inside one cluster | The cluster stays running; graph traversals run as SQL joins or recursive queries | Cluster stays running; indexes live in tables | `pg_dump` / `pg_restore`, base backup + WAL | Medium: mature operations, but shared buffers and connections are sized for the peak, and graph hops cost joins |
| **In-memory graph modules** | Memgraph, FalkorDB | One instance or graph per tenant | Instance stays resident (Memgraph: about 0.5 GiB idle at Size M) | Load the graph into memory | Snapshot / dump files, or persistence files | Medium: fast queries, but memory is held for every loaded tenant |
| **ehgraph v2 / Arrow rebuild (baseline)** | ehgraph before PR #51 | One snapshot folder per tenant | None once released | Read Arrow and rebuild the graph in private heap: ~4.1 s and ~3.2 GiB at Size M | A folder of immutable files | Medium: same folder model, but each open is slow and memory-heavy |

## 3. Multi-tenant cloud setup: mixed tenant sizes, per-tenant sessions

Tenants differ in size. Tenant S has about 5,000 nodes, tenant M about 100,009 nodes / 999,954 edges, and a large tenant could be much bigger. Each tenant keeps its own data in its own immutable snapshot folder, and each active tenant's sessions run in the container that claimed that tenant. An idle tenant needs no running process.

```mermaid
flowchart TB
    subgraph OBJ["Object storage (S3 / GCS): immutable snapshot folders, one per tenant and version"]
        direction LR
        TS["Tenant S<br/>~5K nodes<br/>v1, v2"]
        TM["Tenant M<br/>100,009 nodes<br/>999,954 edges<br/>v1, v2"]
        TL["Tenant L<br/>large graph<br/>v1, v2"]
    end

    subgraph POOL["Warm pool of stateless reader containers (PR #50 router)"]
        direction LR
        C1["Container 1<br/>claimed by tenant M"]
        C2["Container 2<br/>claimed by tenant S"]
        C3["Container 3<br/>warm, unclaimed"]
    end

    RM["Tenant M sessions<br/>(Cypher, only tenant M data)"] --> RT["Warm-pool router<br/>tenant-scoped claim token"]
    RS["Tenant S sessions<br/>(Cypher, only tenant S data)"] --> RT
    RT -- "claim tenant M" --> C1
    RT -- "claim tenant S" --> C2

    TM -. "pull + SHA-256 verify (PR #49)" .-> C1
    TS -. "pull + SHA-256 verify (PR #49)" .-> C2

    C1 --> M1["mmap tenant M graph.csr<br/>read-only (PR #51)"]
    C2 --> M2["mmap tenant S graph.csr<br/>read-only (PR #51)"]
    M1 --> RL["New version published:<br/>map B, then atomic swap<br/>0.24 us p50, in-flight queries keep A"]
    C1 -- "idle timeout: release" --> C3
    C2 -- "idle timeout: release" --> C3
    C3 --> IDLE["Released tenant keeps<br/>no graph in memory"]
```

**Why this helps with mixed sizes**

- **Memory follows active tenants.** A claimed container holds only its own tenant's mapped snapshot. At Size M the mapped open used about 62 MiB resident, of which about 1 MiB was private heap; the rest is shareable, file-backed pages.
- **No shared heap between tenants.** Each tenant runs in its own container with its own lease token. In the PR #50 test, a lease for one tenant was refused (401) on another tenant's container.
- **Refresh without downtime.** A new snapshot version is mapped next to the old one and swapped in with one atomic pointer change (0.24 µs p50 on the AMD box). Queries already running finish on the old version.

**Contrast with always-on multi-tenant database servers**

```mermaid
flowchart LR
    subgraph SHARED["Always-on shared database server"]
        direction TB
        S1["Tenant S data"] --> SH["One shared process,<br/>shared heap / buffer pool"]
        S2["Tenant M data"] --> SH
        S3["Tenant L data"] --> SH
        S4["Idle tenants<br/>(still loaded or cached)"] --> SH
        SH --> N1["Noisy neighbor: one heavy tenant<br/>competes for shared memory and CPU"]
        SH --> N2["Sized for peak of all tenants,<br/>paid for while most are idle"]
    end
    subgraph SNAP["ehgraph snapshot folders + warm pool"]
        direction TB
        P1["Tenant S folder"] --> W["Pool sized for<br/>concurrently active tenants"]
        P2["Tenant M folder"] --> W
        P3["Tenant L folder"] --> W
        P4["Idle tenant folders<br/>stay in object storage"]
        W --> Q1["One tenant per container:<br/>separate memory and lease"]
        P4 --> Q2["Idle tenants use<br/>no reader memory"]
    end
```

## 4. Folder-based immutable backups vs database export/import

```mermaid
flowchart LR
    subgraph EH["ehgraph v3: folder-based snapshot"]
        direction TB
        E1["Snapshot folder<br/>meta.json<br/>nodes.arrow<br/>edges.arrow<br/>graph.csr"] --> E2["Copy the folder as is:<br/>rsync, S3 / GCS sync"]
        E2 --> E3["Check SHA-256 digests<br/>of every file"]
        E3 --> E4["Publish with atomic rename<br/>(restore marks unfinished copies<br/>with RESTORE_INCOMPLETE)"]
        E4 --> E5["mmap read-only:<br/>no import, no index rebuild,<br/>ready to query"]
    end
    subgraph DB["Typical database export / import"]
        direction TB
        D1["Live database"] --> D2["Export job with threads:<br/>reads the live store,<br/>competes with queries for CPU and I/O"]
        D2 --> D3["Dump file"]
        D3 --> D4["Import job with threads:<br/>parse, load, rebuild indexes<br/>and adjacency"]
        D4 --> D5["Queryable only after<br/>the import finishes"]
    end
```

| Backup / restore property | ehgraph v3 snapshot folder | Typical database export / import |
|---|---|---|
| What is backed up | A self-contained folder of immutable files | A dump produced from the live database |
| Tools needed | Any file or object copy (`rsync`, S3 / GCS sync) | The database's own export and import tools |
| Work on restore | Copy, verify digests, rename | Parse, load, rebuild indexes |
| Integrity check | SHA-256 / fs-verity digest per file, checked on open | Depends on the tool; usually a separate checksum step |
| Failed or partial restore | Unfinished restore is marked `RESTORE_INCOMPLETE` and not opened | Partial import may need cleanup before retry |
| Live queries during restore | Readers open the published folder read-only, with no lock | Import writes into the target database |
| Point-in-time copy | Each snapshot version is a complete, immutable point in time | Depends on dump consistency settings |

## 5. Verified benchmark numbers (Size M: 100,009 nodes / 999,954 edges)

Source: [PR #51](https://github.com/noetl/ehgraph/pull/51), commit `12bb435`. Release build, 10 samples per mode and cache state. "Cold" on Linux means the snapshot files were dropped from the page cache (`posix_fadvise`); macOS cannot drop the cache, so Mac "cold" rows are effectively warm.

Open modes:

- `h-map`: read-only mapped `graph.csr` (the new path)
- `h-heap`: `graph.csr` read into private heap memory
- `v3-arrow-fallback`: format-3 snapshot whose `graph.csr` is refused, rebuilt from Arrow
- `v2-rebuild`: legacy format-2 snapshot, rebuilt
- `arrow-rebuild`: today's direct Arrow loader (baseline)

### Table 1: Open latency and memory after open

| Open mode | Platform | Cache state | Open + first 1-hop query, p50 (ms) | Speedup vs Arrow baseline (x) | Resident memory VmRSS (MiB) | Private heap RssAnon (MiB) | Peak memory VmHWM (MiB) |
|---|---|---|---:|---:|---:|---:|---:|
| `h-map` | Linux/amd64 (AMD box) | warm | 222.56 | 18.3 | 61.9 | 1.3 | 170.1 |
| `h-map` | Linux/amd64 (AMD box) | cold | 258.89 | 15.9 | 60.9 | 0.3 | 170.1 |
| `h-heap` | Linux/amd64 (AMD box) | warm | 260.53 | 15.6 | 191.1 | 186.4 | 283.0 |
| `v3-arrow-fallback` | Linux/amd64 (AMD box) | warm | 1,503.72 | 2.7 | 1,334.1 | 1,329.3 | 1,418.1 |
| `v2-rebuild` | Linux/amd64 (AMD box) | warm | 1,798.88 | 2.3 | 1,536.8 | 1,531.7 | 1,755.0 |
| `arrow-rebuild` (baseline) | Linux/amd64 (AMD box) | warm | 4,074.45 | 1.0 | 3,184.7 | 3,179.7 | 3,185.3 |
| `arrow-rebuild` (baseline) | Linux/amd64 (AMD box) | cold | 4,108.70 | 1.0 | 3,184.7 | 3,179.7 | 3,185.3 |
| `h-map` | macOS/arm64 (Mac Studio) | warm | 863.77 | 5.5 | 63.7 | n/a | 196.0 |
| `h-heap` | macOS/arm64 (Mac Studio) | warm | 868.20 | 5.5 | 193.5 | n/a | 309.0 |
| `v3-arrow-fallback` | macOS/arm64 (Mac Studio) | warm | 2,003.38 | 2.4 | 1,375.5 | n/a | 1,488.8 |
| `v2-rebuild` | macOS/arm64 (Mac Studio) | warm | 2,330.78 | 2.0 | 1,565.3 | n/a | 1,869.1 |
| `arrow-rebuild` (baseline) | macOS/arm64 (Mac Studio) | warm | 4,765.87 | 1.0 | 2,622.4 | n/a | 3,179.3 |

Notes: macOS reports resident and peak memory only, not the private-heap split. On the Mac Studio the digest check takes about 600 ms p50, against about 90 ms warm on the AMD box, which explains most of the open-time gap. All 5 modes returned identical answers in the differential validation on both machines.

### Table 2: Snapshot creation cost and zero-downtime reload

| Measurement | Platform | Arrow-only or baseline value | ehgraph v3 value | Ratio or note |
|---|---|---:|---:|---|
| Snapshot creation time, p50 (ms), 5 samples | Linux/amd64 (AMD box) | 2,048.49 | 2,883.56 | 1.41x (cost of writing `graph.csr` + digests) |
| Snapshot creation time, p50 (ms), 5 samples | macOS/arm64 (Mac Studio) | 3,173.64 | 4,710.93 | 1.48x |
| Reload swap A -> B, p50 (µs), `h-map`, 20 iterations | Linux/amd64 (AMD box) | n/a | 0.24 | First query on B 0.28 ms; in-flight query 0.185 ms |
| Reload swap A -> B, p50 (µs), `h-map`, 20 iterations | macOS/arm64 (Mac Studio) | n/a | 0.29 | First query on B 0.27 ms; in-flight query 0.174 ms |
| Reload swap A -> B, p50 (µs), `h-heap`, 20 iterations | Linux/amd64 (AMD box) | n/a | 0.30 | First query on B 0.216 ms; in-flight query 0.185 ms |
| Reload swap A -> B, p50 (µs), `h-heap`, 20 iterations | macOS/arm64 (Mac Studio) | n/a | 0.29 | First query on B 0.245 ms; in-flight query 0.176 ms |

The old snapshot's memory-budget reservation was released on every reload iteration, in both modes on both machines.

### Read-only mount check

`./scripts/ro-mount-check.sh` passed on the AMD box:

- Mapped case: 13 read-only opens of a format-3 snapshot on a read-only mount; answers equal, bundle metadata byte-identical.
- Fallback case: format-3 and manifest-listed format-2 snapshots opened while a live writer committed between and during the opens (deterministic handshake); files byte-identical by SHA-256, and answers identical across all open paths.
- `strace` recorded zero write syscalls under the bundle or data directory.
- The fs-verity case was not exercised because the test host has no fs-verity support.

Test gate on the AMD box: `cargo test --workspace` 447 passed, 0 failed; `ehgraph-backup` with `test-hooks` 75 passed, 0 failed; zero warnings.

## 6. Container OS and tenant isolation runtimes (rootless containers, gVisor, Firecracker)

The snapshot format decides how fast a tenant's graph is ready; the host OS and the isolation runtime decide how fast a tenant's container or VM is ready and how strongly tenants are separated. This section records what the repo uses today and the isolation choices for production. gVisor (`runsc` release-20261221.0) has now been measured side by side against rootless `crun` on the AMD Linux box (results below). Firecracker microVMs have now also been measured on the same AMD Linux box (results below).

### Host OS

**Linux** (x86_64 or arm64), with snapshots on local NVMe (ext4, XFS or btrfs), is the host for fast tenant warm-up:

- zero-copy read-only `mmap` of `graph.csr`;
- one OS page cache shared by all containers on the host, so containers that map the same snapshot files share the same file-backed pages;
- `posix_fadvise` to drop cached pages (used for the cold-cache measurements in section 5);
- read-only bind mounts (`:ro`) of each tenant's snapshot folder;
- optional kernel fs-verity where the filesystem supports it.

Measured on Linux/amd64 (AMD box), Size M, `h-map`: open + first 1-hop query p50 **222.56 ms** warm and **258.89 ms** cold, **61.9 MiB** VmRSS of which **1.3 MiB** is private heap (RssAnon). On macOS/arm64 (Mac Studio) the same warm open took **863.77 ms** p50. These are snapshot open times inside one process, not container start times.

### Container base image

| Image | Where | Base image | Notes |
|---|---|---|---|
| Tenant container PoC | `poc/tenant-container/Dockerfile` | `python:3.13-slim` | Current PoC (LadybugDB + DuckDB + Polars). Image size 626.4 MB, cold start to `/v1/health` 200 in 564 ms (MS-A2, rootless Podman, 2026-12-18, see the PoC README). The floating `3.13-slim` tag pointed to Debian trixie when checked on 2026-12-21. |
| `ehgraph-server` | root `Dockerfile` | `debian:bookworm-slim` (build stage `rust:1.99.1-bookworm`) | Native Rust server image today. |
| Recommended for native Rust ehgraph in tenant readers | not in the repo yet | `gcr.io/distroless/cc-debian12:nonroot` (glibc), or `scratch` with a static musl binary | Minimal image, no interpreter start-up, runs as non-root, no shell. A recommendation; not yet built or measured for ehgraph. |

### Isolation tiers

```mermaid
flowchart TB
    subgraph HOST["Linux host (NVMe): one OS page cache holding read-only tenant snapshot files"]
        direction LR
        PC["Host page cache:<br/>tenant S / M / L snapshot files"]
    end
    subgraph T1["Tier 1: rootless Podman / containerd"]
        direction TB
        A1["Tenant container<br/>distroless / scratch image"] --> A2["Shared host kernel"]
    end
    subgraph T2["Tier 2: gVisor (runsc)"]
        direction TB
        B1["Tenant container<br/>same OCI image"] --> B2["gVisor user-space kernel<br/>intercepts guest syscalls"] --> B3["Small set of host syscalls"]
    end
    subgraph T3["Tier 3: Firecracker microVM"]
        direction TB
        C1["Tenant guest<br/>minimal Linux guest kernel + rootfs"] --> C2["KVM hardware virtualization"]
    end
    PC -. "read-only mmap, :ro bind mount" .-> A1
    PC -. "read-only files via gVisor file access" .-> B1
    PC -. "read-only virtio-blk drive or virtiofs" .-> C1
```

| Isolation tier | Runtime boundary | Tenant sees the host kernel directly? | Page cache for read-only snapshots | Start-up / recycle cost | Best fit |
|---|---|---|---|---|---|
| **Rootless Podman / containerd** (`--read-only`, `--cap-drop ALL`, `--security-opt no-new-privileges`, cgroups v2, `:ro` bind mount) | Linux namespaces, cgroups, seccomp; user namespaces for rootless | Yes, syscalls go to the shared host kernel | Shared host page cache; read-only mapped pages can be shared by every container on the host | Lowest: what the PoC uses today (rootless Podman) | Fastest recycle and lowest memory overhead when tenants share read-only pages; tenants trusted at the kernel level or separated by other controls |
| **gVisor (`runsc`)** | User-space application kernel that intercepts guest syscalls | No, only a limited set of host syscalls is used by gVisor itself | File access goes through gVisor, so direct sharing of host page-cache pages is limited; some syscall and I/O overhead | Low to moderate: same OCI images and Kubernetes `RuntimeClass`, extra runtime layer | Stronger isolation than plain containers without a VM per tenant; standard `distroless` / `scratch` images |
| **Firecracker microVMs** | KVM hardware virtualization; each microVM runs its own minimal Linux guest kernel and minimal rootfs | No, the guest kernel is separate from the host kernel | Each guest has its own page cache. Attach the snapshot read-only as a `virtio-blk` read-only drive or via `virtiofs`; whether guests share host-cached pages depends on the host-side cache and DAX setup | Moderate: microVM boot plus guest kernel boot. Firecracker's published design boots a microVM in about 125 ms (roughly 100-150 ms); this is an architectural characteristic of Firecracker, **not** an ehgraph measurement; the boot times measured on the AMD Linux box are in the Firecracker results below | Strongest kernel/hardware boundary for untrusted multi-tenant workloads; pair with a warm microVM pool and read-only snapshot attachments |

### Measured: gVisor (`runsc`) vs rootless `crun` (AMD Linux box, Size M)

Host: AMD Linux box `10.50.0.89`, Linux Mint 22.3, kernel `7.0.0-44-generic` x86_64, AMD Ryzen 9 9955HX, rootless Podman 4.9.3. Image: `ubuntu:26.04` (needed for `GLIBC_2.39`). Container flags: `--network=none --read-only --tmpfs /tmp --cap-drop ALL --security-opt no-new-privileges`, snapshot mounts `:ro`. Rootless gVisor ran with `--runtime-flag=ignore-cgroups`. 10 runs per runtime per cache state. Size M snapshot: 100,009 nodes / 999,954 edges.

| Measurement | Cache state | Rootless `crun` p50 / p95 (ms) | gVisor `runsc` p50 / p95 (ms) |
|---|---|---:|---:|
| Empty container start (`/bin/true`) | n/a | 78 / 86 | 90 / 96 |
| Full run wall time (start + `csr_open_bench` + `ro_mount_verify` + cleanup) | warm | 641 / 700 | 726.5 / 753 |
| Full run wall time (start + `csr_open_bench` + `ro_mount_verify` + cleanup) | cold | 669 / 682 | 727.5 / 751 |
| Size M `h-map` open | warm | 222.5 / 259.4 | 233.8 / 257.2 |
| Size M `h-map` open | cold | 258.8 / 261.7 | 233.3 / 256.1 |

| Memory after Size M `h-map` open | Rootless `crun` warm | Rootless `crun` cold | gVisor `runsc` warm | gVisor `runsc` cold |
|---|---:|---:|---:|---:|
| Resident memory VmRSS | 63,224 KiB (~62 MiB) | 62,844 KiB | 200,348 KiB (~196 MiB) | 200,848 KiB |
| Private heap RssAnon | 1,292 KiB | 264 KiB | not reported (`null`) | not reported (`null`) |

**Read-only and isolation check:** `ro_mount_verify verify-mapped` passed 10/10 in each of the 4 runtime/cache modes (40/40 total), with `Mapped{verity:false}`. The kernel reported inside the container was `4.19.0-gvisor` under gVisor and `7.0.0-44-generic` under `crun`. In both runtimes `CapEff=CapBnd=0` and `NoNewPrivs=1`, and writes to `/`, the snapshot and the bundle were all denied.

**Takeaways**

- **Small latency cost.** gVisor adds ~12 ms to an empty container start and ~11 ms to the warm Size M `h-map` open, while keeping full read-only and zero-capability isolation.
- **Memory cost.** gVisor used ~3x more resident memory after open (~196 MiB vs ~62 MiB VmRSS), because snapshot mounts go through 9p instead of sharing the host ext4 page cache directly.
- **Firecracker** microVMs (measured separately below) opened Size M warm in 245.8 ms p50, about 12 ms above gVisor, with about 60 MiB guest VmRSS after open; cold opens (442.2 ms p50) and microVM boot (about 0.62-0.66 s p50 to guest init) cost more.

### Measured: Firecracker microVMs (AMD Linux box, Size M)

Host: AMD Linux box `10.50.0.89` (same host as the gVisor vs `crun` runs). Firecracker v1.19.0, guest kernel `6.1.188+`. Each microVM: 2 vCPUs, 1024 MiB guest memory. Size M snapshot `snap-45-28`: 100,009 nodes / 999,954 edges. Verification rerun on 2026-12-21, 9:59-10:00 PM PT: 10 warm and 10 cold runs. The root drive and the snapshot drive were both attached read-only and mounted read-only ext4 inside the guest. After the write-denial checks, the guest mounted a writable tmpfs on `/tmp` so that `ro_mount_verify` could create its temporary directory, matching the earlier `crun` and gVisor tests, which used `--tmpfs /tmp`. The root and snapshot drives stayed read-only. Bare boots: 10 bare boots from the earlier cycle on the same evening, which booted the guest to `FCGUEST_DONE` without loading the snapshot.

**Read-only and isolation check:**

- `ro_mount_verify verify-mapped`: PASS 10/10 warm and 10/10 cold. Each run reported `csr_equals_arrow_rebuild: true`, `queries_compared: 6`, and open_kind `Mapped{verity:false}`. fs-verity was not verified.
- Writes to `/` denied 10/10 warm and 10/10 cold; writes to the snapshot drive denied 10/10 warm and 10/10 cold. The tmpfs on `/tmp` was mounted writable in all 20 runs, and all 20 guests completed.
- An earlier cycle of 20 warm and cold runs without a writable `/tmp` could not finish `verify-mapped` (0/20) only because the check could not create its temporary directory on the read-only root ("create a temp dir: Read-only file system"). That was a test-setup limitation, not a snapshot verification failure: the snapshot still opened (`csr_rc=0`) and writes to `/` and to the snapshot drive were denied in all 20 runs. The rerun with tmpfs above is the verification result.

| Measurement (p50 / p95, ms) | Bare boot | Firecracker warm | Firecracker cold |
|---|---:|---:|---:|
| Boot to guest init (host time) | 662.8 / 666.4 | 648.0 / 658.5 | 619.4 / 650.4 |
| Full run wall time (host start to `FCGUEST_DONE`; includes boot and guest work, not shutdown) | 663.9 / 667.8 | 1,693.3 / 1,744.2 | 1,661.4 / 1,727.9 |
| Size M `h-map` open | — (snapshot not loaded) | 245.8 / 258.5 | 442.2 / 487.0 |
| First query (`one_hop`) | — | 1.357 / 1.867 | 0.898 / 1.587 |

Full run wall time is measured from host start until the guest prints `FCGUEST_DONE`, so it includes microVM boot and the guest's work; the host then stops the Firecracker process. It does not include shutdown, and it is not the snapshot open time.

| Memory | Bare boot | Firecracker warm | Firecracker cold |
|---|---:|---:|---:|
| Guest VmRSS after Size M `h-map` open, p50 | — | 61,564 KiB (~60 MiB) | 59,516 KiB |
| Guest RssAnon after Size M `h-map` open, p50 | — | 1,288 KiB | 260 KiB |
| Host Firecracker process peak RSS, p50 / p95 | 65,446 / 66,169 KiB | 354,190 / 357,662 KiB | 353,682 / 357,635 KiB |

Guest memory and host process memory are different measurements. Guest VmRSS after open (about 58-60 MiB, measured inside the guest) is the guest's own resident memory. Host Firecracker process peak RSS (about 354,000 KiB, roughly 346 MiB, for runs that loaded the snapshot) is the whole microVM process on the host, which includes the guest's memory allocation (1024 MiB configured guest memory, of which resident pages are counted on the host). The two are not additive, and the host figure is not guest memory.

**Comparison with the container results above** (Size M `h-map` open, ms)

| Runtime | Warm open p50 / p95 | Cold open p50 / p95 | Memory after warm open |
|---|---:|---:|---|
| Rootless `crun` | 222.5 / 259.4 | 258.8 / 261.7 | 63,224 KiB guest/container VmRSS |
| gVisor `runsc` | 233.8 / 257.2 | 233.3 / 256.1 | 200,348 KiB guest/container VmRSS |
| Firecracker microVM | 245.8 / 258.5 | 442.2 / 487.0 | 61,564 KiB guest VmRSS |

**Takeaways**

- Warm Size M `h-map` open inside a Firecracker microVM was 245.8 ms p50, about 23 ms above rootless `crun` (222.5 ms) and about 12 ms above gVisor (233.8 ms).
- Cold Size M `h-map` open was 442.2 ms p50, higher than `crun` cold (258.8 ms) and gVisor cold (233.3 ms). The 10 cold Firecracker opens fell into two groups, roughly 409-433 ms and 451-490 ms, so the median lies between the groups.
- Guest memory after open was about 60 MiB VmRSS, close to `crun` (~62 MiB) and well below gVisor (~196 MiB).
- Boot to guest init took about 0.62-0.66 s p50 in this setup.

**How to choose**

- Start with **rootless containers** on Linux: they keep the shared page-cache benefit of read-only mmap snapshots and are what the tenant-container PoC ([PR #47](https://github.com/noetl/ehgraph/pull/47)) runs today.
- Move to **gVisor** when tenants run untrusted queries and you want to keep containers and Kubernetes scheduling, accepting a small open-latency cost and about 3x the resident memory per open (see the measured results above).
- Use **Firecracker** when tenants must be separated by a hardware virtualization boundary. Keep a warm pool of microVMs, and attach each tenant's snapshot folder read-only.
- In all three tiers the tenant data stays a read-only snapshot folder, so the backup and restore model in section 4 does not change.

## 7. References

| Reference | What it covers | State (2026-12-21) |
|---|---|---|
| [PR #51: Native read-only mmap CSR snapshots (STORE_FORMAT 2 -> 3)](https://github.com/noetl/ehgraph/pull/51) | `graph.csr`, lock-free read-only mmap open, v2 compatibility, v3 backup/restore, benchmark harness, read-only mount gate | Merged (`fbc9594`) |
| [PR #50: warm-pool tenant router](https://github.com/noetl/ehgraph/pull/50) | Warm pool of tenant containers, tenant-scoped claims, idle reaper, reload proxying | Open, owner review |
| [PR #49: S3/object-store snapshot puller](https://github.com/noetl/ehgraph/pull/49) | Pulls immutable tenant snapshots from S3-compatible storage with SHA-256 verification | Open, owner review |
| [PR #47: dedicated tenant container PoC](https://github.com/noetl/ehgraph/pull/47) | Stateless tenant container (LadybugDB + DuckDB + Polars) that the router and puller build on | Merged |
| [#43: Bolt OOM kill during single Cypher writes at size M](https://github.com/noetl/ehgraph/issues/43) | Memory growth of the cached head view on the write path | Closed |
| [PR #44](https://github.com/noetl/ehgraph/pull/44), [PR #45](https://github.com/noetl/ehgraph/pull/45), [PR #46](https://github.com/noetl/ehgraph/pull/46) | #43 fixes: fewer whole-graph copies per Cypher write, view-size estimate and pre-build gate, `graph.snapshot.info` reads counters | Merged |
| [#32: Graph database evaluation](https://github.com/noetl/ehgraph/issues/32) | Evaluation of graph databases against ehgraph | Closed |
| [PR #42](https://github.com/noetl/ehgraph/pull/42), [PR #34](https://github.com/noetl/ehgraph/pull/34) | Evaluation harness and the 2026-12-13 benchmark rerun | Merged |
| [Graph DB Evaluation](Graph-DB-Evaluation) | Evaluation tracker | Wiki |
| [Graph DB Evaluation Report](Graph-DB-Evaluation-Report) | Full report with measured results and the architecture matrix | Wiki |
| [Backups](Backups) | Object-store backup defaults ([PR #28](https://github.com/noetl/ehgraph/pull/28)) | Wiki |
| [Performance](Performance) | Performance targets and harness | Wiki |
