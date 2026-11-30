# application

Publishes one application to an existing cluster's Flux instance from a root of its own: another state, another
repository, another team. The cluster root doesn't change. The module reads the cluster through the root's
`application_target` output and creates everything the cluster root would otherwise create for the application.

```hcl
module "patchy" {
  source = "git::https://github.com/bitwise-media-group/terraform-google-gke-flux.git//modules/application?ref=vX.Y.Z"

  name    = "patchy"
  cluster = data.terraform_remote_state.cluster.outputs.application_target

  image = {
    url    = "oci://<registry>/manifests/patchy"
    semver = "<1.0.0 >=0.1.0"
    verify = { subject = "^https://github\\.com/bitwise-media-group/patchy-app-manifests/.+$" }
  }

  vars       = { PATCHY_DOMAIN = "patchy.example.com" }
  namespaces = ["patchy", "patchy-agents"]

  workload_grants = {
    patchy-egress-broker = {
      namespace       = "patchy"
      service_account = "patchy-egress-broker"
      roles           = ["roles/aiplatform.user"] # project defaults to cluster.project
    }
  }
}
```

The root needs a `google` provider for the cluster's project, and a `helm` provider pointed at the cluster. Both charts
ship inside the module, so the helm provider needs no registry credentials. `examples/application` reads the endpoint
and CA certificate through a `google_container_cluster` data source and authenticates with a `google_client_config`
token. See [Examples](../getting-started/examples.md).

## What it creates

| Release / resource                   | Contents                                                                                                                                              | Lifecycle            |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| `helm_release.seed`                  | Local chart `charts/application` (shared with the cluster root), release `application-<name>`: the `<name>-manifests` RSIP + `ResourceSet`            | Terraform-reconciled |
| `helm_release.inputs`                | Local chart `charts/inputs`, release `application-<name>-inputs`: the `<name>-vars` ConfigMap and the pre-created namespaces, only when there are any | Terraform-reconciled |
| `google_project_iam_member.workload` | One per (grant, role) in `workload_grants`, bound to a direct Workload Identity Federation principal                                                  | Terraform-reconciled |

## How it works

### Same names as the cluster root

Every name matches what the cluster root mints for an application it seeds itself: release `application-<name>`, seed
objects `<name>-manifests`, Kustomization `<name>` and ConfigMap `<name>-vars`. The manifests can't tell the two apart.

An application lives in the cluster root **or** in its own root, never both. Helm collisions are loud: helm refuses a
release or an object another release owns. IAM collisions are not. An IAM member binding is shared, so if two roots
declare the same (member, role) pair, nothing fails, and destroying either one removes it for both.

### Terraform owns the seed

Unlike a cluster root's applications, which hand their seed to the image after bootstrap, this module keeps the seed
under Terraform on every apply. The application's repository moves its semver range or channel in the same apply as the
infrastructure its next release needs. A breaking release and the grants or secrets it depends on land together.

So the image must **not** ship its own `flux/` copies of the two seed objects. If it does, its Kustomization re-applies
them on every reconcile and fights the module.

Destroying the module uninstalls the seed. The `ResourceSet` finalizer garbage-collects the Kustomization, whose own
finalizer prunes the application.

### Channels

`image.channel` has no cluster root equivalent. It follows a channel, `edge` or `stable`, so a cluster can track one
before any release exists:

| Channel  | Follows                                                                                      |
| -------- | -------------------------------------------------------------------------------------------- |
| `edge`   | `image.semver` (default `>=0.0.0-0`), narrowed by an `includeTag` regexp for the edge builds |
| `stable` | `>=0.0.0`, the plain releases. It takes no `semver`                                          |
| (none)   | `image.semver` (default `>=0.0.0`, every release)                                            |

Edge builds are semver pre-releases, so a range for `edge` needs a pre-release bound to admit any. `^1.0.0-0` follows
every edge build up to the next breaking change. On 0.x, `^0.2.0-0` stops before the next minor. The plan fails if a
range has no such bound. See [Release channels](../concepts/supply-chain.md#release-channels).

### The cluster input

`cluster` is the cluster root's `application_target` output, verbatim:

| Field                                                | Used for                                                                          |
| ---------------------------------------------------- | --------------------------------------------------------------------------------- |
| `name`                                               | Not read here. The GKE cluster name, which a [node-pool](node-pool.md) call joins |
| `namespace`                                          | Where the seed and the vars live (the flux namespace)                             |
| `platform_registry`                                  | Picks the listing and pull dialect, as in [flux-operator](flux-operator.md)       |
| `tree`                                               | The default image path, `./deploy/<tree>`                                         |
| `issuer`, `keyed`                                    | The default keyless issuer, or KMS mode (null issuer, `cosign-pub` verification)  |
| `project`, `project_number`, `workload_pool`         | The workload grants' default project, and the `principal://` members they bind    |
| `secret_prefix`                                      | Not read here. Name the application's own Secret Manager containers under it      |
| `location`, `node_locations`, `node_service_account` | Not read here. A [node-pool](node-pool.md) call beside this module reads them     |

The node fields are optional in the variable type, so `application_target` passes straight through.

The image's validations run against it. An Artifact Registry image outside `platform_registry`, a keyed image on a
keyless cluster and a pull secret on the platform registry all fail at plan.

### Secrets

There's no `secret_readers` input. Secret Manager access is granted on the secret itself. Create the application's
containers in the same root, named under `cluster.secret_prefix`, and grant their sync service account
`roles/secretmanager.secretAccessor` on each. The `workload_members` output, or `cluster.project_number` and
`cluster.workload_pool`, compose the principal. `examples/application` shows the pattern.

### Capacity

The module owns no nodes. An application that needs dedicated capacity calls [node-pool](node-pool.md) beside this
module, fed from the same `application_target`. See [Capacity](../concepts/capacity.md#capacity-for-an-application).

### Dex clients

The module has no dex input. An application ships `DexClient` objects in its own image, and the platform's
dex-client-controller registers them. See [Applications](../concepts/applications.md).

--8<-- "modules/application/README.md:tf-docs"
