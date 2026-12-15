# Deployments

Last updated 2026-12-15.

The standalone `ehgraph-network` instance runs on the existing kind cluster `noetl` on the AMD box MS-A2 (`kadyapam@10.50.0.89`, kubectl context `kind-noetl`). It was applied with `kubectl apply`, not the lifecycle playbooks.

Related: [Images and Registry](Images-and-Registry), [Lifecycle Playbooks](Lifecycle-Playbooks), [Backups](Backups), [Open Items](Open-Items).

## Do not touch the rest of the cluster

This cluster also holds the NoETL control plane, postgres, nats, and a test-server. The **embedded** ehgraph instance (`noetl-cluster` / `ehgraph-noetl-cluster`) lives in the noetl-server process. Do not modify, scale, or delete those workloads or namespaces when working on the standalone instance. Only objects in namespace `ehgraph` were added for this deploy.

**Latest published image: `fb09cdb`** (index `sha256:45649272c982b842f6b047ed6e99023184852c5b9056ae6faf3d62eaaf450da9`, also tagged `latest`; published 2026-12-15, see [Images and Registry](Images-and-Registry)). It has **not** been deployed. The kind `noetl` `ehgraph-network` StatefulSet still runs what it ran before the publish (the `e53f879` index below; not re-checked on 2026-12-15). The rollback target stays `e53f879` (`sha256:33e78283cea10eea26c48a91f8aaa2baea303ed7911f00cc4ff33fa41ce95195`).

## Current state (image re-checked 2026-12-13 PT; other rows as of 2026-12-05, afternoon PT)

Namespace `ehgraph` (created for this deploy):

| Object | Notes |
|---|---|
| StatefulSet + Service `ehgraph-network` | 1 replica, image `ghcr.io/noetl/ehgraph@sha256:33e78283cea10eea26c48a91f8aaa2baea303ed7911f00cc4ff33fa41ce95195` (multi-arch index of `e53f879`, tag `e53f879`; deployed 2026-12-13, updated from `sha256:0ae1df7b…`, the `17560ba` index, which stays available as the rollback target) |
| Pod `ehgraph-network-0` | 1/1 Ready, Running, 0 restarts |
| PVC `data-ehgraph-network-0` | 20Gi, Bound, StorageClass `standard` (local-path), volume `pvc-a7beff39-5d01-411a-8ca7-38459f0e99db` |
| ConfigMap `ehgraph-network` | instance config (see backup prefix below) |
| ServiceAccount `default` | the templates do not set a custom SA |

`GET /healthz` on the Service (port 8080) returned **200** with `{"domain":"network","instance_id":"ehgraph-network","mode":"standalone","role":"primary","state":"serving"}` at deploy time and again when this page was written.

### Upgrade to `e53f879` (2026-12-13) and rollback

On 2026-12-13 the StatefulSet was updated in place:

```bash
kubectl --context kind-noetl -n ehgraph set image statefulset/ehgraph-network \
  ehgraph=ghcr.io/noetl/ehgraph@sha256:33e78283cea10eea26c48a91f8aaa2baea303ed7911f00cc4ff33fa41ce95195
kubectl --context kind-noetl -n ehgraph rollout status statefulset/ehgraph-network
```

After the rollout `ehgraph-network-0` was 1/1 Running with 0 restarts, the PVC stayed Bound, `/healthz` returned 200, and the logs had no errors or warnings.

Rollback to the previous build `17560ba`:

```bash
kubectl --context kind-noetl -n ehgraph set image statefulset/ehgraph-network \
  ehgraph=ghcr.io/noetl/ehgraph@sha256:0ae1df7b4cbc607ed981c747a371aea1beb29f3627fde6b2dcc9e0cfffbe9dbd
kubectl --context kind-noetl -n ehgraph rollout status statefulset/ehgraph-network
```

New metrics exposed by `e53f879` on `/metrics` (all were 0 on the idle instance right after the deploy):

- `ehgraph_head_view_compactions_total`: background head-view compactions
- `ehgraph_head_view_compaction_failures_total`: background compactions that failed
- `ehgraph_head_view_compactions_skipped_total`: background compactions skipped
- `ehgraph_head_view_rebuilds_coalesced_total`: rebuilds shared by concurrent readers
- `ehgraph_head_view_compactions_pending`: background compactions queued or running (gauge)
- `ehgraph_tx_conflict_checks_total{path="indexed"}` and `{path="full_scan"}`: transaction conflict checks by path

The pre-deploy snapshot of namespace `ehgraph` is on MS-A2 in `~/scratch/ehgraph-snapshot-20261213/` (mode 0700).

### NoETL versions on this cluster

| When | Server image | Worker image |
|---|---|---|
| At deploy time (2026-12-05 11:32 AM PT), recorded in the before-state snapshot | `localhost/noetl-server-rust:3.165.5` | `localhost/noetl-worker:6.19.2` |
| When this page was written (same day, afternoon PT) | `localhost/noetl-server-rust:4.1.3` (1/1 Ready) | `localhost/noetl-worker:6.19.2` (user pool and system pool unchanged) |

Server 3.165.5 is below the playbook floor (3.166.0), which is why the deploy was a plain `kubectl apply` of `deploy/instances/ehgraph-network/statefulset.yaml` from `main` at `45663cd`. Server 4.1.3 is above that floor, but there is still **no** `ehgraph-ops` pool, Role, or ServiceAccount in this cluster, so a playbook E2E has not been run here. There is no `ehgraph-ops` object in any namespace (checked 2026-12-05).

The before-state snapshot (namespaces and workloads before the ehgraph namespace was created) is on the AMD box: `~/scratch/ehgraph-deploy-noetl-20261205/before.txt` (mtime 2026-12-05 9:04 AM PT).

## How it was applied

1. The published image was imported into the kind node's containerd under the digest reference. At that moment the ghcr packages were private, so a live pull would have been `ImagePullBackOff`. The packages are public as of this writing (see [Images and Registry](Images-and-Registry)); a new node would now be able to pull.
2. `kubectl create namespace ehgraph`
3. ConfigMap `ehgraph-network` from a local config file (not the repo example): `backup_prefix` was set to `/tmp/ehgraph-backups/ehgraph-network` because the image user cannot write `/var/backups/...`.
4. `kubectl apply -f deploy/instances/ehgraph-network/statefulset.yaml` from `main` at `45663cd` (digest-pinned image). Rollout completed.

No objects were changed in `noetl`, `postgres`, `nats`, or `test-server`.

## Backup on this cluster

The live ConfigMap still has `backup_prefix = "/tmp/ehgraph-backups/ehgraph-network"`. That path is inside the container and is lost on pod restart; it is not a durable target. [PR #28](https://github.com/noetl/ehgraph/pull/28) (merged) changes the template default to `gs://noetl-ehgraph/ehgraph/ehgraph-network`. Those post-merge steps have **not** been applied here. See [Backups](Backups).

## Bearer tokens (paths only)

Two random bearer tokens were generated at deploy time and stored **only** on the AMD box, mode 0600, directory mode 0700:

- `~/scratch/ehgraph-deploy-noetl-20261205/secrets/admin.token` (principal `ops`, namespace `*`)
- `~/scratch/ehgraph-deploy-noetl-20261205/secrets/contract.token` (principal `contract`, namespace `lab`)
- `~/scratch/ehgraph-deploy-noetl-20261205/secrets/config.toml` (the ConfigMap source; contains those tokens)

Do not commit, log, or paste the values. This page does not include them.

## How to remove only this instance

```bash
kubectl --context kind-noetl delete namespace ehgraph
```

The PVC's StorageClass `standard` has reclaim policy `Delete`, so the volume goes with the namespace. This removes the standalone instance only. Do not delete the `noetl` namespace or the kind cluster itself as part of tearing this down.
