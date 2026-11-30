# Identity & secrets

Every in-cluster workload that talks to Google Cloud is granted IAM roles directly, as a federated principal bound to
one namespace and service account. The module makes those grants. The manifests only need to use the agreed service
account names.

## Direct Workload Identity Federation

Workloads bind through **direct Workload Identity Federation**: no Google service accounts to impersonate, no
`iam.gke.io/gcp-service-account` annotations and no key material. The IAM member for a workload is its Kubernetes
service account as a principal of the cluster's Workload Identity pool, `<project>.svc.id.goog`, in the project numbered
`<number>`:

```text
principal://iam.googleapis.com/projects/<number>/locations/global/workloadIdentityPools/<pool>/subject/ns/<ns>/sa/<ksa>
```

The pool only exists once the project's first Workload Identity cluster does, and IAM rejects members of a pool that
doesn't exist yet. So every grant waits for the cluster. The pool is exported as the `workload_identity_pool` output.

### Platform grants

`workload_identity` holds the platform's namespace/service-account pairs. They're part of the Terraform ↔
platform-manifests contract, and their shape is cloud-neutral. Override them only to follow a manifests change.

| Pair (default)                                                 | Granted                                                                                       |
| -------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `external-dns/external-dns`                                    | `roles/dns.admin` (only when `dns.zone_name` is set)                                          |
| `cert-manager/cert-manager`                                    | `roles/dns.admin`, for DNS-01 challenges (only when `dns.zone_name` is set)                   |
| `otel-collector/otel-collector`                                | `roles/monitoring.metricWriter`, `roles/logging.logWriter`, `roles/cloudtrace.agent`          |
| `kyverno/kyverno-admission-controller`, `…-reports-controller` | `roles/artifactregistry.reader`, plus `roles/cloudkms.verifier` and `…viewer` in KMS mode     |
| `dex/dex`                                                      | `roles/iam.workloadIdentityUser` on the directory-reader SA (see [below](#the-dex-exception)) |

The otel-collector's roles land in `observability.project`, or the cluster's own project when that's unset. The kyverno
controllers fetch image signatures at admission time, so they read the platform registry like the flux controllers do.
In KMS mode cosign's `gcpkms://` path also lists the key's versions and fetches its public half, so each controller gets
verifier and viewer on the key itself.

A few identities live next to the code they serve rather than in `iam.tf`:

- The flux controllers' registry read (`flux-system/source-controller` and `flux-system/flux-operator`) is in
  `modules/flux-operator/iam.tf`. These names are fixed, not part of `workload_identity`.
- The dex directory-reader binding is in `sso.tf`.
- The Secret Manager accessor grants sit beside the secrets they cover (see [Secret Manager](#secret-manager)).

### The node service account

Nodes never run as the default compute service account. The module creates a dedicated one, `<name>-nodes`, with
`roles/logging.logWriter`, `roles/monitoring.metricWriter`, `roles/monitoring.viewer` and
`roles/stackdriver.resourceMetadata.writer`, plus `roles/artifactregistry.reader` for image pulls when the registry is
co-located. Every pool runs as it: the system pool, `node_pools`, auto-provisioned pools and the pools applications
create with [`modules/node-pool`](../modules/node-pool.md). It's exported as `node_service_account` (`email` and
`member`).

### Registry reads

The registry readers are the node service account, the two flux controllers and the kyverno controllers. When the
platform registry lives in the cluster's own project, the grants above cover them in-project. When it's a central
registry in another project, the module binds `roles/artifactregistry.reader` on that project instead. That needs the
apply identity to hold the org's reader-constrained delegation there. The `registry_reader_members` output lists every
reader, for feeding the artifact store's `reader_members` where the delegation isn't in place. See
[Registry & signing](supply-chain.md).

### Application grants

`workload_grants` carries grants for applications. It's a map of `{ namespace, service_account, roles, project }`,
usually emitted by the application's own module. Each (entry, role) pair becomes one `google_project_iam_member` for the
pair's federated principal, in `project` (the cluster's own by default). The application module picks the roles (say
`roles/aiplatform.user` for a broker that calls Vertex AI). This module only binds them.

```hcl
workload_grants = {
  demo-api = {
    namespace       = "demo"
    service_account = "demo-api"
    roles           = ["roles/aiplatform.user"]
  }
}
```

Keys are short lowercase labels and can't collide with the platform's: `external-dns`, `cert-manager`, `otel-collector`
and anything starting `kyverno-` are rejected. Each role must be an IAM role name (`roles/<role>`,
`projects/<project>/roles/<role>` or `organizations/<id>/roles/<role>`). An application published from its own root with
[`modules/application`](../modules/application.md) binds the same members there instead.

### Workload members

The `workload_members` output gives the federated principal of every grant `iam.tf` binds, keyed the same way: the
platform grants (`otel-collector`, plus `external-dns` and `cert-manager` with DNS, and `kyverno-<sa>` with a co-located
registry) and each `workload_grants` key. Use it to grant those identities more access resource-side, such as a bucket's
reader or a secret's accessor.

### The dex exception

dex is the one workload that impersonates a Google service account. Its google connector reads group membership from the
Workspace directory, which needs domain-wide delegation, so it acts as the keyless directory-reader SA named in
`sso.directory_sa`. That's the classic annotation-based flow: the manifests annotate the dex service account with
`DEX_DIRECTORY_SA`, and the module binds `roles/iam.workloadIdentityUser` on the SA for the
`<project>.svc.id.goog[dex/dex]` member (the pair from `workload_identity.dex`).

The SA itself lives in cloud-accounts. The apply identity writes only that SA's policy, through the get/setIamPolicy
delegation cloud-accounts grants the app's terraform-apply identity. So turning on SSO for a new cluster needs no
cloud-accounts change. Without `directory_sa` nothing is bound: a connector that never asks Google for groups needs no
delegation.

## Secret Manager

With `secret_sync` (on by default) the cluster runs the Secret Manager CSI add-on and GKE Integrated Secret
Synchronization. The platform manifests (dex, flux-web) and applications use its `SecretProviderClass` and `SecretSync`
objects to turn Secret Manager secrets into Kubernetes Secrets. It needs GKE 1.33 or later.

### Secret naming

`secret_prefix` namespaces every Secret Manager name the platform and its applications sync. The manifests read each
secret as `${SECRET_PREFIX}<name>`, so clusters sharing a project carry separate secrets. Include the trailing separator
(`platform-x-`). It's published as `SECRET_PREFIX`, or an empty string when unset, and exported as the `secret_prefix`
output so application modules compose names from it rather than re-deriving the rule.

### Grants are resource-side

There's no `secret_readers` input on GKE. Secret Manager access is granted on the secret itself: whoever creates a
secret also grants its sync service account `roles/secretmanager.secretAccessor` on it. A secret and the readers allowed
to see it are declared, and deleted, together.

| Secret                       | Created by                                                  | Reader                         | Lifecycle                                                 |
| ---------------------------- | ----------------------------------------------------------- | ------------------------------ | --------------------------------------------------------- |
| `dex-client-<id>`            | the cluster module (`sso.tf`), platform clients only        | `dex/dex-secrets`              | The cluster's: generated, never entered by hand           |
| `flux-web-auth-config`       | the cluster module (`sso.tf`)                               | `flux-system/flux-web-secrets` | The cluster's: composed from the `flux-web` client secret |
| `dex-<id>-<field>`           | [sso-secrets](../modules/sso-secrets.md), in a durable root | `dex/dex-secrets`              | Durable: values added out of band, kept across rebuilds   |
| an application's own secrets | the application's module or root                            | its sync service account       | The application's choice                                  |

An application's secret looks like this (adapted from `examples/application`). The version is added out of band:

```hcl
resource "google_secret_manager_secret" "demo_api_key" {
  project   = var.cluster.project
  secret_id = "${var.cluster.secret_prefix}demo-api-key"

  replication {
    auto {}
  }
}

resource "google_secret_manager_secret_iam_member" "demo_api_key" {
  project   = var.cluster.project
  secret_id = google_secret_manager_secret.demo_api_key.secret_id
  role      = "roles/secretmanager.secretAccessor"
  member    = join("/", [
    "principal://iam.googleapis.com/projects/${var.cluster.project_number}",
    "locations/global/workloadIdentityPools/${var.cluster.workload_pool}",
    "subject/ns/demo/sa/demo-secrets",
  ])
}
```

### Generated client secrets

The confidential dex client secrets are internal shared secrets that live and die with the cluster. Each value is an
**ephemeral** `random_password` written through write-only attributes. It exists in Secret Manager, and for the
workforce client in IAM, and nowhere else: not in state, not in a plan file.

None of the module's secrets have a delayed-destroy window. Versions are deleted outright (`deletion_policy = "DELETE"`)
and there's no `version_destroy_ttl`, so destroying a cluster and recreating it under the same names mints fresh pairs
with no manual cleanup.

## SSO

`sso.enabled` deploys the platform's dex component, which federates to whatever upstream identity provider
`sso.connector` declares. It needs the DNS surface (`dns.zone_name`), because the issuer and redirect URLs hang off the
served domain, and it needs a connector. The module:

- normalises the connector (defaulting its `id` to `type` and its `name` to the id, injecting the shared
  `https://dex.<PLATFORM_DOMAIN>/callback` redirect URI unless `config.redirectURI` is set) and publishes the non-secret
  half as `DEX_CONNECTORS`
- registers the platform's relying parties in `DEX_CLIENTS`: `flux-web` when it's elected, and the workforce client when
  `sso.kubectl` is on. Both are confidential. Applications register their own clients as `DexClient` objects; see
  [Applications](applications.md#dex-clients)
- mints a `${SECRET_PREFIX}dex-client-<id>` secret for each confidential client, readable by `dex/dex-secrets`
- composes `flux-web-auth-config`, the flux-operator Web Config document with the client secret inline, from the same
  ephemeral value, so the two can't drift
- binds the directory-reader SA when `sso.directory_sa` is set (see [the dex exception](#the-dex-exception)), published
  as `DEX_DIRECTORY_SA`

`config` is passed through near-verbatim, and its values keep their native types into dex's rendered config, so
`fetchTransitiveGroupMembership = true` stays a bool.

### The flux-web config document

`flux-web-auth-config` is an OIDC Web Config for `https://flux.<PLATFORM_DOMAIN>`, issued by
`https://dex.<PLATFORM_DOMAIN>` with client id `flux-web`. It asks for the `openid`, `offline_access`, `profile`,
`email` and `groups` scopes, and impersonates the signed-in user by their `email` and `groups` claims. The platform's
flux-web component syncs it to the `flux-web-auth` Secret in `flux-system`, which flux-operator reads and hot-reloads,
so it can arrive after bootstrap.

### Rotation

`sso.clients["<id>"].version` is each generated client's rotation counter. An absent client sits at `1`. Bump it and the
next apply reads a fresh value and rewrites every consumer of the pair in one go: the raw `dex-client-<id>` secret, the
`flux-web-auth-config` document and, for the workforce client, the provider's copy in IAM. dex reads client secrets from
its environment at startup, so restart it afterwards. The only valid keys are `flux-web` and, when `sso.kubectl` is on,
its `client_id`.

### Connector credentials

The connector's own credentials (an upstream OAuth client id and secret, say) outlive any cluster. They live in
[sso-secrets](../modules/sso-secrets.md), which you instantiate in a durable root with the same `sso` and
`secret_prefix` values. Each field in `sso.connector.secrets` (default `["client-id", "client-secret"]`) becomes a
`dex-<id>-<field>` secret with an accessor grant for `dex/dex-secrets`, and a `<ID>_<FIELD>` environment variable in dex
(uppercased, dashes to underscores). Reference it from the connector config yourself:

```hcl
sso = {
  enabled = true
  connector = {
    type   = "google"
    config = { clientID = "$GOOGLE_CLIENT_ID", clientSecret = "$GOOGLE_CLIENT_SECRET" }
  }
}
```

The connector id `client` is reserved, since the relying-party secrets already use `dex-client-<id>`. Add the values
with `gcloud secrets versions add`. They survive a cluster being destroyed and recreated.

### kubectl through dex

With `sso.kubectl.enabled`, an organization-level workforce pool trusts dex as its OIDC provider. People sign in to
Google Cloud through the upstream connector and reach the cluster with an ordinary `get-credentials`, with their dex
groups usable as RBAC subjects. See [kubectl through dex](kubectl.md).

## RBAC

`rbac.groups` names a subject for each role (`viewers`, `developers`, `devops`, `admins`). Each is published verbatim as
`RBAC_GROUP_VIEWERS`, `RBAC_GROUP_DEVELOPERS`, `RBAC_GROUP_DEVOPS` or `RBAC_GROUP_ADMINS`, or an empty string when the
role is unbound. The platform's rbac component binds roles to whatever arrives, and never sees what kind of subject is
behind it. A subject is one of two kinds:

- **A Google Group email.** This needs Google Groups for RBAC: `rbac.enabled` plus `rbac.domain` point the cluster's
  authenticator at `gke-security-groups@<domain>`. GKE requires that exact name. The group, and the member groups nested
  under it that become usable as binding subjects, are managed out of band in Workspace, never here. An email in
  `rbac.groups` without `rbac.enabled` fails validation, because the cluster would ignore it.
- **A workforce principal set**,
  `principalSet://iam.googleapis.com/locations/global/workforcePools/<pool>/group/<group>`. GKE resolves it through
  [kubectl through dex](kubectl.md), with no Google Groups RBAC involved, so it needs no toggle. Build it from the
  `kubectl_oidc` output's `group_principal_prefix` plus a dex group.

```hcl
rbac = {
  enabled = true
  domain  = "example.com"
  groups = {
    developers = "gcp-x-app-developers@example.com"
    admins     = "principalSet://iam.googleapis.com/locations/global/workforcePools/patchy-x-dex/group/platform-admins"
  }
}
```

The `rbac` output carries the fleet group (`security_group`, empty when Google Groups RBAC is off) and the `groups` as
published. It's `null` unless `rbac.enabled` is on or a group is set.
