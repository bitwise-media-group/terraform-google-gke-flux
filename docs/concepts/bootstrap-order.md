# Bootstrap order

One `terraform apply` against a prepared project has to produce a reconciling cluster. That only works if resources are
created in a strict order, both across repositories and inside the module. Every `depends_on` in the module exists to
hold that order.

GKE removes the problem that drives the EKS sibling's ordering: Dataplane V2 is part of the cluster, so a node reaches
`Ready` without anything Terraform installs. What's left is mostly IAM. A project's Workload Identity pool only exists
once its first Workload Identity cluster does, the operator needs somewhere to schedule, and flux needs a registry that
already holds what it pulls.

## Across repositories

The cluster is the last of several roots. Each step feeds the next:

| Step | Where                         | What it provides                                                                                                                                                                      |
| ---- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | cloud-accounts                | The project, shared-VPC subnet and secondary ranges, Cloud NAT, the APIs, the delegated Cloud DNS zone, the `ingress` global static IP and the org WIF pool (its `github_wif` output) |
| 2    | the artifact store            | The `platform` repository and the publisher service accounts, fed to the publishing repos as Actions variables                                                                        |
| 3    | flux-containers               | Every chart and image the platform uses, mirrored and signed                                                                                                                          |
| 4    | flux-manifests (>= 4.0.0)     | The signed `manifests/platform` entrypoint and one `manifests/<component>` image per component                                                                                        |
| 5    | sso-secrets (only with `sso`) | The dex connector containers, filled out of band with `gcloud secrets versions add`                                                                                                   |
| 6    | the cluster                   | The apply this page describes                                                                                                                                                         |
| 7    | application roots (optional)  | `modules/application` against the cluster's `application_target` output                                                                                                               |

The cluster can't bootstrap until steps 3 and 4 have populated the registry: the operator and instance charts and the
flux controller images all come from it. [Bootstrap a platform](../getting-started/bootstrap.md) walks through each
step.

## The sequence

```mermaid
sequenceDiagram
    autonumber
    participant TF as terraform
    participant GCP as Google Cloud
    participant GKE as GKE API
    participant Flux as flux
    TF->>GCP: node service account and its project roles
    TF->>GKE: google_container_cluster (Dataplane V2, Workload Identity)
    Note over GKE: a transient default pool runs<br/>as the node SA, then is removed
    TF->>GKE: system node pool (role=system) and node_pools
    TF->>GCP: workload grants, registry readers, kyverno KMS grants
    Note over GCP: the #lt;project#gt;.svc.id.goog pool<br/>now exists, so IAM accepts its principals
    TF->>Flux: flux-operator → cluster-inputs → flux → application seeds
    Flux-->>GKE: platform entrypoint reconciles, components deploy
```

1. **The node service account**, `<name>-nodes`, with its logging and monitoring roles. Every pool runs as it, never as
   the default compute service account.
2. **The cluster**, with Dataplane V2, Workload Identity, private nodes and node auto-provisioning. GKE always creates a
   default pool at birth; the module removes it (`remove_default_node_pool = true`), but it still has to boot.
3. **The system node pool**, labelled `role=system`, and any `node_pools`. Both go through
   [`modules/node-pool`](../modules/node-pool.md).
4. **The IAM grants that name Workload Identity principals**: the platform's own grants and `workload_grants`, the
   central-registry reader bindings, and kyverno's key grants in KMS mode. Each waits for the cluster.
5. **The flux bootstrap chain**, which waits for the system pool and the grants: `flux-operator`, `cluster-inputs` (the
   `cluster-vars` and `<key>-vars` ConfigMaps, the `cosign-pub` Secret in KMS mode and the pre-created namespaces), the
   `flux` release of the `flux-instance` chart, then one `application-<key>` seed per application.

## Why the grants wait for the cluster

A direct Workload Identity grant names a principal in the project's pool,
`principal://iam.googleapis.com/projects/<number>/locations/global/workloadIdentityPools/<project>.svc.id.goog/…`. That
pool is implicit. It only exists once the project's first Workload Identity cluster does, and IAM rejects a member from
a pool that doesn't exist.

The member strings are built from plan-time inputs, so Terraform sees no dependency on its own. Every grant of that
shape therefore carries an explicit `depends_on` on the cluster. That's also why these grants happen here, after the
cluster exists, rather than centrally when the project is created.

## Why the default pool needs a service account

`remove_default_node_pool` deletes GKE's default pool once the cluster is up, but GKE still creates it first. Without an
explicit service account, that pool asks for the project's default compute service account. Projects from cloud-accounts
have it disabled, so cluster creation would fail with `Service account ... is disabled`. The cluster's `node_config`
sets the node service account for that one transient pool. The real pools carry their own.

## Why the operator waits for the system pool

The flux-operator release runs with `wait = true`, and the operator is pinned to `nodeSelector role=system`. It can't
become ready until the system pool has nodes. The flux controllers are pinned the same way, through a kustomize patch on
the generated Deployments. `cluster-inputs` installs before the `flux` release, so `cluster-vars` exists for the
platform's first substitution. Each application seed waits for both, because its `ResourceSet` depends on
`FluxInstance/flux`.

## Registry reads before the first reconcile

The node service account pulls images, the flux controllers pull the sync artifact and charts, and kyverno fetches
signatures. All of them need `roles/artifactregistry.reader` before flux's first reconcile:

- **A co-located registry**, in the cluster's own project, is granted in-project.
- **A central registry**, in another project, is granted on that project through `registry_readers`. The applying
  identity needs a `projectIamAdmin` there that's conditioned to admit only `roles/artifactregistry.reader`.
  cloud-accounts grants that delegation to the org's service accounts.

The flux bootstrap waits for the workload grants and the central-registry bindings. The `registry_reader_members` output
lists the same identities, for an artifact store's `reader_members` where the delegation isn't in place.

The helm provider that installs the bootstrap charts also reads the registry, as the applying identity.
[`examples/complete`](../getting-started/examples.md) configures it with an `oauth2accesstoken` registry login.

## Steps that need a second apply

- **`sso.kubectl`.** The same apply creates the workforce pool and its OIDC provider, which trusts
  `https://dex.<PLATFORM_DOMAIN>`. Creating the provider isn't expected to contact the issuer. If Google ever rejects it
  because dex isn't serving yet, apply again once it is. Sign-in only works once dex is up. See
  [kubectl through dex](kubectl.md).
- **A new manifest publisher.** In the artifact store, a `github.manifest_publishers` entry can be declared before its
  repository exists on GitHub, with `repository_id` left null. Its trust only matches once you set the id and apply the
  store again. See [Registry & signing](supply-chain.md#who-can-push).

The Gateway API needs no second step. The cluster enables GKE's Gateway controller when it's created
(`gateway_api_config`).
