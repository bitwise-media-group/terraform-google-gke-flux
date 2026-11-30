# sso-secrets

The Secret Manager containers for the SSO connector's out-of-band credentials, which the platform's dex component syncs
into the cluster, plus the accessor grants for its sync service account. This is the Terraform half of the platform's
dex secret-sync contract. The manifests' `SecretProviderClass`/`SecretSync` objects are the other half. Keeping the
container names and the consuming subject here, versioned with the module release that tracks those manifests, means
callers never maintain their own copy that can drift.

```hcl
module "sso_secrets" {
  source = "git::https://github.com/bitwise-media-group/terraform-google-gke-flux.git//modules/sso-secrets?ref=vX.Y.Z"

  project = "x-patchy-app-ab12" # the cluster's own project

  # Mirror the cluster module call in the (separate, disposable) cluster root.
  secret_prefix = "platform-x-"
  sso = {
    enabled   = true
    connector = { type = "google" } # default secrets: client-id, client-secret
  }
}
```

After the first apply, add a version to every container:

```sh
gcloud secrets versions add <secret_id> --project <project> --data-file=-
```

## What it creates

| Resource                           | Created when                                            | Holds                                                                     |
| ---------------------------------- | ------------------------------------------------------- | ------------------------------------------------------------------------- |
| `${secret_prefix}dex-<id>-<field>` | `sso.enabled`, one per field in `sso.connector.secrets` | The connector's upstream credential, such as an OAuth client id or secret |
| An accessor grant per container    | the same                                                | `roles/secretmanager.secretAccessor` for the `dex/dex-secrets` KSA        |

`<id>` is the connector's effective id, which defaults to its `type`. The cluster module applies the same rule, so the
names can't drift. A container that no sync references is never created, and every referenced container exists: a
`SecretProviderClass` naming a missing container syncs nothing and errors forever.

The `secrets` output carries each container's id, its prefixed `secret_id` and the member granted access. Use it to add
further grants in the caller, such as a maintainer's `roles/secretmanager.secretVersionAdder`.

## How it works

### Instantiate it in a durable root

Don't put this module next to the cluster. The secret **versions** are added out of band, never through Terraform state,
and must survive a cluster being destroyed and recreated without anyone entering them again. An upstream OAuth client
outlives any one cluster, so its credentials must too. Pass the cluster module's `sso` value here verbatim, with the
same `secret_prefix`. Attributes this module doesn't read, such as `kubectl` and `clients`, are dropped by type
conversion.

`project` must be the cluster's own project. The dex component reads containers from the `GCP_PROJECT` cluster var, and
its sync service account authenticates through that project's `<project>.svc.id.goog` Workload Identity pool.

### Grants before the cluster exists

On GKE the read grant lives on the secret, so this module makes it. That works before any cluster exists. A Workload
Identity principal string depends only on the project number and pool name, so IAM stores the binding, and it stays
inert until the cluster and its service accounts arrive. The grant is accessor only: writing versions stays an
out-of-band concern.

### Replication

Containers use automatic, Google-managed replication by default. Set `replica_locations` to pin them to named regions
(user-managed replication), for data residency or a cluster that must read in-region. Secret Manager copies each version
to every replica, so a value is entered once.

!!! warning "Decide before adding versions"

    Replication is immutable on a container. Changing `replica_locations` replaces every container and discards its
    versions, which you must then add again.

### Other credentials live elsewhere

Only the upstream connector's credentials live here. The generated dex client secrets (`dex-client-<id>`) belong to the
[cluster module](cluster.md). An application's containers belong to the application's own module, which grants its own
sync service account accessor on each. See [Identity & secrets](../concepts/identity.md#sso).

--8<-- "modules/sso-secrets/README.md:tf-docs"
