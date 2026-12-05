# Lifecycle Playbooks

Last updated 2026-12-05.

The ehgraph lifecycle and ops playbooks were ported from the old Python NoETL `/api/mcp/.../lifecycle/{verb}` route to the Rust server dialect in [noetl/ehgraph#25](https://github.com/noetl/ehgraph/pull/25) and [noetl/ehgraph#26](https://github.com/noetl/ehgraph/pull/26). The caller runs them with `POST /api/execute` and passes the catalog `kind: Mcp` resource as `workload.mcp_resource`. There is no per-verb MCP lifecycle dispatch on the Rust server.

Related: [Lifecycle end to end on kind](Lifecycle-E2E-Kind), [Operations](Operations), [Images and Registry](Images-and-Registry), [Open Items](Open-Items).

## Minimum versions

- noetl-server **3.166.0** or later
- noetl-worker **6.19.2** or later (the kind run and the ops-worker image used 6.19.2, which resolved noetl-tools 4.7.1)

The kind `noetl` cluster was below this floor at deploy time (server 3.165.5), so that deploy used `kubectl apply`, not the playbooks. See [Deployments](Deployments).

## How to run a verb

```bash
curl -sS -X POST "$NOETL/api/execute" -H 'content-type: application/json' -d "$(
  jq -n --argjson r "$(yq -o=json playbooks/automation/agents/ehgraph/resources/ehgraph-network.yaml)" \
    '{path: "automation/agents/ehgraph/lifecycle/deploy",
      execution_pool: "ehgraph-ops",
      workload: {mcp_resource: $r}}')"
```

`execution_pool` is required for the kubectl verbs (see below). Paths:

| Verb | Playbook path | Pool |
|---|---|---|
| status | `automation/agents/ehgraph/lifecycle/status` | any (HTTP) |
| discover | `automation/agents/ehgraph/lifecycle/discover` | any (HTTP) |
| deploy | `automation/agents/ehgraph/lifecycle/deploy` | `ehgraph-ops` |
| undeploy | `automation/agents/ehgraph/lifecycle/undeploy` | `ehgraph-ops` |
| redeploy | `automation/agents/ehgraph/lifecycle/redeploy` | `ehgraph-ops` |
| restart | `automation/agents/ehgraph/lifecycle/restart` | `ehgraph-ops` |
| backup | `automation/agents/ehgraph/ops/backup` | any (HTTP, admin credential) |
| restore | `automation/agents/ehgraph/ops/restore` | `ehgraph-ops` (needs `workload.confirm: restore-<domain>`) |
| contract | `automation/agents/ehgraph/contract/graph_tools` | any (MCP, contract credential) |

`status` and `discover` are HTTP. `backup` is `POST .../v1/admin/backup`. The kubectl verbs (`deploy`, `undeploy`, `redeploy`, `restart`, `restore`) must run on the `ehgraph-ops` pool: the stock worker image has no kubectl, and the server selects a pool per execution, not per step. The resource names the pool in `spec.deployment.ops_pool`. As of 2026-12-05 that pool is not defined in noetl/ops and is not present on the kind `noetl` cluster; see [Open Items](Open-Items).

`NOETL_EXECUTION_FAIL_ON_STEP_ERROR=true` must be set on the ehgraph-ops pool. Without it a refused execution can end `COMPLETED` even though the guard stopped kubectl. The kind E2E confirmed the verb step still re-refuses on its own (double guard).

## Fail-closed rules

The mutating playbooks (`deploy`, `undeploy`, `redeploy`, `restart`, `restore`) refuse at the `start` step (exit 2, no kubectl) when:

- the resource is missing, or has no domain
- `spec.deployment.mode` is Embedded (any spelling checked in tests)
- the domain, name, or namespace is `noetl-cluster` / `ehgraph-noetl-cluster` / `noetl`
- the name or namespace is not derived from the domain

The embedded `noetl-cluster` instance is status/discover only. Do not deploy, undeploy, or restore it through these playbooks. `restore` also requires `workload.confirm: restore-<domain>` (wrong or missing confirm is exit 2).

## Credentials

Registered NoETL bearer credentials, named:

- `ehgraph_admin` — operator grant, namespace `*` (backup)
- `ehgraph_contract` — contract grant (contract playbook)

On worker 6.19.2 the structured form `auth: {type: bearer, credential: X}` does **not** resolve a keychain credential (`Credential 'X' not found in context`). The playbooks use the alias string form, `auth: '{{ workload.admin_credential }}'` or `auth: '{{ workload.credential }}'`. That worker bug is still open: [noetl/worker#415](https://github.com/noetl/worker/issues/415).

The contract playbook uses `execution_id: 'contract-{{ execution_id }}'`. A bare `'{{ execution_id }}'` still renders as a number in the worker currently deployed (6.19.2, tools 4.7.1). tools 6.1.1 keeps the expression's own type, but no worker release has picked up 6.1.1 yet, so ehgraph keeps the prefix workaround. See [Open Items](Open-Items).

## Merged pull requests

| PR | Merge commit | Merged (America/Los_Angeles) | What |
|---|---|---|---|
| [#25](https://github.com/noetl/ehgraph/pull/25) | `8fc662600f7abd398ed1e74c3107a5e85c7ef95b` | 2026-12-05 8:59 AM PT | Port lifecycle/ops playbooks to the Rust server dialect |
| [#26](https://github.com/noetl/ehgraph/pull/26) | `e70983610dd04bff6d644f7985954b8736a881e0` | 2026-12-05 9:01 AM PT | Real restore Job; failed Job is deleted so the claim can be removed |
| [#27](https://github.com/noetl/ehgraph/pull/27) | `45663cd53d1cad437a76ec2591e0fe08c4fd4c8b` | 2026-12-05 11:29 AM PT | Pin the StatefulSet image to the published digest |
| [#28](https://github.com/noetl/ehgraph/pull/28) | `a1f97f1cbb4523c5af73deb9f1306ad24de4ae43` | 2026-12-05 12:01 PM PT | Default backups to `gs://` with `adc` auth (see [Backups](Backups)) |

All four used a merge commit (same method as #24). The playbook branches were not deleted.

An end-to-end run of #25 and #26 was done on a throwaway kind cluster (`ehgraph-e2e-20261205`, later deleted) on 2026-12-05. Results: [Lifecycle-E2E-Kind — Verified run](Lifecycle-E2E-Kind#verified-run-2026-12-05).
