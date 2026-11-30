# Examples

Every directory under `examples/` is a runnable root configuration. `make lint` validates and tflints each one. The code
on this page is pulled from those files when the site is built, so it always matches the release you're reading.

| Example                             | Apply in             | Shows                                                       |
| ----------------------------------- | -------------------- | ----------------------------------------------------------- |
| [`artifact-store`](#artifact-store) | the registry project | The store, with one publisher per manifest-publishing repo. |
| [`minimal`](#minimal)               | a cluster project    | The smallest cluster that reconciles.                       |
| [`complete`](#complete)             | a cluster project    | Every surface wired up, with an application composed in.    |
| [`application`](#application)       | an application root  | An application published to an existing cluster.            |

Each example takes its project-specific values (project ids, shared-VPC names, the store's outputs) as variables. See
`variables.tf` beside each `main.tf`.

## artifact-store

The store is applied once per registry project, before anything else. It takes cloud-accounts' `github_wif` output as
`wif` and binds its publishers to that pool; it never creates one. `manifest_publishers` declares one publisher service
account per repo that publishes manifests, with the paths it owns. `reader_members` lists the identities from other
projects that read the registry. See [artifact-store](../modules/artifact-store.md).

The provider block carries no credentials. It runs on Application Default Credentials, impersonating the project's
terraform-apply service account through the `GOOGLE_IMPERSONATE_SERVICE_ACCOUNT` environment variable.

```hcl title="examples/artifact-store/main.tf"
--8<-- "examples/artifact-store/main.tf"
```

## minimal

The smallest cluster that reconciles: the shared-VPC wiring, the platform registry and the keyless signing subjects. It
has no DNS/TLS surface, SSO or Google Groups RBAC. The optional cluster vars are published as empty strings, and the
platform skips the components that need them. The other defaults still apply: `platform_components` elects `flux-web`,
and `gateway` reserves a `<name>-gateway` global address. To reach anything running here you need
`kubectl port-forward`.

Its provider wiring is the one a consuming root should copy.

```hcl title="examples/minimal/main.tf"
--8<-- "examples/minimal/main.tf"
```

## complete

Every surface wired up:

- the delegated Cloud DNS zone, the ACME email and cloud-accounts' `ingress` address for the Gateway
- control-plane access limited by `master_authorized_networks`
- RBAC subjects and SSO, including kubectl through dex, passed in as variables (both off by default)
- a cluster-owned `batch-spot` pool beside the system pool, and node auto-provisioning limits
- an optional central observability project, the electable platform components and the `edge` sync channel
- extra cluster vars and a kustomize patch on the flux controllers
- one seeded application (patchy), composed the way a real root composes it

The application's maps are spelled out in `locals` here so the example plans on its own. A real root gets them from the
application repo's module. See [Applications](../concepts/applications.md).

```hcl title="examples/complete/main.tf"
--8<-- "examples/complete/main.tf"
```

!!! note "The helm provider block"

    Both cluster examples hand the helm provider the new cluster's endpoint and CA, and the caller's own access token
    from `data.google_client_config`. They also log helm into the Artifact Registry host as `oauth2accesstoken` with
    that token, because the bootstrap pulls the flux charts from the platform registry. There's no `kubernetes`
    provider. See [Caveats](../reference/caveats.md#the-helm-provider-authenticates-with-your-access-token).

## application

An application published from a root of its own, with nothing changed in the cluster root. It creates the seed, the
application's vars and its namespace, plus a direct Workload Identity grant for its API server. Beside it sit a
dedicated `demo` node pool that scales to zero, and a Secret Manager container with an accessor grant for the
application's sync service account. Everything is keyed to the cluster through the cluster root's `application_target`
output.

It takes that output as a variable so it plans on its own; a real root reads it with `terraform_remote_state`. It looks
the cluster up by name with `google_container_cluster` and authenticates helm with the same access token as the cluster
examples. Both charts are local to the module, so there's no registry login. See
[application](../modules/application.md) and [Capacity](../concepts/capacity.md).

```hcl title="examples/application/main.tf"
--8<-- "examples/application/main.tf"
```
