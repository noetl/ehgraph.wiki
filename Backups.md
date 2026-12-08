# Backups

Last updated 2026-12-07.

Standalone backups default to a durable Google Cloud Storage prefix after [noetl/ehgraph#28](https://github.com/noetl/ehgraph/pull/28).

Related: [Deployments](Deployments), [Operations](Operations), [Open Items](Open-Items), [Lifecycle Playbooks](Lifecycle-Playbooks).

## PR status

[#28](https://github.com/noetl/ehgraph/pull/28) is **merged**. Merge commit `a1f97f1cbb4523c5af73deb9f1306ad24de4ae43` (2026-12-05 12:01 PM PT). CI (`rust`) was green before the merge. Head of the PR was `5810b6c694fa38ff700078f9da5ad2b06e1fcdfc`. Branch `feat/durable-gs-backup` was not deleted as part of the work that opened it.

The storage format did not change (same objects, put-if-absent, `checkpoint.json` last). What changed is the default prefix and how credentials are obtained.

## Design (as merged on `main`)

- Template and instance config: `deploy/template/config.toml`, rendered to `deploy/instances/ehgraph-network/config.toml` by `scripts/render-deploy.sh`. `deploy/config.example.toml` is the network instance with a different header line.
- Default prefix: `gs://noetl-ehgraph/ehgraph/ehgraph-<domain>` (for network, `gs://noetl-ehgraph/ehgraph/ehgraph-network`). The bucket name `noetl-ehgraph` is the conventional default; **the owner creates the bucket** (or changes the prefix). This repository does not create buckets, service accounts, or secrets.
- The old default `/var/backups/ehgraph/...` is not mounted and is not writable by the container user. The documented local fallback is `/var/lib/ehgraph/backups` (on the data volume).
- New default `[backup] auth = "adc"`:
  - If the file at `GOOGLE_APPLICATION_CREDENTIALS` (or, if that env is unset, `/var/run/secrets/ehgraph-gcs/key.json`) exists, mint an access token from that Google service-account JSON key (scope `devstorage.read_write` only).
  - Otherwise use the GKE metadata server (Workload Identity), same as `auth = "metadata"`.
- Other auth values still work: `metadata`, `env:VAR` (short-lived bearer token; a poor fit for a long-running server), `file:PATH`, `none` (emulator).
- The StatefulSet and the restore Job mount an **optional** Secret named `ehgraph-gcs` in namespace `ehgraph`, key `key.json`, at `/var/run/secrets/ehgraph-gcs/key.json`, and set `GOOGLE_APPLICATION_CREDENTIALS`. If the secret is absent the volume is empty and `adc` falls through to Workload Identity. The secret is referenced by name only; nothing in the repo creates it.
- Backup and restore playbooks do not take a prefix of their own; they use the instance ConfigMap. The restore Job carries the same optional secret, so a key file works on restore. An `env:VAR` token is still not copied into the Job.

A service-account private key is a long-lived credential. Prefer Workload Identity on GKE; use the key mainly for kind or clusters with no metadata server. Do not commit keys.

## What the owner must create

1. GCS bucket `noetl-ehgraph` (or change `backup_prefix`).
2. IAM, one of:
   - **GKE Workload Identity** (preferred on GKE): bind the pod's Kubernetes service account (the templates use `default` unless you set one) to a Google service account with `roles/storage.objectCreator` and `roles/storage.objectViewer` on the bucket. Do not create `ehgraph-gcs`. `storage.objects.delete` is not required; ehgraph never deletes from a backup prefix.
   - **Service-account key** (kind, or GKE without Workload Identity): a Google service account with those two roles, then `kubectl -n ehgraph create secret generic ehgraph-gcs --from-file=key.json=<sa.json>`.
3. After merge, replace the live ConfigMap and roll the StatefulSet if you want the cluster to use the new prefix. **This has not been done** on kind `noetl`. The live ConfigMap still has `backup_prefix = "/tmp/ehgraph-backups/ehgraph-network"` (ephemeral). See [Deployments](Deployments).

The `ehgraph-ops` pool in noetl/ops is a separate pending item and is not part of #28.

## Wiki vs repo Operations page

This wiki's [Operations](Operations) page is now in sync with `docs/wiki/Operations.md` on `main` at merge commit `dd577303afa5a0e381cbf8e4177c9247b0c74d49` ([PR #29](https://github.com/noetl/ehgraph/pull/29)), which refreshed the server/worker version figures.
