# The flux contract

Terraform and the platform manifests meet in exactly one place: the **`cluster-vars` ConfigMap** in `flux-system`. Every
platform `Kustomization`, the sync's own included, substitutes from it through `postBuild.substituteFrom`, and
applications can read it too. This page covers how the bootstrap gets flux running, and what the contract carries. The
authoritative consumer table lives in the [flux-manifests] README.

## The bootstrap chain

The [flux-operator](../modules/flux-operator.md) submodule installs helm releases in a fixed order. Helm releases rather
than `kubernetes_manifest` because they avoid plan-time CRD problems: the CRDs don't exist until the first release
installs them.

| #   | Release             | Contents                                                                                                             | After bootstrap               |
| --- | ------------------- | -------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| 1   | `flux-operator`     | The operator and its CRDs (`FluxInstance`, `ResourceSet`, …)                                                         | Adopted by the flux component |
| 2   | `cluster-inputs`    | A local chart: `cluster-vars`, each `<key>-vars` ConfigMap, the pre-created namespaces, and `cosign-pub` in KMS mode | **Terraform-reconciled**      |
| 3   | `flux`              | The `flux-instance` chart's `FluxInstance`, from which the operator creates the controllers and the sync source      | Adopted by the flux component |
| 4   | `application-<key>` | A local chart: one application's seed (see [Applications](applications.md))                                          | Adopted by the application    |

All charts and controller images come from the platform registry: `charts/flux-operator`, `charts/flux-instance` and the
mirrored fluxcd images under `images/ghcr.io/fluxcd`. flux-containers must have populated the store before the first
bootstrap.

Releases 1, 3 and 4 are **bootstrap-only** (`ignore_changes`). The platform's flux component adopts the operator and
instance by release name and follows the newest mirrored charts. So a flux-containers publish upgrades flux on a running
cluster, never a `terraform apply`. `cluster-inputs` stays Terraform-reconciled, so changes to the cluster vars flow
through applies.

The platform controllers run on the system node pool (`role=system`). The operator is pinned there through chart values,
and the flux controllers through a kustomize patch on the generated `flux-system` Deployments. A second patch turns on
helm-controller's `DisableChartDigestTracking` feature gate, so the release versions the provider reads back stay real
chart versions after adoption. Add your own patches with `flux.kustomize_patches`.

## What the FluxInstance syncs

The instance has a single sync: the platform entrypoint image. It authenticates to Artifact Registry as provider `gcp`,
with the flux controllers' Workload Identity.

| Input            | Default                                        | Published as                                                           |
| ---------------- | ---------------------------------------------- | ---------------------------------------------------------------------- |
| `flux.sync.url`  | `oci://<platform_registry>/manifests/platform` | `FLUX_SYNC_URL`                                                        |
| `flux.sync.ref`  | `stable` (or `edge`, `vX.Y.Z`, a build tag)    | `FLUX_SYNC_CHANNEL`, and `FLUX_SYNC_SEMVER`, `FLUX_SYNC_SEMVER_FILTER` |
| `flux.sync.path` | `google`                                       | `PLATFORM_TREE`                                                        |

The entrypoint's `ResourceSet` emits one source per elected component, and every component source follows the same
semver range and filter as the sync. The manifests are per-cloud trees, and `flux.sync.path` selects the `google` tree
(flux-manifests 4.0.0 or later). How a channel maps onto a semver range is covered in
[Release channels](supply-chain.md#release-channels).

### The sync patches

The `FluxInstance` sync has no verify or substitution field, and renders its `ref` as a tag only. So all three ride in
as kustomize patches on the objects it generates:

| Patch                                                     | Target                        | Why                                                                       |
| --------------------------------------------------------- | ----------------------------- | ------------------------------------------------------------------------- |
| `spec.verify`: cosign `matchOIDCIdentity`, or `secretRef` | `OCIRepository` `flux-system` | Keyless pins the manifests subject; KMS mode uses `cosign-pub`            |
| `spec.ref`: `semver` (and `semverFilter`)                 | `OCIRepository` `flux-system` | From `FLUX_SYNC_SEMVER` and `FLUX_SYNC_SEMVER_FILTER`                     |
| `postBuild.substituteFrom: cluster-vars`                  | `Kustomization` `flux-system` | The entrypoint reads the cluster vars like every `Kustomization` it emits |

The `semverFilter` is only added when the filter isn't empty, which means for `edge`. A pinned tag is followed verbatim.

### Flux managing flux

After bootstrap the platform's flux component re-renders the `FluxInstance` this module installed. It must carry the
same patches. Everything it needs, which would otherwise be trapped in bootstrap-only helm values, is published:
`SIGNED_IDENTITY_MANIFESTS`, `FLUX_SYNC_CHANNEL`, `FLUX_SYNC_SEMVER`, `FLUX_SYNC_SEMVER_FILTER`, `FLUX_SYNC_URL` and
`PLATFORM_TREE`.

!!! tip "Re-pointing a running cluster"

    The flux component asserts `FLUX_SYNC_URL` on the `FluxInstance`. Changing `flux.sync.url` and applying moves the
    sync. You don't need a `kubectl patch`.

## Component election

`PLATFORM_COMPONENTS` is the electable tier, and the entrypoint's `ResourceSet` ranges over it. It's
`platform_components` plus `dex` when `sso.enabled`, sorted and comma-joined.

| Tier      | Components                                                                                                                    | Controlled by         |
| --------- | ----------------------------------------------------------------------------------------------------------------------------- | --------------------- |
| Core      | flux, kyverno, kyverno-policies, cert-manager, cert-manager-issuers, external-dns, gateway, rbac, secret-sync, otel-collector | always on             |
| Electable | `flux-web` (the default), `arc`, `kube-prometheus-stack`, `auth-proxy`                                                        | `platform_components` |
| Electable | `dex`                                                                                                                         | `sso.enabled`         |

`auth-proxy`, and `kube-prometheus-stack`'s Grafana route, also need dex. Without dex the elected components still run,
just with no SSO and no human-facing route.

To elect nothing, set `platform_components = []`. The module then publishes the reserved name `none`, because an empty
string would trigger the manifests' elect-everything default.

## The cluster vars

Keys are cloud-neutral wherever the meaning is shared, with the same names and meaning as terraform-aws-eks-flux. Facts
that only exist on Google Cloud get a `GCP_` prefix or a Google-specific name. Nothing in the manifests branches on a
cloud var: the cluster syncs the `google` tree, so no cloud selector is published and the AWS-only keys don't exist
here.

Optional surfaces publish an **empty string** when they're off, so substitution never fails and the manifests can check
for empties. `DEX_CONNECTORS` and `DEX_CLIENTS` are the exception: they default to `[]`, because the manifests always
parse them as JSON.

### Cloud-neutral

| Key(s)                                                                                                    | Value                                                                                                      |
| --------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `CLUSTER_NAME`                                                                                            | `name`                                                                                                     |
| `PLATFORM_REGISTRY`, `CONTAINER_REGISTRY`                                                                 | `platform_registry`: charts, tag listings, the sync artifact and mirrored images                           |
| `SIGNED_IDENTITY_ISSUER`, `SIGNED_IDENTITY_CHARTS`, `SIGNED_IDENTITY_IMAGES`, `SIGNED_IDENTITY_MANIFESTS` | The keyless cosign identities (empty in KMS mode)                                                          |
| `SIGNED_IDENTITY_KMS_KEY`, `COSIGN_PUBLIC_KEY`                                                            | KMS mode: the key name, and its public half as base64 PEM (empty in keyless mode)                          |
| `FLUX_SYNC_URL`, `FLUX_SYNC_CHANNEL`, `FLUX_SYNC_SEMVER`, `FLUX_SYNC_SEMVER_FILTER`, `PLATFORM_TREE`      | The sync, as above. The filter is empty for `stable` or a pin                                              |
| `PLATFORM_COMPONENTS`                                                                                     | The election, as above                                                                                     |
| `PLATFORM_DOMAIN`, `DNS_ZONE_NAME`, `DNS_DOMAIN`, `ACME_EMAIL`                                            | `dns`: the served host (`dns.host` or the zone apex, which `dex.` and `flux.` hang off)                    |
| `GATEWAY_IP`                                                                                              | The Gateway's static address                                                                               |
| `SECRET_PREFIX`                                                                                           | The Secret Manager name prefix (see [Identity & secrets](identity.md#secret-naming))                       |
| `DEX_CONNECTORS`, `DEX_CLIENTS`                                                                           | JSON: the normalised connector, and the platform's relying parties (see [SSO](identity.md#sso))            |
| `RBAC_GROUP_VIEWERS`, `…_DEVELOPERS`, `…_DEVOPS`, `…_ADMINS`                                              | `rbac.groups`, verbatim: a Google Group email or a workforce `principalSet` (see [RBAC](identity.md#rbac)) |

### Google-specific

| Key(s)                              | Value                                                                                     |
| ----------------------------------- | ----------------------------------------------------------------------------------------- |
| `GCP_PROJECT`, `GCP_PROJECT_NUMBER` | `project` and its number                                                                  |
| `GCP_REGION`                        | The region of `location` (a zone's enclosing region for a zonal cluster)                  |
| `GATEWAY_ADDRESS_NAME`              | The reserved (or referenced) global address the gateway component attaches by name        |
| `OTEL_PROJECT`                      | `observability.project`, defaulting to the cluster's own                                  |
| `DEX_DIRECTORY_SA`                  | `sso.directory_sa`, the Workspace directory-reader SA dex's google connector impersonates |

`OCI_PROVIDER` and `ARTIFACT_TAG_PROVIDER` aren't published. The `google` tree defaults them to `gcp` and
`GARArtifactTag`.

### Adding your own

`flux.cluster_vars` adds extra keys, such as a component's chart range:

```hcl
flux = {
  cluster_vars = {
    # pin a component's chart range without a manifests release
    CERT_MANAGER_SEMVER = ">=1.18.0 <2.0.0"
  }
}
```

**Reserved keys always win** over extras with the same name. Every key in the tables above is reserved.

The `flux` output's `cluster_vars` exports the full published map, so you can inspect what a cluster sends to the
manifests.

Nothing application-specific belongs in `cluster-vars`. An application's own values go in its `<key>-vars` ConfigMap,
through `application_vars`, or through [`modules/application`](../modules/application.md)'s `vars` when the application
is published from its own root.

[flux-manifests]: https://github.com/bitwise-media-group/flux-manifests
