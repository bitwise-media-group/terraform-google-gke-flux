# Architecture

The cluster module draws a hard line between what Terraform owns and what flux owns. **Terraform owns Google Cloud**:
the cluster, its node pools, the IAM grants, the Gateway address and the bootstrap. **Flux owns Kubernetes**: every
chart and every custom resource after the first apply. The one place the two meet is a single ConfigMap of cluster
facts, `cluster-vars`.

A third owner sits upstream of both. **cloud-accounts**, a separate repository, creates the project, the shared-VPC
subnet and its secondary ranges, Cloud NAT, the delegated Cloud DNS zone, the `ingress` global static IP and the org's
GitHub Workload Identity Federation pool. This module only references them.

## The layers

```mermaid
flowchart TB
    subgraph up["cloud-accounts (upstream)"]
        vpc["project · shared-VPC subnet<br/>Cloud NAT"]
        zone["Cloud DNS zone<br/>ingress global address"]
        wif["org WIF pool<br/>for GitHub Actions"]
    end
    subgraph tf["terraform (this repo)"]
        gke["google_container_cluster<br/>Dataplane V2 · Workload Identity"]
        sa["node service account"]
        sys["system node pool<br/>modules/node-pool"]
        iam["direct WIF grants · registry readers"]
        boot["flux-operator module<br/>operator · cluster-inputs · instance · seeds"]
    end
    subgraph flux["flux (platform + applications)"]
        entry["manifests/platform<br/>entrypoint ResourceSet"]
        core["core tier<br/>flux · kyverno · cert-manager · gateway · …"]
        elect["electable tier<br/>flux-web · arc · dex · …"]
        apps["applications<br/>manifests/&lt;app&gt;"]
    end
    vpc --> gke
    sa --> gke --> sys --> boot
    gke --> iam --> boot
    zone -. "looked up by name" .-> boot
    boot -->|"FluxInstance sync"| entry
    boot -->|"seed per application"| apps
    entry --> core
    entry --> elect
    boot -. "cluster-vars ConfigMap" .-> entry
    boot -. "cluster-vars + &lt;key&gt;-vars" .-> apps
```

The artifact store and its publishers sit beside this picture. [artifact-store](../modules/artifact-store.md) binds the
publishing repositories to the org's WIF pool, and the clusters read what they publish. See
[Registry & signing](supply-chain.md).

## Design decisions

### GKE Standard, VPC-native on a shared VPC

The cluster is GKE Standard, regional or zonal depending on `location`. It runs VPC-native on a subnet of the shared
VPC, with pods and services on that subnet's secondary ranges. Nodes are private and reach the internet through Cloud
NAT. Every piece of that network is created by cloud-accounts, and `network` only names it. See
[Networking](networking.md).

### Dataplane V2, never a self-installed CNI

`datapath_provider = "ADVANCED_DATAPATH"` turns on Dataplane V2, GKE's built-in Cilium. It enforces NetworkPolicy
without Calico, and GKE runs and upgrades it. Terraform installs no CNI, so there's nothing to hand over to flux and no
chicken-and-egg problem at bootstrap.

GKE also manages what EKS leaves to add-ons: cluster DNS, metrics, the CSI drivers and the metadata server. There's no
add-on surface in this module.

### Node auto-provisioning for workload capacity

Node auto-provisioning creates and removes workload node pools on demand, within the ceilings in
`node_auto_provisioning`. A small always-on **system node pool** (`role=system`) carries the platform controllers. Every
static pool, the system pool included, goes through [`modules/node-pool`](../modules/node-pool.md). See
[Capacity](capacity.md).

### One entrypoint, two tiers

The `FluxInstance` syncs one small image, `oci://<registry>/manifests/platform`. Its `ResourceSet` ranges over
`PLATFORM_COMPONENTS` and emits an `OCIRepository` and a `Kustomization` per component.

- The **core tier** always deploys: flux, kyverno, kyverno-policies, cert-manager, cert-manager-issuers, external-dns,
  gateway, rbac, secret-sync and otel-collector.
- The **electable tier** is opt-in through `platform_components`: `flux-web` (the default), `arc`,
  `kube-prometheus-stack` and `auth-proxy`. `dex` deploys when `sso.enabled` is true. Electing nothing publishes the
  reserved name `none`.

Every component is its own image, so you can soak one or roll it back on its own. Extra cluster vars, such as a
component's `*_SEMVER` range pin, go in through `flux.cluster_vars`. See [The flux contract](contract.md).

### Applications are their own images

`applications` seeds each one with a bootstrap-only `ResourceSetInputProvider` + `ResourceSet`. The image ships the same
two objects and takes them over on its first reconcile. Releasing an application never needs a `terraform apply`, and
removing its key uninstalls it. See [Applications](applications.md).

### Terraform deploys no chart that flux doesn't go on to manage

The only helm releases Terraform installs are the contract and bootstrap hand-overs. Each hand-over is applied once,
then ignored (`ignore_changes`) and adopted by flux:

| Release             | Why Terraform installs it                                                                            | Adopted by                    |
| ------------------- | ---------------------------------------------------------------------------------------------------- | ----------------------------- |
| `flux-operator`     | Something has to install flux.                                                                       | the platform's flux component |
| `flux`              | The `flux-instance` chart, which renders the `FluxInstance` and its sync.                            | the platform's flux component |
| `application-<key>` | Something has to point flux at each application.                                                     | the application's own image   |
| `cluster-inputs`    | The contract itself: `cluster-vars`, `<key>-vars` and the namespaces. It stays Terraform-reconciled. | (not adopted)                 |

After adoption, the flux component follows the newest mirrored charts. A flux upgrade ships by publishing to the
registry, never by a `terraform apply`.

### One Artifact Registry repository

Artifact Registry allows arbitrary slash-separated paths beneath one docker repository. Everything lives in a single
repository, `platform` by default: charts under `charts/<name>`, mirrored images under `images/<original-path>`, and
manifest images under `manifests/<name>`. Nothing is created at push time, and there's no pull-through cache or
replication. See [Registry & signing](supply-chain.md).

### Cosign everywhere

Every chart, image and manifest image is cosign-signed. **Keyless** is the default: GitHub Actions OIDC identities,
verified by certificate subject. **Cloud KMS** is the alternative. Flux verifies the platform entrypoint, every
component and every application, and Kyverno verifies images at admission. See
[Registry & signing](supply-chain.md#signing-and-verification).

### Direct Workload Identity Federation for every workload

In-cluster workloads get IAM roles as federated principals, `principal://…/ns/<namespace>/sa/<service-account>`. There
are no Google service accounts to impersonate and no `iam.gke.io/gcp-service-account` annotations. dex is the one
exception: its Google connector impersonates a directory-reader service account. Secret Manager access is granted on
each secret, by whoever creates it. See [Identity & secrets](identity.md).

### DNS and TLS survive cluster recreation

The delegated Cloud DNS zone lives in cloud-accounts, and the Gateway's global static IP lives outside the cluster's
lifecycle. You can destroy and recreate a cluster, and it serves the same domain with no manual steps. See
[Networking](networking.md#why-dns-and-tls-survive-recreation).

## Where each concern lives

| File                      | Concern                                                                                         |
| ------------------------- | ----------------------------------------------------------------------------------------------- |
| `main.tf`                 | The node service account, the cluster, node auto-provisioning, the system pool and `node_pools` |
| `gateway.tf`              | The Gateway's global static IP (reserved or referenced)                                         |
| `dns.tf`                  | Looking up the delegated Cloud DNS zone and deriving `PLATFORM_DOMAIN`                          |
| `iam.tf`                  | Workload grants: platform pairs, `workload_grants`, kyverno's KMS grants, registry readers      |
| `sso.tf`                  | Platform dex clients, generated client secrets, `flux-web` auth config, the dex SA binding      |
| `kubectl.tf`              | The workforce pool and provider for kubectl through dex                                         |
| `flux.tf`                 | The `cluster-vars` contract, the signing key's public half and the `flux-operator` module call  |
| `modules/flux-operator`   | The bootstrap helm releases and the flux controllers' registry grants                           |
| `modules/application`     | One application published from its own root; owns the shared application seed chart             |
| `modules/node-pool`       | One GKE node pool, for the cluster or an application root                                       |
| `modules/artifact-store`  | The `platform` repository, its cleanup policies and the GitHub publishers                       |
| `modules/kms-signing-key` | An asymmetric Cloud KMS key for cosign, when signing isn't keyless                              |
| `modules/sso-secrets`     | The out-of-band dex connector containers, in a durable root                                     |
