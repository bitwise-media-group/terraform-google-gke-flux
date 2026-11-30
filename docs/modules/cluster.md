# cluster (root)

The root module: a GKE Standard cluster running Dataplane V2, Workload Identity and node auto-provisioning, bootstrapped
into flux-operator and syncing a cosign-signed platform from Artifact Registry.

```hcl
module "cluster" {
  source = "git::https://github.com/bitwise-media-group/terraform-google-gke-flux.git?ref=vX.Y.Z"

  name     = "platform-x"
  project  = "x-patchy-app-ab12"
  location = "us-central1" # a region builds a regional cluster, a zone a zonal one

  network = {
    network             = "projects/<host project>/global/networks/<network>"
    subnetwork          = "projects/<host project>/regions/us-central1/subnetworks/<subnet>"
    pods_range_name     = "<pods range>"
    services_range_name = "<services range>"
  }

  platform_registry = module.store.platform_registry
  signed_identity = {
    manifests_subject  = module.store.signed_identity_subjects.manifests
    containers_subject = module.store.signed_identity_subjects.containers
  }
}
```

Only those six inputs are required. Everything else is an optional surface that stays off, or takes a sensible default,
until you configure it. [Examples](../getting-started/examples.md) has a minimal and a complete root.

## What it creates

| Area              | Resources                                                                                                                                                                        | See                                                                                               |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Control plane     | `google_container_cluster` (VPC-native, Dataplane V2, private nodes, Gateway API, release channel), optional authorized networks and private endpoint, logging and monitoring    | [Networking](../concepts/networking.md)                                                           |
| Secrets           | The Secret Manager CSI add-on and Integrated Secret Synchronization (`secret_sync`), with a 120s rotation interval                                                               | [Identity & secrets](../concepts/identity.md)                                                     |
| Access            | Google Groups for RBAC (`rbac.enabled`); with `sso.kubectl`, a workforce pool, its dex OIDC provider and `roles/container.clusterViewer` for the pool                            | [Identity & secrets](../concepts/identity.md#rbac), [kubectl through dex](../concepts/kubectl.md) |
| Serving           | The Gateway's global static address (reserved, or looked up by name); a lookup of the delegated Cloud DNS zone                                                                   | [Networking](../concepts/networking.md)                                                           |
| Capacity          | The node service account and its project roles, the `system` pool and each `node_pools` entry through [node-pool](node-pool.md), node auto-provisioning limits                   | [Capacity](../concepts/capacity.md)                                                               |
| Workload identity | Direct Workload Identity Federation grants for the platform's pairs and `workload_grants`; kyverno's KMS verifier grants; registry reader grants on a central registry's project | [Identity & secrets](../concepts/identity.md)                                                     |
| SSO               | Generated dex client secrets (write-only), the `flux-web-auth-config` document, their accessor grants, and the directory-reader SA binding                                       | [Identity & secrets](../concepts/identity.md#sso)                                                 |
| Flux              | The `cluster-vars` contract, the KMS public key lookup (KMS mode) and the [flux-operator](flux-operator.md) bootstrap chain                                                      | [The flux contract](../concepts/contract.md)                                                      |

GKE manages DNS, metrics, CSI and the metadata server itself, so there is no add-on surface here.

## Input groups

The inputs fall into a few groups. The full table is below.

- **Required wiring:** `name`, `project`, `location`, `network`, `platform_registry`, `signed_identity`.
- **Control plane:** `kubernetes_version`, `release_channel`, `zones`, `deletion_protection`, `private_endpoint`,
  `master_authorized_networks`, `rbac`, `labels`.
- **Capacity:** `system_node_pool`, `node_pools`, `node_auto_provisioning`.
- **Serving:** `dns`, `gateway`, `observability`, `managed_opentelemetry`.
- **Platform election:** `platform_components`, `sso`, `flux`, `secret_prefix`, `secret_sync`.
- **Application wiring:** `applications`, `application_vars`, `workload_grants`, `flux.namespaces`. See
  [Applications](../concepts/applications.md).
- **Contract overrides:** `workload_identity`, the namespace and service account pairs the platform grants bind to.
  Override it only to track a manifests change.

`signed_identity` takes exactly one mode. Set both keyless subjects, or set `kms_key_name` alone. See
[Registry & signing](../concepts/supply-chain.md).

## Outputs for other roots

A few outputs exist to be passed on:

- `application_target` goes verbatim to [application](application.md)'s `cluster` input, and feeds a
  [node-pool](node-pool.md) call beside it.
- `registry_reader_members` lists every identity that reads the platform registry. Feed it to the artifact store's
  `reader_members` when the store lives in another project and the apply identity can't grant reads there.
- `secret_prefix` and `workload_members` let other modules name Secret Manager containers and grant their readers
  resource-side.
- `kubectl_oidc` carries the workforce pool, the `group_principal_prefix` for `rbac.groups` and the login commands.

## Provider configuration

The module needs `google`, `google-beta`, `helm` and `random` providers. `random` needs no configuration. The cluster
resource itself uses `google-beta`, which the examples leave unconfigured: Terraform then gives it a default
configuration, and the module sets `project` on the cluster explicitly. If your `google` provider carries settings
beyond environment defaults, give `google-beta` the same ones.

Configure `google` for the cluster's project. Configure helm's Kubernetes auth with the cluster's endpoint and CA
certificate from this module's outputs and a token from `google_client_config`. Add a registry login for the chart
pulls, using `oauth2accesstoken` and the same token:

```hcl
data "google_client_config" "default" {}

provider "helm" {
  kubernetes = {
    host                   = "https://${module.cluster.endpoint}"
    cluster_ca_certificate = base64decode(module.cluster.ca_certificate)
    token                  = data.google_client_config.default.access_token
  }

  registries = [
    {
      url      = "oci://${split("/", var.platform_registry)[0]}"
      username = "oauth2accesstoken"
      password = data.google_client_config.default.access_token
    }
  ]
}
```

There is no `kubernetes` provider. Everything in the cluster is installed through helm. See the
[examples](../getting-started/examples.md) and [Caveats](../reference/caveats.md).

!!! info "Generated reference"

    Everything below is generated by terraform-docs from the module source and embedded from the root `README.md`.

--8<-- "README.md:tf-docs"
