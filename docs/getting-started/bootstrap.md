# Bootstrap a platform

A fresh platform comes up in seven steps. Each step publishes or creates something the next one consumes. The order is
fixed: a cluster can't sync a platform that hasn't been published, and nothing can be published before the store exists.

```mermaid
flowchart TB
    s1["1 · Upstream project setup<br/>shared VPC · Cloud NAT · DNS zone · static IP · GitHub WIF"]
    s2["2 · Artifact store<br/>examples/artifact-store"]
    s3["3 · flux-containers<br/>charts + images"]
    s4["4 · flux-manifests<br/>components + platform entrypoint"]
    s5["5 · Application images<br/>manifests/&lt;app&gt;"]
    s6["6 · SSO secrets<br/>modules/sso-secrets (only with sso)"]
    s7["7 · Cluster<br/>examples/complete"]
    s1 --> s2 --> s3 --> s4 --> s5 --> s6 --> s7
```

## 1. Upstream project setup

Create these in cloud-accounts, outside this repo:

- the project, as a shared-VPC service project, with the subnet and its GKE secondary ranges in the host project
- **Cloud NAT** on the shared VPC, since private nodes need egress for Sigstore, ACME and GitHub
- the `dns`, `artifactregistry` and `cloudtrace` APIs, plus `iam` and `sts` for workforce identity
- the delegated Cloud DNS zone, with its NS records added at the parent once
- the `ingress` global static IP for the Gateway
- the organization's GitHub Workload Identity Federation trust anchor, exported as the `github_wif` output

The pool and provider are never created outside cloud-accounts. The artifact store only binds publishers to them.

## 2. The artifact store

Apply [`examples/artifact-store`](examples.md#artifact-store) as the project's terraform-apply service account. The
example uses Application Default Credentials and impersonates that account through the
`GOOGLE_IMPERSONATE_SERVICE_ACCOUNT` environment variable, so there are no credentials in the provider block.

Pass cloud-accounts' `github_wif` output as `wif`. Add one entry to `manifest_publishers` for each repo that publishes
manifests: the platform repo with `manifests/*`, and each application repo with `manifests/<app>`. If clusters in other
projects read this registry, list them in `reader_members`.

Then pass the example's outputs to the publishing repos as GitHub Actions variables:

| Actions variable                    | Set on                        | From the example's output             |
| ----------------------------------- | ----------------------------- | ------------------------------------- |
| `GOOGLE_WORKLOAD_IDENTITY_PROVIDER` | every publishing repo         | `workload_identity_provider`          |
| `GOOGLE_CHART_PUBLISHER_SA`         | flux-containers               | `chart_publisher.email`               |
| `GOOGLE_MANIFEST_PUBLISHER_SA`      | each manifest-publishing repo | `manifest_publishers["<repo>"].email` |
| `GOOGLE_PLATFORM_REGISTRY`          | every publishing repo         | `platform_registry`                   |

Keep `platform_registry` and `signed_identity_subjects` too. Every cluster takes both.

!!! warning "Set each publisher's `repository_id`"

    GitHub mints immutable OIDC subjects that embed the numeric repo id for repos created after 2026-07-15. Until a
    publisher's `repository_id` is set, its trust falls back to the name-only subject, which those repos never
    present, and impersonation fails with a 403. Once the repo exists, set its id and apply again.

## 3. Publish charts and images

Run flux-containers' publish workflow. It mirrors every chart and image the platform uses into the store and signs each
one. The cluster bootstrap pulls the flux-operator and flux-instance charts from `oci://<registry>/charts` and the flux
distribution from `<registry>/images/ghcr.io/fluxcd`, so this step must finish first.

## 4. Publish the platform

Merge to flux-manifests' `main` (version 4.0.0 or later). Its release workflow pushes the signed `manifests/platform`
and `manifests/<component>` images as an edge build. Cutting a release promotes that same build to `vX.Y.Z`; nothing is
rebuilt and no tag ever moves. A cluster on the default `stable` channel needs that first release.

## 5. Publish application images

Each application repo publishes `oci://<registry>/manifests/<app>` the same way, under its own publisher service
account.

## 6. SSO connector credentials

Skip this step unless the cluster sets `sso`. Apply [`sso-secrets`](../modules/sso-secrets.md) in a durable root with
the same `sso` and `secret_prefix` values as the cluster. Then add each connector credential out of band:

```sh
gcloud secrets versions add <secret_id> --project <project> --data-file=-
```

The versions never touch Terraform state, and they survive cluster destroy and recreate.

## 7. The cluster

Apply the cluster with `platform_registry` and `signed_identity` taken from the store's outputs.
[`examples/complete`](examples.md#complete) shows the full shape, with an application composed in. That one apply
bootstraps flux-operator, which syncs the platform entrypoint and brings up the elected components and every seeded
application. There's no CNI release to install first: Dataplane V2 is part of GKE.
[Bootstrap order](../concepts/bootstrap-order.md) describes what happens inside it.

The flux-operator and flux-instance releases are bootstrap-only. The platform's flux component adopts them and follows
the newest mirrored charts, so flux upgrades ship by publishing to the registry, never by Terraform.

Some inputs need IAM rights beyond the cluster project:

- **A central registry.** When `platform_registry` lives in another project, the cluster binds its own readers there.
  The applying identity needs the reader-constrained `projectIamAdmin` delegation that cloud-accounts grants on the
  registry project.
- **`sso.kubectl`.** The same apply creates the workforce pool and provider, so the applying identity needs
  `roles/iam.workforcePoolAdmin` on the organization. Sign-in works once dex serves `https://dex.<PLATFORM_DOMAIN>`.
- **`sso.directory_sa`.** The module binds `roles/iam.workloadIdentityUser` on that service account for dex, through the
  get/setIamPolicy delegation cloud-accounts grants on it.

!!! note "kubectl through dex comes up in the same apply"

    Creating the workforce provider isn't expected to contact dex. If Google ever rejects it because dex isn't
    serving yet, apply again once it is. See [kubectl through dex](../concepts/kubectl.md).

## Publishing an application from its own root

An application doesn't have to live in the cluster root. [`modules/application`](../modules/application.md) publishes
one to a running cluster from a root of its own, keyed to the cluster through the cluster root's `application_target`
output. [`examples/application`](examples.md#application) shows the shape. An application lives in one root or the
other, never both.

## Onboarding another cluster

You don't need to touch the store. A cluster binds its own registry reads when it applies, so the new cluster's root is
the only change. Only a new publishing repo needs a store change: add it to `manifest_publishers`.

Several clusters can share one project. Give each its own `secret_prefix`, so their Secret Manager containers stay
distinct, and use the same prefix in that cluster's `sso-secrets` root and application modules.
