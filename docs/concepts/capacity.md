# Capacity

The cluster has two kinds of capacity. A **system node pool** is always on and carries the platform. **Node
auto-provisioning** creates everything else on demand. `node_pools` adds static pools for the cases auto-provisioning
can't express. An application published from its own root brings [its own capacity](#capacity-for-an-application), if it
needs any.

Every static pool, the system pool included, is built by [`modules/node-pool`](../modules/node-pool.md), and every pool
runs as the cluster's node service account.

## The system node pool

A pool named `system`, labelled `role=system`. The platform controllers are pinned to it with
`nodeSelector role=system`: the flux operator through its chart values, the flux controllers through a kustomize patch
on their Deployments, and kyverno, cert-manager and the other components through the platform manifests. That keeps them
away from auto-provisioned workload capacity, which comes and goes with demand.

`system_node_pool` sets its shape:

| Field           | Default         | Notes                                                                     |
| --------------- | --------------- | ------------------------------------------------------------------------- |
| `machine_type`  | `e2-standard-2` |                                                                           |
| `min_size`      | `1`             | Per zone. The cluster's floor.                                            |
| `max_size`      | `2`             | Per zone.                                                                 |
| `initial_size`  | `1`             | Per zone, at creation only.                                               |
| `disk_size_gib` | `50`            |                                                                           |
| `image_type`    | `null`          | The GKE default, `COS_CONTAINERD`. A change recreates the nodes by surge. |

The system pool counts **per zone** (`size_per_zone = true`), where other pools default to cluster-wide totals. A
regional cluster across three zones runs at least three system nodes with the defaults. Narrow `zones` to shrink that.
The `system_node_pool` output carries the pool's name, id and the labels the controllers pin with.

## Node auto-provisioning

Node auto-provisioning is GKE's answer to pending pods that fit no pool: it creates a pool shaped for them and removes
it once it's empty. It runs with the `BALANCED` autoscaling profile, and `node_auto_provisioning` sets its cluster-wide
ceilings across every auto-provisioned pool:

| Field            | Default | Meaning                                  |
| ---------------- | ------- | ---------------------------------------- |
| `min_cpu`        | `0`     | Floor on total vCPU                      |
| `max_cpu`        | `64`    | Ceiling on total vCPU                    |
| `min_memory_gib` | `0`     | Floor on total memory                    |
| `max_memory_gib` | `256`   | Ceiling on total memory                  |
| `disk_size_gib`  | `100`   | Boot disk of every auto-provisioned node |

Terraform owns the whole of it. There's nothing on the manifests side to render, and no CRD to wait for. The pools it
creates take the same policy as the static ones: the node service account with the `cloud-platform` scope, Shielded VM
with secure boot and integrity monitoring, auto-repair and auto-upgrade, and surge upgrades of one node at a time.

Most clusters need nothing beyond the system pool and auto-provisioning.

## Static node pools

`node_pools` adds cluster-owned pools for what auto-provisioning can't express, such as a fixed Spot pool. It's keyed by
pool name, and `system` is reserved. Each entry takes `modules/node-pool`'s optional inputs with the same defaults:

| Field                     | Default         | Notes                                                                   |
| ------------------------- | --------------- | ----------------------------------------------------------------------- |
| `node_locations`          | `[]`            | Empty inherits the cluster's                                            |
| `machine_type`            | `e2-standard-2` |                                                                         |
| `spot`                    | `false`         | Pair with `location_policy = "ANY"`                                     |
| `min_size`, `max_size`    | `1`, `3`        | Cluster-wide totals, unless `size_per_zone` is set. `0` scales to zero. |
| `size_per_zone`           | `false`         |                                                                         |
| `initial_size`            | `1`             | Per zone, at creation only                                              |
| `disk_size_gib`           | `50`            |                                                                         |
| `disk_type`, `image_type` | `null`          | The GKE defaults                                                        |
| `labels`, `taints`        | `{}`, `[]`      | Taint effects are `NO_SCHEDULE`, `PREFER_NO_SCHEDULE` or `NO_EXECUTE`   |
| `location_policy`         | `null`          | `BALANCED` or `ANY`                                                     |
| `resource_labels`         | `{}`            | GCP labels on the instances, for billing                                |

[`examples/complete`](../getting-started/examples.md) adds a tainted Spot pool for batch work that scales to zero:

```hcl
node_pools = {
  batch-spot = {
    machine_type    = "e2-standard-4"
    spot            = true
    location_policy = "ANY"
    min_size        = 0
    max_size        = 4
    initial_size    = 0
    labels          = { workload = "batch" }
    taints          = [{ key = "workload", value = "batch", effect = "NO_SCHEDULE" }]
  }
}
```

The `node_pools` output carries each pool's name, id, labels and taints.

### What every pool shares

`modules/node-pool` fixes everything that's policy rather than sizing, identically for every pool:

- Nodes run as the given service account with the `cloud-platform` scope, behind the GKE metadata server.
- Shielded VM, with secure boot and integrity monitoring.
- Auto-repair and auto-upgrade, with surge upgrades (`max_surge = 1`, `max_unavailable = 0`).
- `initial_size` is set once at creation and then ignored. The count is the autoscaler's to move.

The pool name is fixed, not a generated prefix, because GKE caps pool names at 40 characters. Changing it replaces the
pool. There's deliberately no `create_before_destroy`, so a replacement is destroy-then-create.

## Capacity for an application

[`modules/application`](../modules/application.md) owns no nodes. An application whose pods fit auto-provisioned
capacity needs nothing more. One that needs dedicated capacity, such as Arm nodes or a pool only its pods tolerate,
calls [`modules/node-pool`](../modules/node-pool.md) itself, beside its `modules/application` call. The pool is sized
and tainted where the workload is declared, and lives and dies with that root.

Feed it from the same `application_target` output the application module takes. It carries every node fact the module
needs:

| `application_target` field | `modules/node-pool` input |
| -------------------------- | ------------------------- |
| `project`                  | `project`                 |
| `name`                     | `cluster`                 |
| `location`                 | `location`                |
| `node_locations`           | `node_locations`          |
| `node_service_account`     | `service_account`         |

```hcl
locals {
  cluster = data.terraform_remote_state.cluster.outputs.application_target
}

module "arc_arm64" {
  source = "git::https://github.com/bitwise-media-group/terraform-google-gke-flux.git//modules/node-pool?ref=vX.Y.Z"

  project         = local.cluster.project
  cluster         = local.cluster.name
  location        = local.cluster.location
  node_locations  = local.cluster.node_locations
  service_account = local.cluster.node_service_account
  name            = "arc-arm64"

  machine_type = "t2a-standard-4"
  min_size     = 0 # cluster-wide totals: scales to zero when idle
  max_size     = 4
  initial_size = 0

  labels = { workload = "arc" }
  taints = [{ key = "workload", value = "arc", effect = "NO_SCHEDULE" }]
}
```

[`examples/application`](../getting-started/examples.md) shows the node pool and the application module together. Two
things matter in the workloads that run on such a pool.

### Arm nodes carry a GKE taint of their own

GKE taints every Arm node `kubernetes.io/arch=arm64:NoSchedule`, whatever the pool declares. arm64 workloads must
tolerate it alongside the pool's own taints. It doesn't appear in the module's `taints` input or output, and you don't
need to list it.

### Pin the pool by name

Select `cloud.google.com/gke-nodepool: <name>` as well as tolerating the pool's taints. If a workload selects only on
labels and tolerates the taints, node auto-provisioning can satisfy a pending pod by creating a look-alike pool, with
the same labels and taints but an auto-provisioned machine type, whenever the dedicated pool is at `max_size`. Pinning
the pool name leaves it nothing to match.

## Node permissions

The node service account is `<name>-nodes`, created by the module. No pool ever runs as the project's default compute
service account. It carries these project roles:

- `roles/logging.logWriter`
- `roles/monitoring.metricWriter`
- `roles/monitoring.viewer`
- `roles/stackdriver.resourceMetadata.writer`
- `roles/artifactregistry.reader`, for image pulls, when the platform registry is in the cluster's own project

For a central registry, the read grant is made on the registry's project instead. See
[Bootstrap order](bootstrap-order.md#registry-reads-before-the-first-reconcile).

Pods never act as this account. Every `modules/node-pool` pool runs the GKE metadata server, so a pod gets its own
Workload Identity and nothing else. See [Identity & secrets](identity.md).
