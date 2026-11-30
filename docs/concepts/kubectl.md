# kubectl through dex

People can reach the cluster with kubectl by signing in through dex, and so through whatever upstream identity provider
`sso.connector` federates. Their dex groups become RBAC subjects. This page covers how that works and how to turn it on.

## Why Workforce Identity

The in-cluster OIDC authenticator, Identity Service for GKE, is deprecated and unsupported from GKE 1.37. So the module
doesn't point the cluster at dex directly. Instead dex becomes the OIDC provider of a **Workforce Identity Federation**
pool. A user signs in to Google Cloud through dex and becomes a federated principal of the pool, carrying their dex
groups. Then they fetch credentials as usual, and GKE RBAC authorizes the principal.

```mermaid
sequenceDiagram
    participant U as user (gcloud)
    participant G as Google sign-in
    participant D as dex
    participant IdP as upstream IdP
    participant K as GKE
    U->>G: gcloud auth login --login-config=login.json
    G->>D: authorization-code flow (client gcp-workforce)
    D->>IdP: connector sign-in
    IdP-->>D: identity and groups
    D-->>G: ID token: email, groups, name
    G-->>U: workforce principal + group principal sets
    U->>K: get-credentials, then kubectl
    K->>K: RBAC on principalSet://…/group/#lt;group#gt;
```

## What the module creates

With `sso.kubectl.enabled`, `kubectl.tf` and `sso.tf` create:

| Resource                                 | What it is                                                                                                |
| ---------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Workforce pool `pool_id`                 | Under `organizations/<organization_id>`, location `global`, display name `<name> (dex)`                   |
| OIDC provider `provider_id`              | Trusts `https://dex.<PLATFORM_DOMAIN>` as issuer, with the `client_id` dex client and its secret          |
| `roles/container.clusterViewer`          | On the project, for every principal of the pool, so `get-credentials` can read the cluster                |
| dex client `client_id` (`Google Cloud`)  | A confidential client in `DEX_CLIENTS`, redirecting to Google's workforce sign-in callback                |
| `${SECRET_PREFIX}dex-client-<client_id>` | The client secret dex reads, generated like every [platform client](identity.md#generated-client-secrets) |

The provider uses the authorization-code flow and merges dex's userinfo over the ID token's claims. dex only emits a
groups claim when asked for the `groups` scope, so the provider requests it on top of the defaults. The attribute
mapping is:

| Google attribute      | dex claim          |
| --------------------- | ------------------ |
| `google.subject`      | `assertion.email`  |
| `google.groups`       | `assertion.groups` |
| `google.display_name` | `assertion.name`   |

`roles/container.clusterViewer` only lets a principal read the cluster's endpoint and CA through the GKE API. What they
can do inside the cluster is RBAC's call alone.

## Settings

| Input                         | Default         | Notes                                                                               |
| ----------------------------- | --------------- | ----------------------------------------------------------------------------------- |
| `sso.kubectl.enabled`         | `false`         | Needs `sso.enabled`, so dex is deployed and the DNS surface exists                  |
| `sso.kubectl.organization_id` | none (required) | The numeric organization id the pool lives under                                    |
| `sso.kubectl.pool_id`         | `<name>-dex`    | 6-63 lowercase letters, digits or hyphens, starting with a letter; no `gcp-` prefix |
| `sso.kubectl.provider_id`     | `dex-oidc`      | 4-32 lowercase letters, digits or hyphens; no `gcp-` prefix                         |
| `sso.kubectl.client_id`       | `gcp-workforce` | The dex client id; must match `^[a-z0-9-]+$` and can't be `flux-web`                |

The pool lives under the organization, not the project. So the applying identity needs `roles/iam.workforcePoolAdmin` on
`organization_id`, as well as the usual project IAM rights for the cluster-viewer grant. cloud-accounts enables the
`iam` and `sts` APIs the pool needs.

```hcl
sso = {
  enabled   = true
  connector = { type = "google" }
  kubectl   = { enabled = true, organization_id = "123456789012" }
}

rbac = {
  groups = {
    admins = "principalSet://iam.googleapis.com/locations/global/workforcePools/patchy-x-dex/group/platform-admins"
  }
}
```

!!! note "The first apply"

    The same apply that brings up the cluster creates the pool and provider. Sign-in works once dex serves
    `https://dex.<PLATFORM_DOMAIN>`. Creating the provider isn't expected to contact the issuer. If Google ever rejects
    it because dex isn't up yet, apply again once it is. See [Bootstrap order](bootstrap-order.md).

## Binding RBAC

A dex group reaches RBAC as a principal set:

```text
principalSet://iam.googleapis.com/locations/global/workforcePools/<pool>/group/<group>
```

Put that string in `rbac.groups` for the role it should hold. The platform's rbac component binds it through the
`RBAC_GROUP_*` cluster vars like any other subject. A principal set needs no Google Groups RBAC, so `rbac.enabled` stays
off unless you bind group emails too. See [RBAC](identity.md#rbac).

The `kubectl_oidc` output's `group_principal_prefix` is everything up to and including `/group/`, so an entry is
`"${module.cluster.kubectl_oidc.group_principal_prefix}platform-admins"`.

## Signing in

```sh
gcloud iam workforce-pools create-login-config \
  locations/global/workforcePools/<pool>/providers/<provider> --output-file=login.json
gcloud auth login --login-config=login.json
gcloud container clusters get-credentials <name> --location <location> --project <project>
```

`kubectl_oidc.login` holds these three commands with the cluster's own values filled in.

The `kubectl_oidc` output is `null` unless `sso.kubectl.enabled` is on. Otherwise it carries:

| Key                      | Value                                                                                |
| ------------------------ | ------------------------------------------------------------------------------------ |
| `pool`                   | `locations/global/workforcePools/<pool_id>`                                          |
| `provider`               | `locations/global/workforcePools/<pool_id>/providers/<provider_id>`                  |
| `issuer_url`             | `https://dex.<PLATFORM_DOMAIN>`                                                      |
| `client_id`              | The dex client id                                                                    |
| `group_principal_prefix` | `principalSet://iam.googleapis.com/locations/global/workforcePools/<pool_id>/group/` |
| `login`                  | The sign-in commands above                                                           |

## Rotation and replacement

Google presents itself to dex as a confidential client. Its secret is minted in `sso.tf` beside `flux-web`'s, and
written write-only to both the `dex-client-<client_id>` secret dex reads and the provider. One counter,
`sso.clients["<client_id>"].version`, drives both. Bump it and the next apply rewrites both halves of the pair. Then
restart dex, which reads client secrets from its environment at startup.

Changing `pool_id` or `provider_id` replaces the provider on its own, and the new provider takes a fresh value that the
secret dex reads doesn't have. Bump the client's version in the same apply to keep both halves in step.

!!! warning "A new pool id changes every subject"

    The pool id is part of the dex client's redirect URI and of every principal set. After changing `pool_id`, update
    the `principalSet://…` entries in `rbac.groups` to the new prefix, or those roles bind a pool that no longer exists.
