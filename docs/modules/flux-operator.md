# flux-operator

!!! info "Internal submodule"

    The root module calls this one from `flux.tf`. You don't call it directly. Configure it through the cluster
    module's `flux`, `applications`, `application_vars` and `signed_identity` inputs.

The flux bootstrap chain. Three helm releases, plus one per application, take an empty cluster to a reconciling GitOps
platform in a single apply. Using helm releases rather than `kubernetes_manifest` avoids plan-time CRD problems.

## What it creates

| Release / resource                        | Contents                                                                                                                             | Lifecycle            |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | -------------------- |
| `helm_release.flux_operator`              | The operator and its CRDs, from `charts/flux-operator` in the platform registry                                                      | Bootstrap-only       |
| `helm_release.cluster_inputs`             | Local chart `charts/cluster-inputs`: `cluster-vars`, each `<key>-vars`, the pre-created namespaces, `cosign-pub` (KMS mode)          | Terraform-reconciled |
| `helm_release.flux_instance`              | The `FluxInstance` (release `flux`), syncing the platform entrypoint image                                                           | Bootstrap-only       |
| `helm_release.application`                | Local chart `../application/charts/application`, one per key: the `ResourceSetInputProvider` + `ResourceSet` named `<key>-manifests` | Bootstrap-only       |
| `google_project_iam_member.registry_read` | `roles/artifactregistry.reader` for `source-controller` and `flux-operator`, when the registry is in the cluster's project           | Terraform-reconciled |

`cluster-inputs` ships inside the module under `charts/`. The application chart lives in [application](application.md)'s
`charts/`, shared by both ways of seeding an application.

Everything else is pulled from the platform registry: the operator and instance charts from `charts/`, and the mirrored
fluxcd controller images from `images/ghcr.io/fluxcd`. flux-containers must have filled the registry before the first
bootstrap. A null chart version installs the newest available at create and pins it in state.

## How it works

### Hand-over

The operator, instance and application releases are **bootstrap-only** (`ignore_changes = all`):

- The platform's flux component adopts `flux-operator` and `flux` by release name, and follows the newest mirrored
  charts from then on. A flux-containers publish, not a `terraform apply`, upgrades flux on a running cluster.
- Each application image ships its own copy of its seed objects and owns them from its first reconcile. See
  [Applications](../concepts/applications.md).

`cluster-inputs` stays Terraform-reconciled, so changes to `cluster-vars` and `<key>-vars` go through applies.

### Patches on the generated objects

`FluxInstance.spec.sync` has no verify field and no substitution field, and renders its `ref` as a tag only. So the
module adds kustomize patches to the objects the operator generates:

| Patch          | Target                                                | Adds                                                                                                     |
| -------------- | ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Verification   | `flux-system` `OCIRepository`                         | `spec.verify`: keyless `matchOIDCIdentity` (issuer and manifests subject), or keyed against `cosign-pub` |
| Channel        | `flux-system` `OCIRepository`                         | `spec.ref.semver` (and `semverFilter` for `edge`), so the sync follows a channel's newest build          |
| Substitution   | `flux-system` `Kustomization`                         | `postBuild.substituteFrom: cluster-vars`, so the platform entrypoint reads the cluster vars              |
| Placement      | Deployments labelled `app.kubernetes.io/part-of=flux` | `nodeSelector: role=system`                                                                              |
| Chart versions | `helm-controller`                                     | `--feature-gates=DisableChartDigestTracking=true`                                                        |

Your own `flux.kustomize_patches` are appended after these. The platform's flux component must carry the same patches,
since it re-renders the `FluxInstance` after bootstrap. See [The flux contract](../concepts/contract.md).

The chart-version gate matters after adoption. helm-controller otherwise appends the artifact digest to the chart
version as build metadata. The helm provider reads that version back into state and then can't find a chart tag that was
never published. The gate rides the bootstrap `FluxInstance`, so no ungated helm-controller ever adopts these releases.

In keyed mode, source-controller verifies against the public key in the `cosign-pub` Secret. It never calls KMS itself.
Each application seed verifies its own image in the `OCIRepository` its `ResourceSet` emits.

### How images are listed and pulled

The **registry** decides, never the cloud:

| Image location               | Tag listing                      | Pull                                                     |
| ---------------------------- | -------------------------------- | -------------------------------------------------------- |
| under the platform registry  | `GARArtifactTag`, via the AR API | `provider: gcp`, with the controllers' Workload Identity |
| anywhere else (ghcr.io, ECR) | `OCIArtifactTag`                 | `provider: generic`, optionally with a `pull_secret`     |

A ghcr-hosted image on a GKE cluster is still a generic pull.

### Registry permissions

`source-controller` pulls the sync artifact and every chart `OCIRepository`. `flux-operator` lists chart tags for
`GARArtifactTag` input providers. Both get direct Workload Identity Federation grants: no Google service accounts, no
annotations.

This module grants them `roles/artifactregistry.reader` only when the registry lives in the cluster's own project
(`grant_registry_read`). For a central registry, the root module grants the same identities on the registry's project
instead, or you feed its `registry_reader_members` output to the artifact store's `reader_members`.

### Placement

Platform controllers run on the always-on system node pool (`role=system`), never on auto-provisioned capacity. The
operator is pinned through chart values, and the flux controllers through the placement patch above.

--8<-- "modules/flux-operator/README.md:tf-docs"
