# Open Items

Last updated 2026-12-05.

Items left after the 2026-12-05 lifecycle port, image publish, kind deploy, and backup-default PR. Changes in this area are reported through the **NOETL AI Meta hub**; do not contact other agents directly to hand work off.

Related: [Lifecycle Playbooks](Lifecycle-Playbooks), [Images and Registry](Images-and-Registry), [Deployments](Deployments), [Backups](Backups).

## Platform template issues

Found on noetl-server 3.166.0 / worker 6.19.2 (noetl-tools 4.7.1) during the kind E2E of [ehgraph#25](https://github.com/noetl/ehgraph/pull/25).

| Issue | State (re-checked 2026-12-05) | Notes |
|---|---|---|
| [noetl/tools#130](https://github.com/noetl/tools/issues/130) — undefined value in a shell `env:` renders as `null`, step rejected | **Fixed** in [noetl/tools#132](https://github.com/noetl/tools/pull/132) (merge `74ca507144139cd5067ede4921d8496d64189dd7`, 2026-12-05 2:07 PM PT) and shipped in [tools v6.1.1](https://github.com/noetl/tools/releases/tag/v6.1.1) (2:08 PM PT). Issue closed completed. | Shell `env` now stringifies scalars; a missing field becomes `""`. |
| [noetl/tools#131](https://github.com/noetl/tools/issues/131) — a digits-only string such as `{{ execution_id }}` is parsed into a JSON number | **Fixed** in the same #132 / v6.1.1. A single `{{ expr }}` now keeps the value's type; a string stays a string. | ehgraph still uses `execution_id: 'contract-{{ execution_id }}'`. The workaround stays until a **worker release** picks up tools 6.1.1. Worker 6.19.2 (kind `noetl`, and the published ops-worker image) pins tools 4.7.1. The latest worker release as of this page, [v7.0.1](https://github.com/noetl/worker/releases/tag/v7.0.1) (published 2026-12-05 12:10 PM PT, before tools 6.1.1), pins tools 6.0.2. |
| [noetl/worker#415](https://github.com/noetl/worker/issues/415) — `auth: {type: bearer, credential: X}` does not resolve a keychain credential on http/mcp steps | **Open** (re-checked 2026-12-05; no comments). | Playbooks keep the alias string form. |

## noetl/ops: ehgraph-ops pool and RBAC

Not committed to noetl/ops, and not present on the kind `noetl` cluster (checked 2026-12-05: no `ehgraph-ops` Deploy/SA/Role/RoleBinding in any namespace). The kubectl playbooks need a pool with:

- image `ghcr.io/noetl/ehgraph-ops-worker:6.19.2-kubectl-v1.33.13-45663cd` (or the index digest in [Images and Registry](Images-and-Registry))
- `WORKER_POOL_NAME` / pool name `ehgraph-ops`
- `NOETL_FEED_FILTER_SUBJECT=noetl.commands.ehgraph-ops.>`
- `NOETL_EXECUTION_FAIL_ON_STEP_ERROR=true`
- a namespaced Role in `ehgraph` covering the #25 rules plus #26 additions: StatefulSet scale get/update/patch, PVCs get/create, batch Jobs get/list/watch/create/delete, pods/log get, and the existing get/list/watch/create/update/patch/delete on the objects `deploy` already uses

Request this through the AI Meta hub. Do not edit noetl/ops from the ehgraph work unless the owner says to.

## Kind `noetl` server and playbook E2E

- At deploy time the server was 3.165.5, below 3.166.0, so the standalone instance was applied with kubectl. The server image is now `localhost/noetl-server-rust:4.1.3` (worker still 6.19.2). A full playbook E2E on this cluster is still pending the ehgraph-ops pool and Role, and a worker that includes tools 6.1.1 if you want the template fixes without the ehgraph workarounds.
- The live ConfigMap still uses `backup_prefix = "/tmp/ehgraph-backups/ehgraph-network"`. Applying the #28 config (gs:// prefix, optional `ehgraph-gcs` secret or Workload Identity) is a post-merge step not yet done. See [Backups](Backups) and [Deployments](Deployments).

## AI Meta pin

[noetl/ai-meta#609](https://github.com/noetl/ai-meta/pull/609) (merged as `49d5269aefe0d6532063e66bdd64575baf459a54`, 2026-12-05 11:45 AM PT) fast-forwarded the `repos/ehgraph` submodule from `e7098361` to `45663cd5` (the [#27](https://github.com/noetl/ehgraph/pull/27) digest-pin merge).

The current submodule pointer is still `45663cd53d1cad437a76ec2591e0fe08c4fd4c8b`. [#28](https://github.com/noetl/ehgraph/pull/28) merged later the same day (`a1f97f1cbb4523c5af73deb9f1306ad24de4ae43`, 12:01 PM PT) and is **not** in that pin yet.

## GIT_PAT rotation

A GitHub PAT stored as secret `GIT_PAT` in Google Cloud Secret Manager (project `akuksin`) was exposed once in a bot transcript. Rotation is pending. This page does not describe how to read or use the secret.

## Who handles what

Report follow-up (ops pool, pin bumps, worker pickup of tools 6.1.1, PAT rotation, applying #28 on the cluster) through the NOETL AI Meta hub. The owner routes it.
