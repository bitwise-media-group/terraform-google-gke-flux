# Caveats

Behaviour that surprises people, and the constraints behind it.

## Applications

### Application seeds are bootstrap-only

After the first apply, the application's image owns `<key>-manifests`. Changing an `applications` entry in Terraform
does nothing until you remove the key and add it back. See [Applications](../concepts/applications.md).

This is the cluster root's `applications`. [`modules/application`](../modules/application.md) keeps its seed under
Terraform on every apply instead, and its images must not ship a `flux/` copy of the seed objects.

### A semver range that matches no tag prunes the application

An empty input set empties the `ResourceSet`, which garbage-collects the `Kustomization`, which prunes what it applied.
Keep ranges bounded, for example `<1.0.0 >=0.1.0`.

### Application modules must not consume cluster outputs

The root wires application outputs into the cluster module, so the reverse would be a cycle. An application module takes
static root inputs only, such as `project`, `platform_registry` and `secret_prefix`. A root of its own can read the
cluster's `application_target` output instead, through `modules/application`.

### An Artifact Registry image must live under `platform_registry`

The flux controllers hold read rights on that repository alone, and list its tags through the Artifact Registry API with
the same identity. An image on any other registry is listed and pulled generically. `pull_secret` names a
`kubernetes.io/dockerconfigjson` Secret in `flux-system` for those, and is rejected for the platform registry.

### Keyed verification needs KMS mode

`verify.keyed` reads the `cosign-pub` Secret, which only exists when `signed_identity.kms_key_name` is set. A keyless
application on a KMS-mode cluster must set `verify.issuer` itself, because there's no keyless issuer to default to.

### An application lives in one root

Publish an application from the cluster root or from its own root, never both. The helm release names collide loudly.
The IAM members don't: an IAM member binding is shared, so if two roots declare the same (member, role) pair, destroying
either one removes it for both.

## Capacity

### Arm nodes carry a GKE taint of their own

GKE taints every Arm node `kubernetes.io/arch=arm64:NoSchedule`, whatever the pool declares. Arm64 workloads must
tolerate it alongside the pool's own taints. It doesn't appear in `modules/node-pool`'s `taints` input or output.

### Pin a dedicated pool by name

Select `cloud.google.com/gke-nodepool: <name>` as well as tolerating the pool's taints. If a workload selects only on
labels and taints, node auto-provisioning can satisfy a pending pod by minting a look-alike pool when the dedicated one
is at `max_size`. Pinning the pool name leaves it nothing to match.

### The system pool is sized per zone

`system_node_pool.min_size` and `max_size` count nodes in each zone of a regional pool. The default `min_size = 1`
therefore runs one system node in every zone. `node_pools` entries and `modules/node-pool` count cluster-wide totals
instead, unless `size_per_zone` is set, so `min_size = 0` scales to zero whatever the zone count. `initial_size` is per
zone either way, and only applies when the pool is created.

### Renaming a pool replaces it

The pool name is fixed rather than a generated prefix, because GKE caps pool names at 40 characters. There's no
`create_before_destroy` either: it would propagate onto the cluster and break a cluster replacement. A changed name is
destroy-then-create.

## Networking

### Nodes are private

Nodes have no public IPs. Egress for Sigstore, ACME and GitHub goes through Cloud NAT on the shared VPC, which this
module doesn't create.

### The control-plane endpoint is public by default

`private_endpoint` is off, so Terraform and helm can bootstrap from CI or a workstation without a VPN path into the
shared VPC. An empty `master_authorized_networks` leaves the endpoint open. Constrain it as soon as you have a stable
egress CIDR, and keep the CIDR Terraform runs from in the list.

### There's no internal Gateway

GKE has no private Gateway equivalent to the internal load-balancer subnets EKS needs. The platform Gateway is a global
external Application Load Balancer (`gke-l7-global-external-managed`).

### Firewall rules belong to the shared VPC

The module creates no firewall rules. GKE nodes take the shared VPC's rules, which cloud-accounts owns.

### A Gateway address reserved here goes with the root

By default, `gateway.reserve_static_ip` reserves a `<name>-gateway` global address in the cluster root, so destroying
the root releases it. To serve the same address after a destroy and recreate, reserve it upstream and reference it with
`reserve_static_ip = false` and `address_name`. [`examples/complete`](../getting-started/examples.md#complete) does that
with cloud-accounts' `ingress` address.

## Bootstrap and operations

### The helm provider authenticates with your access token

The examples give the helm provider the cluster endpoint, its CA and `data.google_client_config.default.access_token`,
the access token of whoever runs Terraform. There's no exec plugin and no kubeconfig, and the module uses no
`kubernetes` provider.

The cluster bootstrap pulls the flux-operator and flux-instance charts as `oci://` from the platform registry, so the
cluster examples also log helm into the Artifact Registry host with the username `oauth2accesstoken` and the same token.
[`examples/application`](../getting-started/examples.md#application) needs no registry login, because both of
`modules/application`'s charts are local.

Whatever runs Terraform must be able to reach the control-plane endpoint. See
[The control-plane endpoint is public by default](#the-control-plane-endpoint-is-public-by-default).

### Flux upgrades don't go through Terraform

The flux-operator and flux-instance releases are bootstrap-only (`ignore_changes`). The platform's flux component adopts
them and follows the newest mirrored charts. Publish new charts to the registry to upgrade flux.

### Deletion protection is off by default

`deletion_protection` defaults to `false`, because the environment is disposable by design. Turn it on for production
clusters.

### Moving between a region and a zone replaces the cluster

`location` is immutable. The GKE free tier covers the management fee of one zonal (or Autopilot) cluster per billing
account. Regional clusters always pay it.

### Some features need a minimum GKE version

`secret_sync`, on by default, needs GKE 1.33 or later. `managed_opentelemetry` is a Preview feature that needs GKE
1.34.1-gke.2178000 or later. It writes only to the cluster's own project and can't target `observability.project`.

### kubectl through dex may need a second apply

`sso.kubectl` creates the workforce pool and provider in the same apply as the cluster, before dex is serving. Creating
the provider isn't expected to contact the issuer. If Google ever rejects it because dex isn't up yet, apply again once
`https://dex.<PLATFORM_DOMAIN>` serves.

### An empty component election publishes `none`

`platform_components = []` publishes `PLATFORM_COMPONENTS` as `none`, a name that matches no component. An empty string
would trigger the manifests' elect-everything default.

## Identity and secrets

### The Google Groups RBAC group name is fixed

With `rbac.enabled`, the cluster authenticator trusts `gke-security-groups@<domain>`. GKE requires that exact name. The
group and the member groups nested under it are managed out of band in Workspace, never by this module.

A Google Group email in `rbac.groups` needs `rbac.enabled`, or the cluster ignores the subject. A workforce
`principalSet` needs no toggle.

### There's no `secret_readers` input

Secret Manager reads are granted on the secret itself. Whoever creates a container grants its sync service account
`roles/secretmanager.secretAccessor` on it. The cluster module grants no secret reads for applications.

### Some grants need IAM rights outside the cluster project

The applying identity needs more than the cluster project's IAM rights when you use these:

| Input                                             | What the applying identity needs                                                               |
| ------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| A central `platform_registry`                     | `projectIamAdmin` on the registry project, conditioned to grant only `artifactregistry.reader` |
| `sso.kubectl`                                     | `roles/iam.workforcePoolAdmin` on the organization                                             |
| `sso.directory_sa`                                | get/setIamPolicy on that service account                                                       |
| `signed_identity.kms_key_name` in another project | setIamPolicy on the key                                                                        |

cloud-accounts grants the registry and directory-reader delegations.

### Generated client secrets are deleted immediately

The platform's dex client secrets are written through write-only Secret Manager versions, so they never reach state or
plan. Deletion is immediate, with no delayed-destroy cooldown, so a destroyed cluster's containers can be recreated at
once.

Rotate a client by bumping `sso.clients["<id>"].version`. Every consumer of the pair rewrites in the same apply. Then
restart dex, which reads client secrets from its environment at startup. Changing `sso.kubectl.pool_id` or `provider_id`
replaces the provider alone with a fresh value, so bump the client's version in the same apply.

### Connector credentials live in a durable root

An upstream OAuth client outlives any one cluster, so [`sso-secrets`](../modules/sso-secrets.md) belongs in a durable
root. Its versions are added out of band and survive cluster recreation. Replication is immutable on a container:
changing `replica_locations` replaces every container and discards its versions. Decide before you add the first ones.

## Supply chain

### Artifact Registry can't scope pushes by path

Artifact Registry authorizes a docker push against the whole repository, and its IAM Conditions can't match package
paths. Every publisher holds `roles/artifactregistry.writer` on the repository, and `paths` is declarative only.

Path ownership rests on the consumer's signature check. `signed_identity_subjects.manifests` admits the release workflow
of every repo `github.manifest_signers` matches, which is every org repo by default. To hold the platform to its own
repo, pin `manifest_publishers["<platform repo>"].subject` instead.

### Tags are immutable by contract, not by the registry

Artifact Registry's `immutable_tags` would stop cleanup policies deleting any tagged build, so old builds could never
age out. The publish workflows refuse to overwrite a tag instead, and the store's cleanup policies keep every `v*`
release and expire old builds. Mirrored charts and images are never aged out.

### Set each publisher's `repository_id`

GitHub embeds the numeric repo id in the OIDC subjects of repos created after 2026-07-15. Until a publisher's
`repository_id` is set, its trust uses the name-only subject, which those repos never present. Impersonation fails with
a 403 until you set the id and apply again.

### There's no registry replication

The store is one repository in one location, and every cluster reads it. Multi-region replication is deferred, not
rejected; it needs a design of its own.

### A signing key outlives everything it signed

Cloud KMS can't rotate asymmetric keys, so [`kms-signing-key`](../modules/kms-signing-key.md) has no automatic rotation.
Rotating a signing key is an identity change: a new key, re-signed artifacts and re-pointed verifiers.
`destroy_scheduled_days` defaults to the Cloud KMS maximum, because destroying the key breaks verification of everything
it ever signed. The key ring is permanent either way.
