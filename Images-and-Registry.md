# Images and Registry

Last updated 2026-12-05.

Images for the standalone server and the ops worker are published to the GitHub Container Registry under `ghcr.io/noetl`. They were built locally (not in GitHub Actions or Cloud Build) from merged `main` and pushed as a multi-arch index. Anonymous pulls succeed; the packages are public (owner rule: noetl packages must be public). This was re-checked with unauthenticated `crane` on 2026-12-05.

Related: [Deployments](Deployments), [Lifecycle Playbooks](Lifecycle-Playbooks), [Open Items](Open-Items).

## ehgraph (`ghcr.io/noetl/ehgraph`)

Built from `main` at `e709836` (merge of [#26](https://github.com/noetl/ehgraph/pull/26)). Tags `e709836` and `latest` are the same multi-arch index.

| Reference | Digest |
|---|---|
| `ghcr.io/noetl/ehgraph:e709836` and `:latest` (index) | `sha256:ca6e4a78859ffbcb6ab20a1e624e4df31c635a64cc25e8d6dedb4e6371157b76` |
| `ghcr.io/noetl/ehgraph:e709836-amd64` | `sha256:4eb2cb536c9a0f67f7948737940b54cff490a5f00944e37b51d82ac2f68c3446` |
| `ghcr.io/noetl/ehgraph:e709836-arm64` | `sha256:df03a58efd2d1b17f802fd2942d2abc7d8f120b7d5118ae673509157879f80a5` |

The pin used in the manifests is the index digest: `ghcr.io/noetl/ehgraph@sha256:ca6e4a78859ffbcb6ab20a1e624e4df31c635a64cc25e8d6dedb4e6371157b76`.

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
- **linux/arm64** images: Mac Studio, Podman machine `noetl-dev` (started only for the build, stopped afterwards).
- **Rust checks** (`cargo fmt`, `clippy`, `test`) on the Mac go through `source ~/.cargo-queue/env.sh`.
- Per-arch images were saved as docker archives, pushed with `crane push` as `\<tag>-amd64` / `\<tag>-arm64`, then combined with `crane index append` and (for ehgraph only) `crane tag` to `latest`.
- Tag pattern follows noetl/server: short SHA plus `-amd64`/`-arm64`, then a multi-arch tag without a suffix.

## Digest pinning

[#27](https://github.com/noetl/ehgraph/pull/27) (merge `45663cd53d1cad437a76ec2591e0fe08c4fd4c8b`) changed `deploy/template/statefulset.yaml` and `deploy/instances/ehgraph-network/statefulset.yaml` from `ghcr.io/noetl/ehgraph:latest` to the index digest above. `:latest` is always pulled; the digest pin is what a real deploy must use.

Test `deploy_images_are_pinned_by_digest` in `crates/ehgraph/tests/deploy_manifests.rs`: each of those two files has exactly one `image:` line, `ghcr.io/noetl/ehgraph@sha256:` plus 64 lowercase hex digits. A separate test checks that the instance file matches `scripts/render-deploy.sh`. `deploy/template/restore-job.yaml` keeps the placeholder `__IMAGE__` (filled from the live StatefulSet at restore time).
