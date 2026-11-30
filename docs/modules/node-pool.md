# node-pool

!!! info "Called by the root, or beside an application"

    The root module calls this one for the `system` pool and for each `node_pools` entry; configure those through the
    cluster module's `system_node_pool` and `node_pools` inputs. An application published from its own root calls it
    directly, beside [application](application.md), fed from the cluster's `application_target` output. See
    [Capacity for an application](../concepts/capacity.md#capacity-for-an-application).

One GKE node pool on an existing cluster. Most clusters need no extra pools: node auto-provisioning creates workload
capacity. Reach for this module when a workload needs dedicated nodes.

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

The pool lives and dies with the root that declares it.

## What it creates

| Resource                     | Carries                                                                                                                |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `google_container_node_pool` | Sizing (machine type, spot, disk, image type, autoscaling bounds, location policy), labels, taints and resource labels |

Everything that is policy rather than sizing is fixed, identically for every pool:

- Nodes run as the given `service_account` (the cluster's dedicated node service account) with the `cloud-platform`
  scope, behind the GKE metadata server (`GKE_METADATA`). Pods see their Workload Identity, never the node's.
- Shielded VM, with secure boot and integrity monitoring.
- Auto-repair and auto-upgrade, with surge upgrades (`max_surge = 1`, `max_unavailable = 0`).

## How it works

**Sizing.** `min_size` and `max_size` are cluster-wide totals by default (`total_min_node_count` /
`total_max_node_count`), so `min_size = 0` gives a scale-to-zero pool whatever its zone count. `size_per_zone = true`
switches to per-zone bounds; the cluster's `system` pool uses this. Moving between the two is an in-place update.

**The initial size.** `initial_size` is GKE's `initial_node_count`, so it's per zone either way. It's set once at
creation and then ignored (`ignore_changes`): the count is the autoscaler's to move.

**Locations.** An empty `node_locations` inherits the cluster's: every zone of a regional cluster, or the control-plane
zone of a zonal one.

**Spot.** `spot = true` runs the pool on Spot VMs. Pair it with `location_policy = "ANY"` so the autoscaler chases spare
capacity across zones. A null `location_policy` takes the GKE default.

**Node images.** `image_type` picks the node image. Null takes the GKE default, `COS_CONTAINERD`. There's no custom
image or bootstrap user data to render.

**Taints.** Effects are `NO_SCHEDULE`, `PREFER_NO_SCHEDULE` or `NO_EXECUTE`, the same enum as the EKS sibling's
node-group module and GKE's own. A taint without a value is sent as the empty string.

**The fixed name.** `name` is the pool's name, not a generated prefix, because GKE caps pool names at 40 characters.
Changing it replaces the pool. The `name` output is the value workloads pin with.

**Replacement is destroy-then-create, on purpose.** The pool doesn't set `create_before_destroy`. Terraform forces it
onto every dependency of a resource that sets it, and the pool depends on the cluster, whose fixed name can't be created
before its predecessor is destroyed. A fixed pool name couldn't be created early either. The cost is a capacity gap
during a forced replacement.

## Scheduling onto the pool

Two things to get right in the workloads that run there:

- **Arm nodes carry a GKE taint of their own.** GKE taints every Arm node `kubernetes.io/arch=arm64:NoSchedule`,
  whatever the pool declares. arm64 workloads must tolerate it as well as the pool's own taints. It doesn't appear in
  the module's `taints` input or output.
- **Pin the pool by name.** Select `cloud.google.com/gke-nodepool: <name>` as well as tolerating the pool's taints.
  Selecting only on labels and taints lets node auto-provisioning satisfy a pending pod by minting a look-alike pool
  when this one is at `max_size`. Pinning the pool name leaves it nothing to match.

--8<-- "modules/node-pool/README.md:tf-docs"
