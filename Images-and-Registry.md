# Images and Registry

Last updated 2026-12-15.

Images for the standalone server and the ops worker are published to the GitHub Container Registry under `ghcr.io/noetl`. They were built locally (not in GitHub Actions or Cloud Build) from merged `main` and pushed as a multi-arch index. Anonymous pulls succeed; the packages are public (owner rule: noetl packages must be public). This was re-checked with unauthenticated `crane` on 2026-12-05.

Related: [Deployments](Deployments), [Lifecycle Playbooks](Lifecycle-Playbooks), [Open Items](Open-Items).

## Quick start: pull and run

The image is public: anyone can pull it without a GitHub login. It is a multi-arch index, so `docker`/`podman` picks linux/amd64 or linux/arm64 automatically.

```bash
docker pull ghcr.io/noetl/ehgraph:fb09cdb
# or
podman pull ghcr.io/noetl/ehgraph:fb09cdb
```

`:latest` is the same index. To pin by digest use `ghcr.io/noetl/ehgraph@sha256:45649272c982b842f6b047ed6e99023184852c5b9056ae6faf3d62eaaf450da9`.

Create a minimal `config.toml` (this is the config used for the smoke test of this image):

```toml
instance_id = "smoke"
domain = "smoke"
data_dir = "/var/lib/ehgraph"
backup_prefix = "/tmp/ehgraph-backups/smoke"
listen = "0.0.0.0:8080"
role = "primary"

[budgets]
global_bytes = 268435456
per_session_bytes = 67108864

[session]
idle_timeout_s = 300
max_lifetime_s = 86400
grace_s = 2

[store]
seal_max_bytes = 8388608
seal_max_records = 1024
seal_max_age_s = 30
snapshot_keep = 16

[auth]
mode = "disabled"
```

`auth.mode = "disabled"` turns authentication off and is **for local testing only**. Anything reachable by others should use `mode = "bearer"` with grants (see [Operations](Operations) and [API and MCP](API-and-MCP)). `backup_prefix`, `[budgets]`, `[session]` and `[store]` are required; the server refuses to start without them. The server listens on port 8080 inside the container.

Run it, mounting the config read-only at `/etc/ehgraph/config.toml` (the image's default command is already `serve --config /etc/ehgraph/config.toml`):

```bash
docker run -d --name ehgraph -p 8080:8080 \
  -v "$PWD/config.toml:/etc/ehgraph/config.toml:ro" \
  -v ehgraph-data:/var/lib/ehgraph \
  ghcr.io/noetl/ehgraph:fb09cdb serve --config /etc/ehgraph/config.toml

curl localhost:8080/healthz
# {"domain":"smoke","instance_id":"smoke","mode":"standalone","role":"primary","state":"serving"}
```

`podman` works the same way (`podman run ...`; on SELinux hosts add `,Z` to the config mount, e.g. `:ro,Z`). The config file mount (`-v file:/etc/ehgraph/config.toml:ro`) was verified with Podman on MS-A2 on 2026-12-13 (`/healthz` returned 200), as was mounting the containing directory at `/etc/ehgraph`.

Persistence: `/var/lib/ehgraph` is the data directory (`data_dir`) and is declared as a volume in the image. Without the named volume `ehgraph-data` (or a host directory such as `-v "$PWD/data:/var/lib/ehgraph"`) the data lives only in the container's anonymous volume and is lost when the container is removed. The container runs as the non-root user `ehgraph`, so a host directory must be writable by that user.

Stop and remove: `docker rm -f ehgraph` (the `ehgraph-data` volume is kept).

## ehgraph (`ghcr.io/noetl/ehgraph`)

Current build: `main` at `fb09cdb` (full `fb09cdbaff3dd826e7df81367021322f05d930c4`; merge of [#45](https://github.com/noetl/ehgraph/pull/45), which also contains [#44](https://github.com/noetl/ehgraph/pull/44); both fix the head-view out-of-memory in [#43](https://github.com/noetl/ehgraph/issues/43)), built and published 2026-12-15 from the repo Dockerfile (linux/amd64 on MS-A2, linux/arm64 on the NVIDIA DGX Spark, combined into a multi-arch index). Tags `fb09cdb` and `latest` are the same multi-arch index (linux/amd64 + linux/arm64). The package is public; anonymous pulls of both architectures and a `/healthz` check of each image (HTTP 200) were done on 2026-12-15. Main CI `rust` was green on this commit.

**Not deployed.** Publishing this image did not change the kind `noetl` cluster: `ehgraph-network` there still runs whatever it ran before this publish (the `e53f879` index, see below and [Deployments](Deployments)). Deploying `fb09cdb` needs the owner's OK.

Behaviour note for operators: the head-view size estimate is now accurate, so the default 64 MiB `per_session_bytes` holds graphs about 15x smaller than before; larger graphs run uncached and slower (see [Operations](Operations)).

| Reference | Digest |
|---|---|
| `ghcr.io/noetl/ehgraph:fb09cdb` and `:latest` (index) | `sha256:45649272c982b842f6b047ed6e99023184852c5b9056ae6faf3d62eaaf450da9` |
| `ghcr.io/noetl/ehgraph:fb09cdb-amd64` (linux/amd64 image) | `sha256:84984296ac16721027614cca6cb35d57905c8a8153236a62322a995ca6bad2d5` |
| `ghcr.io/noetl/ehgraph:fb09cdb-arm64` (linux/arm64 image) | `sha256:1d0fe2b285496f3c534f4659e8b3da56215d13cdb88325a37f51a9b18fe42cd1` |

The per-arch images are also the children of the index.

### Previous build: `e53f879` (still published)

Built from `main` at `e53f879` (merge of [#41](https://github.com/noetl/ehgraph/pull/41), which also contains [#40](https://github.com/noetl/ehgraph/pull/40)), published 2026-12-13 (linux/amd64 on MS-A2, linux/arm64 on the Mac Studio). It was the current build until 2026-12-15; `latest` no longer points here. The kind `noetl` deployment of `ehgraph-network` was pinned to this index on 2026-12-13 and has not been changed by the `fb09cdb` publish. The StatefulSet manifests in the main repo still pin the older `17560ba` index `sha256:0ae1df7b…` (checked 2026-12-15). This index is the rollback target.

| Reference | Digest |
|---|---|
| `ghcr.io/noetl/ehgraph:e53f879` (index) | `sha256:33e78283cea10eea26c48a91f8aaa2baea303ed7911f00cc4ff33fa41ce95195` |
| linux/amd64 image in the index | `sha256:b264b98d7e904af3f45f7025d7d465b953297835b3fcf686d4b12dddb6ff8447` |
| linux/arm64 image in the index | `sha256:ee7f76e32ee3f6fbf22a6e7c61c0a8785a685757ea7bcbab6bddf8c59086e334` |

There are no separate `e53f879-amd64` / `e53f879-arm64` tags; the per-arch images are the children of the index.

### Older build: `17560ba` (still published)

Built from `main` at `17560ba` (merge of [#38](https://github.com/noetl/ehgraph/pull/38)), published 2026-12-12. It was the current build until 2026-12-13. The `17560ba` tags remain available. The StatefulSet manifests in the main repo still pin this index (checked 2026-12-15). `latest` no longer points here.

| Reference | Digest |
|---|---|
| `ghcr.io/noetl/ehgraph:17560ba` (index) | `sha256:0ae1df7b4cbc607ed981c747a371aea1beb29f3627fde6b2dcc9e0cfffbe9dbd` |
| `ghcr.io/noetl/ehgraph:17560ba-amd64` | `sha256:89ef87f760d758a2635a8496742f0bf6e45fe64037ffa14b471ceb4ec9fc9001` |
| `ghcr.io/noetl/ehgraph:17560ba-arm64` | `sha256:b778ae8ea3d0a7ab330feb246790db573456f30254123c409c6604fa8abdf615` |

### Older build: `e709836` (still published)

Built from `main` at `e709836` (merge of [#26](https://github.com/noetl/ehgraph/pull/26)). The `e709836` tags remain available, for example as a rollback target; `latest` no longer points here.

| Reference | Digest |
|---|---|
| `ghcr.io/noetl/ehgraph:e709836` (index) | `sha256:ca6e4a78859ffbcb6ab20a1e624e4df31c635a64cc25e8d6dedb4e6371157b76` |
| `ghcr.io/noetl/ehgraph:e709836-amd64` | `sha256:4eb2cb536c9a0f67f7948737940b54cff490a5f00944e37b51d82ac2f68c3446` |
| `ghcr.io/noetl/ehgraph:e709836-arm64` | `sha256:df03a58efd2d1b17f802fd2942d2abc7d8f120b7d5118ae673509157879f80a5` |

## ehgraph-ops-worker (`ghcr.io/noetl/ehgraph-ops-worker`)

Built from `main` at `45663cd` (merge of [#27](https://github.com/noetl/ehgraph/pull/27)), so the baked-in StatefulSet template already has the digest pin. Base worker image `ghcr.io/noetl/worker:6.19.2`, kubectl v1.33.13 (checksum-pinned in `deploy/ops-worker/Containerfile`).

| Reference | Digest |
|---|---|
| `ghcr.io/noetl/ehgraph-ops-worker:6.19.2-kubectl-v1.33.13-45663cd` (index) | `sha256:b0eb2a5c75d9aeead764535fc450f1505fadadeb62b9462e850da480b80cee3e` |
| `...:6.19.2-kubectl-v1.33.13-45663cd-amd64` | `sha256:dfc84369d697a9db52e0f48470168b4b50ecf4a4220b1986799c020a70b2659b` |
| `...:6.19.2-kubectl-v1.33.13-45663cd-arm64` | `sha256:2f237270f7b45cc65bf63d410d6ce93d0c4805cd9e1af546fa79879227822423` |

There is no `:latest` tag on this image (checked with `crane ls` on 2026-12-05).

## How they were built

Mount Shasta Ranch build policy: compile locally, no heavy GitHub Actions or Cloud Build.

- **linux/amd64** images: AMD box `kadyapam-MS-A2` (10.50.0.89), rootless Podman, reached with `ssh -o BatchMode=yes kadyapam@10.50.0.89` from the Mac Studio.
- **linux/arm64** images: NVIDIA DGX Spark (`kadyapam@10.50.0.181`, Podman) for `fb09cdb`; the Mac Studio (Podman machine `noetl-dev`) for `e53f879` and older.
- **Rust checks** (`cargo fmt`, `clippy`, `test`) on the Mac go through `source ~/.cargo-queue/env.sh`.
- Per-arch images were saved as docker archives, pushed with `crane push` as `\<tag>-amd64` / `\<tag>-arm64`, then combined with `crane index append` and (for ehgraph only) `crane tag` to `latest`.
- `fb09cdb` was built with `podman build` from the repo `Dockerfile` on each host (nice 10, no GitHub Actions or Cloud Build), pushed with Podman as `fb09cdb-amd64` / `fb09cdb-arm64`, then combined with `podman manifest` into `fb09cdb` and `latest`.
- Tag pattern follows noetl/server: short SHA plus `-amd64`/`-arm64`, then a multi-arch tag without a suffix.

## Digest pinning

[#27](https://github.com/noetl/ehgraph/pull/27) (merge `45663cd53d1cad437a76ec2591e0fe08c4fd4c8b`) changed `deploy/template/statefulset.yaml` and `deploy/instances/ehgraph-network/statefulset.yaml` from `ghcr.io/noetl/ehgraph:latest` to the index digest (then the `e709836` index, then the `17560ba` index; the live kind `noetl` deployment ran the `e53f879` index as of 2026-12-15, see above). `:latest` is always pulled; the digest pin is what a real deploy must use.

Test `deploy_images_are_pinned_by_digest` in `crates/ehgraph/tests/deploy_manifests.rs`: each of those two files has exactly one `image:` line, `ghcr.io/noetl/ehgraph@sha256:` plus 64 lowercase hex digits. A separate test checks that the instance file matches `scripts/render-deploy.sh`. `deploy/template/restore-job.yaml` keeps the placeholder `__IMAGE__` (filled from the live StatefulSet at restore time).
