# Overview

terraform-google-gke-flux is a set of Terraform modules that take a prepared Google Cloud project to a running,
GitOps-managed GKE cluster in one `terraform apply`. The root module creates the cluster and hands it to
[flux-operator]. From then on the cluster syncs a cosign-signed **platform** from Artifact Registry, plus any
**applications** you seed. The module itself knows nothing about any particular application.

It's the GKE sibling of [terraform-aws-eks-flux] and shares its cloud-neutral contract. If you know the AWS module,
start with [Compared with EKS](../reference/compared-with-eks.md).

## What you get

- **A GKE Standard cluster on Dataplane V2.** Regional or zonal, VPC-native on a shared-VPC subnet, with private nodes
  behind Cloud NAT. Dataplane V2 is GKE's built-in Cilium, so there is no CNI to install.
- **Node auto-provisioning for workload capacity**, next to a small always-on _system_ node pool (`role=system`) for the
  platform controllers. A dedicated pool is one [`modules/node-pool`](../modules/node-pool.md) call.
- **A flux bootstrap.** Terraform installs flux-operator and one `FluxInstance`, which syncs the platform entrypoint
  image. It also seeds each application image.
- **A supply chain to feed it.** One Artifact Registry docker repository that publishers push to, and cosign
  verification everywhere (keyless by default, or Cloud KMS).
- **Direct Workload Identity Federation.** In-cluster workloads get IAM roles as federated principals. There are no
  Google service accounts and no annotations, with dex as the one exception.
- **Generic inputs for applications.** An application's own Terraform module emits workload grants, namespaces and
  substitution vars. Your root passes those into the cluster module's generic inputs.

## The repos in a deployment

A running platform spans four kinds of repository. This one supplies the infrastructure. The others publish what it
runs.

| Repo                                              | Role                                                                                      |
| ------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **terraform-google-gke-flux** (this one)          | The cluster, the artifact store and the flux bootstrap.                                   |
| [flux-containers]                                 | Vendors, scans, mirrors and signs charts and images into the artifact store.              |
| [flux-manifests] (the platform)                   | The platform entrypoint, plus one manifest image per component every cluster syncs.       |
| An application repo (e.g. [patchy-app-manifests]) | The application's manifest image and its out-of-cluster Terraform (grants, secrets, IAM). |

The project, the shared VPC, the DNS zone and the GitHub trust anchor come from an upstream foundation root. These docs
call it cloud-accounts, as the README does.

```mermaid
flowchart LR
    fc["flux-containers<br/>charts + images"] -->|push, sign| store
    fm["flux-manifests<br/>platform + components"] -->|push, sign| store
    app["application repo<br/>manifests/&lt;app&gt;"] -->|push, sign| store
    subgraph registry["registry project"]
        store[("artifact-store<br/>platform repository")]
    end
    subgraph cluster_proj["cluster project"]
        gke["GKE cluster<br/>Dataplane V2 · NAP · Flux"]
    end
    store -->|Workload Identity read| gke
```

The registry can live in the cluster's own project or in a central one. Either way, every cluster reads the same single
repository.

## The modules

| Module                                           | Where it's applied                         | What it does                                                                   |
| ------------------------------------------------ | ------------------------------------------ | ------------------------------------------------------------------------------ |
| [cluster (root)](../modules/cluster.md)          | Each cluster project, in a disposable root | The GKE cluster, node pools, IAM grants, SSO wiring and the flux bootstrap.    |
| [artifact-store](../modules/artifact-store.md)   | The registry project, once                 | The `platform` docker repository, its cleanup policies and the publishers.     |
| [kms-signing-key](../modules/kms-signing-key.md) | A durable root (only in KMS signing mode)  | An asymmetric Cloud KMS key for cosign.                                        |
| [sso-secrets](../modules/sso-secrets.md)         | A durable root (only when SSO is enabled)  | The Secret Manager containers for the dex connector's credentials.             |
| [application](../modules/application.md)         | An application's own root (optional)       | One application seeded onto an existing cluster, with its vars and grants.     |
| [flux-operator](../modules/flux-operator.md)     | Internal, called by the root module        | The flux bootstrap chain of helm releases.                                     |
| [node-pool](../modules/node-pool.md)             | Called by the root, or by an application   | One GKE node pool: the system pool, a cluster-owned extra or an application's. |

## Prerequisites

The module deliberately owns nothing that must outlive a cluster. Create these upstream, outside this repo:

- **A shared-VPC service project**, attached to a host project whose subnet carries the GKE secondary ranges for pods
  and services. GKE nodes take the shared VPC's firewall rules, so those belong upstream too.
- **Cloud NAT on the shared VPC.** Nodes are private and need egress for Sigstore, ACME and GitHub.
- **The service APIs**: `dns`, `artifactregistry` and `cloudtrace`, plus `iam` and `sts` for workforce identity.
- **A delegated Cloud DNS zone**, if the cluster serves a domain. Add its NS records at the parent once.
- **A global static IP for the Gateway**, if its address must survive cluster recreation. Otherwise the module reserves
  one itself.
- **The organization's GitHub Workload Identity Federation pool and provider.** The artifact-store module binds its
  publishers to them and never creates them.
- **An organization ID**, if you use [kubectl through dex](../concepts/kubectl.md). The workforce pool lives under the
  organization, not the project.

On the machine that runs Terraform:

- Terraform `>= 1.11`, `< 2.0`.
- **Google credentials** (Application Default Credentials) for the google provider. The helm provider reuses that
  identity's access token, with no exec plugin or kubeconfig. See
  [Caveats](../reference/caveats.md#the-helm-provider-authenticates-with-your-access-token).
- **A network path to the control-plane endpoint.** It's public by default, narrowed by `master_authorized_networks`.

## Next steps

- [Bootstrap a platform](bootstrap.md) walks through the end-to-end order, from the store to the first cluster.
- [Examples](examples.md) shows each runnable root configuration in `examples/`.
- [Architecture](../concepts/architecture.md) explains the design decisions behind it.

[flux-operator]: https://github.com/controlplaneio-fluxcd/flux-operator
[terraform-aws-eks-flux]: https://oss.bitwisemedia.uk/terraform-aws-eks-flux/
[flux-containers]: https://github.com/bitwise-media-group/flux-containers
[flux-manifests]: https://github.com/bitwise-media-group/flux-manifests
[patchy-app-manifests]: https://github.com/bitwise-media-group/patchy-app-manifests
