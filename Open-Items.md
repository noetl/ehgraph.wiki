# Open Items

Last updated 2026-12-08.

Items left after the 2026-12-05 lifecycle port, image publish, kind deploy, and backup-default PR. A read-only survey on 2026-12-08 (GitHub state, releases, and `kubectl get` on kind `noetl`) refreshed the template issues, the ops pool, and the kind sections below. Changes in this area are reported through the **NOETL AI Meta hub**; do not contact other agents directly to hand work off.

Related: [Lifecycle Playbooks](Lifecycle-Playbooks), [Images and Registry](Images-and-Registry), [Deployments](Deployments), [Backups](Backups).

## Platform template issues

Found on noetl-server 3.166.0 / worker 6.19.2 (noetl-tools 4.7.1) during the kind E2E of [ehgraph#25](https://github.com/noetl/ehgraph/pull/25).

| Issue | State (re-checked 2026-12-05, 2026-12-08) | Notes |
|---|---|---|
| [noetl/tools#130](https://github.com/noetl/tools/issues/130) — undefined value in a shell `env:` renders as `null`, step rejected | **Fixed** in [noetl/tools#132](https://github.com/noetl/tools/pull/132) (merge `74ca507144139cd5067ede4921d8496d64189dd7`, 2026-12-05 2:07 PM PT) and shipped in [tools v6.1.1](https://github.com/noetl/tools/releases/tag/v6.1.1) (2:08 PM PT). Issue closed completed. | Shell `env` now stringifies scalars; a missing field becomes `""`. |
| [noetl/tools#131](https://github.com/noetl/tools/issues/131) — a digits-only string such as `{{ execution_id }}` is parsed into a JSON number | **Fixed** in the same #132 / v6.1.1. A single `{{ expr }}` now keeps the value's type; a string stays a string. Latest tools release (2026-12-08): [v6.1.3](https://github.com/noetl/tools/releases/tag/v6.1.3). | A worker release now includes the fix: the latest worker release, [v7.0.4](https://github.com/noetl/worker/releases/tag/v7.0.4) (published 2026-12-07 7:11 PM PT), pins `noetl-tools = "=6.1.3"` in `Cargo.toml` (lock resolves 6.1.3); the previous one, v7.0.3, pins 6.0.2. Kind `noetl` workers are still 6.19.2 (tools 4.7.1), so ehgraph keeps `execution_id: 'contract-{{ execution_id }}'` (owner decision). The workaround can be revisited once the kind worker is upgraded to a worker release with tools >= 6.1.1. |
| [noetl/worker#415](https://github.com/noetl/worker/issues/415) — `auth: {type: bearer, credential: X}` does not resolve a keychain credential on http/mcp steps | **Closed completed** 2026-12-06 12:05 PM PT. Fixed by [noetl/worker#416](https://github.com/noetl/worker/pull/416) (merged 2026-12-06), listed in the [worker v7.0.2](https://github.com/noetl/worker/releases/tag/v7.0.2) release notes. | Kind `noetl` workers are still 6.19.2, so playbooks keep the alias string form. |

## noetl/ops: ehgraph-ops pool and RBAC

[noetl/ops#416](https://github.com/noetl/ops/pull/416) "feat(manifests): add the ehgraph-ops worker pool and namespaced RBAC" is **merged** (merge `107ad3f`, 2026-12-06 11:46 AM PT) as inert manifests:

- `ci/manifests/noetl/namespace/namespace-ehgraph.yaml`
- `ci/manifests/noetl/serviceaccount-worker-ehgraph-ops.yaml`
- `ci/manifests/noetl/worker-ehgraph-ops-deployment-prod.yaml`

Its CI only validates them; nothing applies them automatically. The kubectl playbooks need a pool with:

- image `ghcr.io/noetl/ehgraph-ops-worker:6.19.2-kubectl-v1.33.13-45663cd` (or the index digest in [Images and Registry](Images-and-Registry))
- `WORKER_POOL_NAME` / pool name `ehgraph-ops`
- `NOETL_FEED_FILTER_SUBJECT=noetl.commands.ehgraph-ops.>`
- `NOETL_EXECUTION_FAIL_ON_STEP_ERROR=true`
- a namespaced Role in `ehgraph` covering the #25 rules plus #26 additions: StatefulSet scale get/update/patch, PVCs get/create, batch Jobs get/list/watch/create/delete, pods/log get, and the existing get/list/watch/create/update/patch/delete on the objects `deploy` already uses

The final ops#416 PR comment lists activation prerequisites (P3) to meet before the owner applies the Deployment. Status from the 2026-12-08 read-only survey of kind `noetl` (`kubectl get` only):

| # | Prerequisite | Status (2026-12-08) |
|---|---|---|
| 1 | Restrict who can select `execution_pool=ehgraph-ops` at the gateway/server | **Not verified** (not visible read-only); treat as open. |
| 2 | Admission policy allowlisting images, ServiceAccounts and volumes in `ehgraph` | **Not satisfied**: no ValidatingAdmissionPolicy, ValidatingAdmissionPolicyBinding, ValidatingWebhookConfiguration or MutatingWebhookConfiguration on kind `noetl`. |
| 3 | Pin Pod Security `*-version` to the cluster minor | **Not satisfied** on kind: the live `ehgraph` namespace has no Pod Security labels (only `kubernetes.io/metadata.name=ehgraph`). The ops#416 manifest sets enforce/warn/audit = `baseline` with `*-version: latest`, not the cluster minor `v1.37` (server v1.37.3). |
| 4 | Write the ledger row at apply time | **Not done**: no `ehgraph-ops` row in `ci/manifests/noetl/ledger` (only `noetl-worker-rust.tsv` and `server-rust.tsv`; the ledger README has no ehgraph mention). The row is written at apply time, and the Deployment is not applied. |
| 5 | Turn off worker flags the ehgraph playbooks do not need | **Not determined**: the Deployment manifest still sets `NOETL_WORKER_AGENT_TOOL`, `NOETL_WORKER_LOCAL_DRIVE`, `NOETL_EXECUTION_WAIT`, `NOETL_PLAYBOOK_AWAIT_PARK` and `NOETL_WARM_ORCHESTRATE_PLUGIN` to `true`. Which of these the playbooks need has not been decided. |

Not applied on kind `noetl` (checked 2026-12-08): the `ehgraph` namespace exists, but there is no `ehgraph-ops` Deployment, no dedicated `ehgraph-ops` ServiceAccount (only `default`), and no Role or RoleBinding in `ehgraph`.

Request activation through the AI Meta hub. Do not edit noetl/ops or apply its manifests from the ehgraph work unless the owner says to.

## Kind `noetl` server and playbook E2E

- At deploy time the server was 3.165.5, below 3.166.0, so the standalone instance was applied with kubectl. The server image is now `localhost/noetl-server-rust:4.1.3`; workers are still `localhost/noetl-worker:6.19.2` (pins `noetl-tools =4.7.1`) as of 2026-12-08. A full playbook E2E on this cluster is still pending the ehgraph-ops pool and Role (merged in ops#416, not applied), and an upgrade of the kind worker to a release with tools >= 6.1.1 (for example [v7.0.4](https://github.com/noetl/worker/releases/tag/v7.0.4), tools 6.1.3) if you want the template fixes without the ehgraph workarounds.
- The live ConfigMap `ehgraph-network` still uses `backup_prefix = "/tmp/ehgraph-backups/ehgraph-network"` (re-checked 2026-12-08). Applying the #28 config (gs:// prefix, optional `ehgraph-gcs` secret or Workload Identity) is a post-merge step not yet done. See [Backups](Backups) and [Deployments](Deployments).

## AI Meta pin

Not re-checked 2026-12-08.

[noetl/ai-meta#609](https://github.com/noetl/ai-meta/pull/609) (merged as `49d5269aefe0d6532063e66bdd64575baf459a54`, 2026-12-05 11:45 AM PT) fast-forwarded the `repos/ehgraph` submodule from `e7098361` to `45663cd5` (the [#27](https://github.com/noetl/ehgraph/pull/27) digest-pin merge).

The current submodule pointer is still `45663cd53d1cad437a76ec2591e0fe08c4fd4c8b`. [#28](https://github.com/noetl/ehgraph/pull/28) merged later the same day (`a1f97f1cbb4523c5af73deb9f1306ad24de4ae43`, 12:01 PM PT) and is **not** in that pin yet.

## GIT_PAT rotation

Not re-checked 2026-12-08.

A GitHub PAT stored as secret `GIT_PAT` in Google Cloud Secret Manager (project `akuksin`) was exposed once in a bot transcript. Rotation is pending. This page does not describe how to read or use the secret.

## Who handles what

Report follow-up (ops#416 activation prerequisites and apply, pin bumps, upgrading the kind worker to a release with tools >= 6.1.1, PAT rotation, applying #28 on the cluster) through the NOETL AI Meta hub. The owner routes it.
