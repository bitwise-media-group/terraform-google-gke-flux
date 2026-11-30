# Applications

An application is a signed OCI image of manifests that its own repo publishes to `oci://<registry>/manifests/<app>`. The
publishing repo needs an entry in the artifact store's `github.manifest_publishers`. The cluster module **seeds** the
application once. After that the image owns itself.

## The seed

For `applications["<key>"]`, Terraform creates these objects in `flux-system` once, through the `application-<key>` helm
release:

| Object                     | Name              | What it does                                                                                                                                                 |
| -------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ResourceSetInputProvider` | `<key>-manifests` | Lists the image's tags (`GARArtifactTag` under the platform registry, `OCIArtifactTag` elsewhere) and resolves the newest tag matching `semver` (`limit: 1`) |
| `ResourceSet`              | `<key>-manifests` | Waits for `FluxInstance/flux`, then emits the two objects below from the resolved tag                                                                        |
| `OCIRepository` (emitted)  | `<key>-manifests` | Pulls and verifies the image: `provider: gcp` or `generic`, optional `secretRef`, cosign keyless or keyed                                                    |
| `Kustomization` (emitted)  | `<key>`           | Applies `path` (default `./deploy/<PLATFORM_TREE>`) with `dependsOn` and `substituteFrom` `cluster-vars` + `<key>-vars` (optional)                           |

Each entry takes `url`, `semver` (default `>=0.0.0`), `path`, `interval` (default `30m`), `depends_on` (default
`["kyverno-policies"]`), `verify`, `pull_secret`, `prune`, `wait` and `timeout` (default `5m`).

```mermaid
sequenceDiagram
    participant TF as terraform
    participant Seed as seed (RSIP + ResourceSet)
    participant K as Kustomization #lt;key#gt;
    participant Img as manifests/#lt;app#gt; image
    TF->>Seed: helm release application-#lt;key#gt; (once)
    Seed->>Img: resolve newest tag in semver, verify signature
    Seed->>K: emit OCIRepository + Kustomization
    K->>Img: apply deploy/#lt;tree#gt; (includes ../../flux)
    K->>Seed: server-side apply the same RSIP + ResourceSet
    Note over Seed,K: the image now owns its own seed,<br/>terraform ignores it from here on
```

### The hand-over

The image's `flux/` directory ships the **same** `ResourceSetInputProvider` and `ResourceSet` under the same names. The
image's `deploy/<tree>/kustomization.yaml` includes `../../flux`.

On its first reconcile, `Kustomization <key>` server-side applies both objects and takes ownership of them. The seed
release has `ignore_changes = all`, so Terraform never fights back. From then on the image can change anything about
itself: its semver range, its `dependsOn`, its path, its verification. **Releasing an application never needs a
`terraform apply`.**

Both objects carry `kustomize.toolkit.fluxcd.io/prune: disabled`, in the seed and in the image. If a release drops
`flux/` by mistake, the application's Kustomization can't prune its own parent and delete itself.

### Removing and resetting

- **To remove an application**, delete its key. The seed release uninstalls. The `ResourceSet` finalizer
  garbage-collects the `Kustomization`, whose finalizer prunes the application.
- **To re-point or reset a seed**, remove the key, apply, then add it back. Changing an existing entry does nothing,
  because the image owns it.

!!! danger "A semver range that matches no tag prunes the application"

    If no tag matches, the input set is empty, which empties the `ResourceSet`. That garbage-collects the
    `Kustomization`, which prunes everything it applied. Keep ranges bounded, for example `<1.0.0 >=0.1.0`.

### Reserved names

Application keys share one flat namespace with the platform's Kustomizations and components, in the registry and in
`flux-system`. A key must be a lowercase label of at most 32 characters, and can't be any of these:

`flux-system`, `flux`, `cilium`, `kyverno`, `kyverno-policies`, `cert-manager`, `cert-manager-issuers`, `external-dns`,
`gateway`, `gateway-api-crds`, `aws-load-balancer-controller`, `rbac`, `secret-sync`, `dex`, `flux-web`, `arc`,
`platform`, `cluster-inputs`, `karpenter`, `kube-prometheus-stack`, `auth-proxy`

The list is the same as terraform-aws-eks-flux's, AWS names included, so an application name is portable across clouds.

## Composition

Everything an application needs outside the cluster comes from **a module in the application's own repo**. The root
wires that module's outputs into the cluster module's generic inputs:

```hcl
module "patchy" {
  source = "git::https://github.com/bitwise-media-group/patchy-app-manifests.git//modules/google?ref=v0.1.0"

  project           = var.project
  platform_registry = var.platform_registry
  secret_prefix     = var.secret_prefix
  domain            = var.patchy_domain
  harnesses         = ["claude"]
  claude            = { provider = "vertex" }
  sso_enabled       = var.sso.enabled
}

module "cluster" {
  source = "github.com/bitwise-media-group/terraform-google-gke-flux"

  platform_components = ["flux-web"]
  workload_grants     = module.patchy.workload_grants          # roles per key, as direct federated principals
  flux                = { namespaces = module.patchy.namespaces, sync = { ref = "edge" } }
  applications        = { patchy = module.patchy.application } # url, semver, verify, depends_on
  application_vars    = { patchy = module.patchy.vars }        # the patchy-vars ConfigMap
  # ...
}
```

| Cluster input             | What the application module emits                                                                             |
| ------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `workload_grants`         | `{ <key> = { namespace, service_account, roles, project } }`: one `google_project_iam_member` per (key, role) |
| `flux.namespaces`         | Namespaces created up front, so out-of-band secrets can land before the application deploys                   |
| `applications[<key>]`     | `url`, `semver`, `path`, `depends_on`, `verify` (`subject` or `keyed`), `pull_secret`                         |
| `application_vars[<key>]` | A `SCREAMING_SNAKE_CASE` map, rendered as the Terraform-reconciled `<key>-vars` ConfigMap                     |

There's no `secret_readers` input on GKE. Secret Manager access is granted on the secret itself, so the application
module that creates a secret also grants its sync service account `roles/secretmanager.secretAccessor` on it. See
[Identity & secrets](identity.md#grants-are-resource-side).

!!! warning "Application modules must not consume cluster outputs"

    The root wires application outputs **into** the cluster module, so an application module taking a cluster output
    would create a cycle. Give it static root inputs only (`project`, `platform_registry`, `secret_prefix`). If
    something truly needs a cluster-minted value, publish the application from [its own root](#from-another-root)
    instead, which reads the cluster's outputs across the state boundary.

`application_vars` is keyed separately from `applications`, so a composite image's inner applications can each have
their own ConfigMap.

## From another root

[`modules/application`](../modules/application.md) publishes one application to an existing cluster from a root of its
own: another state, another repository, another team. The cluster root doesn't change. It exports everything the module
needs as the `application_target` output, and the application root passes that through (with `terraform_remote_state` or
any other channel), beside a `google` provider and a `helm` provider for the cluster:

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

  vars            = { PATCHY_DOMAIN = "patchy.example.com" } # the patchy-vars ConfigMap
  namespaces      = ["patchy", "patchy-agents"]
  workload_grants = module.patchy_app.workload_grants       # project defaults to cluster.project
}
```

| Cluster root input        | `modules/application` equivalent                                                                     |
| ------------------------- | ---------------------------------------------------------------------------------------------------- |
| `applications[<key>]`     | `name` + `image`: the same seed, release `application-<name>`, from the same chart                   |
| `application_vars[<key>]` | `vars`: the `<name>-vars` ConfigMap, in the Terraform-reconciled `application-<name>-inputs` release |
| `flux.namespaces`         | `namespaces`, in the same inputs release                                                             |
| `workload_grants`         | `workload_grants`: one `google_project_iam_member` per (key, role), in `cluster.project` by default  |

The names are identical on purpose, so the manifests can't tell the two apart. It also means an application lives in the
cluster root **or** in its own root, never both. The helm releases collide loudly, because helm refuses a release or an
object another release owns. The IAM members don't: an IAM member binding is shared, so if two roots declare the same
(member, role) pair, destroying either removes it for both. [`examples/application`](../getting-started/examples.md) is
a complete application root, including an application-owned secret and node pool. For dedicated nodes, see
[Capacity](capacity.md#capacity-for-an-application).

**Terraform owns the seed.** Unlike a cluster root's applications, the module keeps `<name>-manifests` under Terraform
on every apply instead of handing it to the image. The application's repository moves its semver range or channel in the
same apply as the infrastructure its next release needs, so a breaking release and the roles, grants or secrets it
depends on land together. The image must not ship its own `flux/` copies of the two objects, or its Kustomization
re-applies them on every reconcile and fights the module.

`image.channel` has no cluster root equivalent. It follows a channel (`edge` or `stable`), so a cluster can track one
before any release exists. No tag moves: a channel is its newest immutable build, the same contract as the platform's
sync (see [Release channels](supply-chain.md#release-channels)). `edge` builds are semver pre-releases
(`0.1.0-edge.20261109153012.g70d3589`), so the seed follows `>=0.0.0-0` narrowed by an `includeTag` regexp for the edge
builds. `stable` follows `>=0.0.0`, the plain releases. `image.semver` bounds `edge` and needs a pre-release bound to
admit any edge build: `^1.0.0-0` follows every edge build up to the next breaking change (on 0.x, `^0.2.0-0` stops
before the next minor). `stable` takes no `semver`: a range alone already follows releases.

## Registry and verification

- **An Artifact Registry url must live under `platform_registry`.** The flux controllers have read rights on that
  repository only. They list its tags through the Artifact Registry API with the same Workload Identity.
- **Any other registry** (ghcr.io, an ECR mirror) is listed and pulled generically. If it needs credentials,
  `pull_secret` names a `kubernetes.io/dockerconfigjson` Secret in `flux-system`, which both the tag listing and the
  pull read. `pull_secret` is rejected for images under the platform registry. The registry decides how an image is
  pulled, not the cloud: a ghcr-hosted image on a GKE cluster is still a generic pull.
- **Keyless verification** (`verify.subject`) pins the application repo's publish workflow. The artifact store exports
  it as `manifest_publishers[<repo>].subject`. The issuer defaults to the platform's, so a keyless entry on a KMS-mode
  cluster must set `verify.issuer` itself.
- **Keyed verification** (`verify.keyed = true`) uses the same `cosign-pub` Secret as the platform, and needs KMS mode.

An entry is keyless or keyed, never both or neither. An unverified application image is never applied.

## Dex clients

An application registers its OIDC clients itself, by shipping `DexClient` objects in its own image. The platform's dex
component runs dex-client-controller, which registers each client with dex and writes its credentials to a Secret beside
it (`<name>-dex-client`, keys `clientID`, `clientSecret` and `issuer`). No Secret Manager secret, grant or cluster apply
is involved, so this works the same from the cluster root and [from another root](#from-another-root).

The platform's own clients (`flux-web` and the workforce client) stay static in `DEX_CLIENTS`. The full recipe is in the
platform docs' [Applications](https://oss.bitwisemedia.uk/flux-manifests/applications/#an-identity).

## What the image has to do itself

The cluster module provides the wiring. The application image is responsible for:

- shipping its own copy of the seed under `flux/` when it's seeded from the cluster root, and no copy when it's
  published from its own root
- syncing its secrets with a `SecretProviderClass` + `SecretSync`, run as the service account its secrets grant accessor
  to
- binding its RBAC on `${RBAC_GROUP_*}`
- registering its OIDC clients as `DexClient` objects
- selecting its dedicated node pool by name, if it has one

The exact recipes are in the [flux-manifests] README.

[flux-manifests]: https://github.com/bitwise-media-group/flux-manifests
