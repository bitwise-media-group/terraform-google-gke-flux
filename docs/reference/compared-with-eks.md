# Compared with EKS

This module is the GKE sibling of [terraform-aws-eks-flux]. Both take a prepared cloud account or project to a
flux-managed cluster that syncs the same platform, and both publish the same contract to it. This page is for readers
who know the AWS module: what maps to what, what the two share, and what was deliberately not ported.

## What maps to what

Most differences come from GKE managing what EKS leaves to you. GKE runs the dataplane, the workload autoscaler, DNS,
metrics, CSI and the metadata server itself, so this module has no CNI release, no Karpenter surface and no add-on
input.

| Concern              | terraform-aws-eks-flux                                        | terraform-google-gke-flux (this module)                                                       |
| -------------------- | ------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Cluster              | EKS                                                           | GKE Standard, regional or zonal by `location`                                                 |
| Network              | A VPC with node and public subnets, created upstream          | A shared-VPC subnet with GKE secondary ranges, created by cloud-accounts                      |
| Egress               | NAT or VPC endpoints                                          | Cloud NAT on the shared VPC                                                                   |
| Node firewalling     | Node and cluster security groups                              | The shared VPC's firewall rules, owned by cloud-accounts                                      |
| CNI                  | Cilium in ENI mode, a bootstrap helm release                  | Dataplane V2 (GKE's built-in Cilium)                                                          |
| Workload capacity    | Karpenter (`karpenter`, `KARPENTER_*` cluster vars)           | Node auto-provisioning (`node_auto_provisioning`)                                             |
| Platform capacity    | `system_node_group`                                           | `system_node_pool`                                                                            |
| Dedicated capacity   | `node_groups` and `modules/node-group`                        | `node_pools` and `modules/node-pool`                                                          |
| Node images          | Custom AMIs and launch templates                              | `image_type`                                                                                  |
| Managed add-ons      | `addons`                                                      | None; GKE manages them                                                                        |
| Workload identity    | EKS Pod Identity, with IRSA for podless secret-sync readers   | Direct Workload Identity Federation principals; dex alone uses a service account              |
| Application grants   | `workload_grants` entries carry an IAM policy document        | `workload_grants` entries carry a list of roles                                               |
| Secret reads         | `workload_identity.secret_readers`                            | Granted on each secret by whoever creates it                                                  |
| Secret store         | Secrets Manager                                               | Secret Manager, synced by GKE's Integrated Secret Synchronization (`secret_sync`)             |
| Registry             | An ECR prefix with a create-on-push repository template       | One Artifact Registry docker repository, `platform`                                           |
| Registry regions     | ECR replication to `replica_regions`                          | One location, no replication                                                                  |
| Push scoping         | Per-path IAM for each publisher                               | Declarative `paths`; consumers' signature checks enforce ownership                            |
| Tag immutability     | Registry-enforced                                             | The publishers' contract; cleanup policies age old builds out                                 |
| Registry reads       | The whole organization, by `aws:PrincipalOrgID`               | `reader_members` on the repository, or the cluster's own reader grants                        |
| `platform_registry`  | A `{ url }` object from the store's `platform_registries`     | A string, `<location>-docker.pkg.dev/<project>/<repository>`                                  |
| GitHub trust         | A GitHub Actions OIDC provider (the store can create one)     | The organization's Workload Identity Federation pool, from cloud-accounts (`wif`)             |
| Publisher identities | IAM roles (`AWS_*_ROLE` Actions variables)                    | Service accounts (`GOOGLE_*_SA` Actions variables)                                            |
| KMS signing          | AWS KMS (`kms_key_arn`, `awskms:///`)                         | Cloud KMS (`kms_key_name`, `gcpkms://`)                                                       |
| DNS                  | A Route53 hosted zone                                         | A Cloud DNS managed zone (`dns.zone_name`)                                                    |
| Gateway              | Cilium's Gateway behind an NLB on reserved Elastic IPs        | GKE's Gateway controller, a global external Application Load Balancer on one global static IP |
| Human RBAC           | EKS access entries                                            | Google Groups for RBAC (`gke-security-groups@<domain>`) or workforce principal sets           |
| kubectl SSO          | An EKS OIDC identity provider config, in a second apply       | A Workforce Identity Federation pool trusting dex, in the same apply                          |
| Telemetry            | CloudWatch and X-Ray, plus optional Amazon Managed Prometheus | Cloud Monitoring, Logging and Trace (`OTEL_PROJECT`), or Managed OpenTelemetry                |
| Version policy       | `kubernetes_version` and `upgrade_policy`                     | `release_channel`, with `kubernetes_version` as a minimum                                     |
| Deletion protection  | None in EKS                                                   | `deletion_protection`, off by default                                                         |
| Resource metadata    | `tags` on every resource                                      | `labels` on the cluster                                                                       |
| Platform tree        | `flux.sync.path = "aws"`                                      | `flux.sync.path = "google"`                                                                   |

## The shared contract

The two modules publish one contract, so the same platform and the same applications run on either cloud.

**The same cluster-vars keys.** These keys have the same names and meaning on both clouds:

- `CLUSTER_NAME`, `PLATFORM_REGISTRY` and `CONTAINER_REGISTRY`
- `SIGNED_IDENTITY_ISSUER`, `SIGNED_IDENTITY_CHARTS`, `SIGNED_IDENTITY_IMAGES` and `SIGNED_IDENTITY_MANIFESTS`
- `SIGNED_IDENTITY_KMS_KEY` and `COSIGN_PUBLIC_KEY`
- `FLUX_SYNC_CHANNEL`, `FLUX_SYNC_URL`, `FLUX_SYNC_SEMVER`, `FLUX_SYNC_SEMVER_FILTER` and `PLATFORM_TREE`
- `PLATFORM_COMPONENTS`
- `DNS_ZONE_NAME`, `DNS_DOMAIN`, `PLATFORM_DOMAIN`, `ACME_EMAIL` and `GATEWAY_IP`
- `SECRET_PREFIX`, `DEX_CONNECTORS` and `DEX_CLIENTS`
- `RBAC_GROUP_VIEWERS`, `RBAC_GROUP_DEVELOPERS`, `RBAC_GROUP_DEVOPS` and `RBAC_GROUP_ADMINS`

GKE adds `GCP_PROJECT`, `GCP_PROJECT_NUMBER`, `GCP_REGION`, `GATEWAY_ADDRESS_NAME`, `OTEL_PROJECT` and
`DEX_DIRECTORY_SA`. The AWS-only keys don't exist here. Each cluster syncs its own cloud's tree of the manifests, so no
cloud selector is published. `OCI_PROVIDER` and `ARTIFACT_TAG_PROVIDER` aren't published either: the google tree
defaults them to `gcp` and `GARArtifactTag`. See [The flux contract](../concepts/contract.md).

**The same reserved application names.** An application key can't reuse a platform Kustomization or component name. The
list is identical on both clouds, so an application name is portable:

`flux-system`, `flux`, `cilium`, `kyverno`, `kyverno-policies`, `cert-manager`, `cert-manager-issuers`, `external-dns`,
`gateway`, `gateway-api-crds`, `aws-load-balancer-controller`, `rbac`, `secret-sync`, `dex`, `flux-web`, `arc`,
`platform`, `cluster-inputs`, `karpenter`, `kube-prometheus-stack`, `auth-proxy`.

It includes names that only exist on AWS, such as `cilium` and `karpenter`, for that reason.

**The same inputs where the meaning is shared.**

- `applications` takes the same entry shape (`url`, `semver`, `path`, `depends_on`, `verify`, `pull_secret`, …) and
  creates the same seed objects. `application_vars` and `flux.namespaces` work the same way.
- `platform_components` elects from the same tier: `flux-web`, `arc`, `kube-prometheus-stack` and `auth-proxy`, with dex
  riding `sso.enabled`.
- `signed_identity` takes the same keyless subjects. The signer is GitHub, not the cloud, so one set of values serves
  clusters on both.
- `flux.sync.ref` follows the same `edge` and `stable` channels of immutable builds.
- `modules/application` publishes an application from a root of its own, against the cluster root's `application_target`
  output.

## Not ported from terraform-aws-eks-flux

The AWS sibling has moved ahead in places that don't apply here, deliberately:

- **Internal gateway subnets.** GKE has no private Gateway equivalent to the internal load-balancer subnets EKS needs.
- **Custom AMIs** for node groups and Karpenter. GKE node images are picked by `image_type` (`system_node_pool`,
  `node_pools`, `modules/node-pool`), and there's no bootstrap user data to render.
- **The node security-group rules.** EKS node and cluster security-group rules have no counterpart in this module. GKE
  nodes take the shared VPC's firewall rules, owned by cloud-accounts.
- **Registry-enforced tag immutability.** The channels are immutable builds here too, but Artifact Registry's
  `immutable_tags` would stop cleanup policies ever deleting a tagged build. Immutability is the publishers' contract,
  and the store ages builds out instead. Its retention is coarser than ECR's lifecycle rules: Artifact Registry matches
  tags by prefix only and counts versions per package, so one `build_retention_count` covers every build of a package.
- **Artifact-store replication.** Deferred, not rejected: multi-region replication needs a design of its own.

[terraform-aws-eks-flux]: https://oss.bitwisemedia.uk/terraform-aws-eks-flux/
