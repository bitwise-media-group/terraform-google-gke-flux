# Registry & signing

Every chart, mirrored image and manifest image a cluster consumes comes from one Artifact Registry repository. Each is
cosign-signed by the workflow that published it, and verified before it runs.

## The artifact store

[artifact-store](../modules/artifact-store.md) is applied once per project, before anything else. It creates one docker
repository, `platform` by default (`repository_id`), and everything the clusters consume lives beneath it:

| Path                      | Contents                         | Published by            |
| ------------------------- | -------------------------------- | ----------------------- |
| `charts/<name>`           | Helm charts                      | flux-containers         |
| `images/<original-path>`  | Digest-pinned mirrored images    | flux-containers         |
| `manifests/platform`      | The platform entrypoint          | the platform repo       |
| `manifests/<component>`   | One image per platform component | the platform repo       |
| `manifests/<application>` | One image per application        | that application's repo |

Artifact Registry allows arbitrary slash-separated paths beneath one repository. There's nothing to create per path and
nothing to create at push time. The store's `platform_registry` output is the prefix,
`<location>-docker.pkg.dev/<project>/platform`. `location` defaults to `us-central1`; keep it in the clusters' region so
pulls stay regional.

### Immutable by contract

No tag ever moves. A published tag is never re-pointed at a different digest, and a channel is its newest immutable
build (see [Release channels](#release-channels)). Every build also carries `sha-<commit>`.

The registry doesn't enforce this. Artifact Registry's `immutable_tags` is repository-wide, and once it's on, cleanup
policies can't delete any tagged artifact, so old builds could never age out. The store leaves it off. The publish
workflows refuse to overwrite an existing tag instead, and four cleanup policies age old builds out:

| Policy               | Action | Selects                                                                              |
| -------------------- | ------ | ------------------------------------------------------------------------------------ |
| `keep-releases`      | keep   | every version tagged `v*`: promoted releases, and mirrored upstream v-tags           |
| `keep-recent-builds` | keep   | the newest `build_retention_count` (20) versions of every package, regardless of age |
| `expire-builds`      | delete | tagged versions under `manifests` older than `build_expiry_days` (30)                |
| `expire-untagged`    | delete | untagged versions older than `untagged_expiry_days` (14)                             |

A keep policy always wins over a delete policy. Artifact Registry matches tags by prefix only and counts versions per
package, so `build_retention_count` covers every build of a package. An edge build that was never promoted ages out once
that many newer builds of the same package have landed and it's older than `build_expiry_days`. A release is cut from
the newest edge build, which is always within the count, and is then kept by its `v*` tag. Mirrored charts and images
are never aged out, because the manifests pin them by digest.

### Who can push

The publishers are service accounts that GitHub Actions impersonates through the org's Workload Identity Federation
pool. cloud-accounts owns that pool and its provider, and passes them in as the store's required `wif` input; the store
never creates one. Each publisher is trusted from its repository's `main` branch alone:

- **The chart publisher**, `<name>-chart-publisher`, is flux-containers. It publishes `charts/*` and `images/*`. Pull
  request validation never gets push credentials.
- **One manifest publisher per repo** in `github.manifest_publishers`. The publish job of the repo's release workflow
  pushes an edge build on every push that cuts no release, and adds the stable `vX.Y.Z` tag to the newest edge build
  when one is cut. The platform repo (`github.platform`, `flux-manifests` by default) declares `manifests/*` and keeps
  the `<name>-manifest-publisher` account. Every other repo declares `manifests/<app>` and gets
  `<name>-mp-<8 hex of sha256(repo)>`, since service account ids cap at 30 characters.

The store's outputs become the publishing repos' Actions variables: `GOOGLE_WORKLOAD_IDENTITY_PROVIDER`,
`GOOGLE_CHART_PUBLISHER_SA`, `GOOGLE_PLATFORM_REGISTRY`, and each repo's `GOOGLE_MANIFEST_PUBLISHER_SA` from its
`manifest_publishers` entry.

GitHub's OIDC subjects for repos created after 2026-07-15 embed numeric ids:
`repo:<org>@<org id>/<repo>@<repo id>:<context>`. The trust pins those ids. Until a publisher's `repository_id` is set,
its subject falls back to the name-only form, which such a repo never presents, so set the id and apply the store again
once the repo exists.

!!! warning "Paths are declarative, not IAM-enforced"

    Artifact Registry authorizes a docker push against the whole repository, and its IAM Conditions can't match package
    paths. Every publisher therefore holds `roles/artifactregistry.writer` on the whole repository, and the `paths` a
    publisher declares are documentation. Path ownership rests on the consumer, and is only as narrow as the signing
    subject it verifies against. Every application seed pins its own repo's subject. A cluster that must hold the
    platform to its own repo pins `manifest_publishers["<platform repo>"].subject` instead of the shared manifests
    subject.

### Who can pull

The store grants `roles/artifactregistry.reader` on the repository to each of its `reader_members`. Coarse members are
the intended shape, since content security comes from cosign verification rather than from denying reads:

- the org-wide service-account principal set, which covers every cluster's node service account, and
- one all-identities principal set per cluster project's Workload Identity pool, which covers the flux and kyverno
  principals.

For least privilege per identity, pass each cluster's `registry_reader_members` output instead.

The cluster grants its own readers when it can. A registry in the cluster's own project is granted in-project. A central
registry is granted on its project through a delegation from cloud-accounts. See
[Bootstrap order](bootstrap-order.md#registry-reads-before-the-first-reconcile).

## Release channels

No tag ever moves: every tag in the registry is immutable, and a channel is its newest build.

| Channel  | Each build is tagged                                                                                     | Followed as                                                                              |
| -------- | -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `edge`   | `<next version>-edge.<UTC yyyymmddhhmmss>.g<short commit>`, on every push to `main` that cuts no release | `>=0.0.0-0`, filtered by `^[0-9]+[.][0-9]+[.][0-9]+-edge[.][0-9]{14}[.]g[0-9a-f]{7,40}$` |
| `stable` | `vX.Y.Z`, added to the newest `X.Y.Z` edge build when the release is cut (promotion, never a rebuild)    | `>=0.0.0`, which excludes pre-releases                                                   |

An edge tag looks like `0.1.0-edge.20261109153012.g70d3589`. `<next version>` is the version of the publishing repo's
open release pull request.

`flux.sync.ref` picks the platform's channel, `stable` by default. It also takes a pinned `vX.Y.Z` or a full build tag,
which is followed verbatim. The range and the filter are published as `FLUX_SYNC_SEMVER` and `FLUX_SYNC_SEMVER_FILTER`
(empty for `stable` or a pin), and the sync and every component source follow them. Both channels carry the same signer,
so switching channel never touches `signed_identity`. See [The flux contract](contract.md).

## Choosing a registry

`platform_registry` is the repository prefix, `<location>-docker.pkg.dev/<project>/<repository>`. Wire it from the
store's `platform_registry` output rather than writing it by hand:

```hcl
module "cluster" {
  source            = ".../terraform-google-gke-flux"
  platform_registry = module.store.platform_registry # e.g. us-central1-docker.pkg.dev/<project>/platform
}
```

It can be a central store in another project, or one co-located with the cluster. Charts, tag listings, the sync
artifact and mirrored images all come from it. There's no pull-through cache and no regional replica: the store lives in
one location.

An application image hosted in Artifact Registry must live under `platform_registry`. The flux controllers hold read
rights on that repository alone, and list its tags through the Artifact Registry API with the same identity. Any other
registry is listed and pulled generically. See [Applications](applications.md).

## Signing and verification

`signed_identity` picks one of two modes. You can't use both.

=== "Keyless (default)"

    Artifacts are signed by GitHub Actions OIDC identities through Fulcio and Rekor. No key material exists anywhere.

    - `manifests_subject` and `containers_subject` are Go regexps matched against the signing certificate's subject.
      The artifact store's `signed_identity_subjects` output provides them.
    - `containers_subject` admits flux-containers' `publish.yaml` workflow on `main`. It verifies charts and mirrored
      images, published as `SIGNED_IDENTITY_CHARTS` and `SIGNED_IDENTITY_IMAGES`.
    - `manifests_subject` admits the `release.yaml` workflow on `main` of every org repo that
      `github.manifest_signers` matches (`[^/]+`, all of them, by default). Edge builds and the releases promoted from
      them carry the same signer, so one subject serves either channel.
    - `issuer` defaults to GitHub Actions' token issuer.
    - Because GitHub is the signer, the same values work for clusters on any cloud.

    ```hcl
    signed_identity = {
      manifests_subject  = module.store.signed_identity_subjects.manifests
      containers_subject = module.store.signed_identity_subjects.containers
    }
    ```

=== "Cloud KMS"

    Publishers sign with an asymmetric Cloud KMS key: `cosign sign --key gcpkms://<key name>`.

    - Create the key with [kms-signing-key](../modules/kms-signing-key.md). It defaults to `EC_SIGN_P256_SHA256`,
      cosign's own default, and has no automatic rotation: Cloud KMS can't rotate asymmetric keys.
    - Pass its `key_name` to the store's `signing_kms_key_name`, which grants every publisher `signerVerifier` and
      `viewer` on the key.
    - Pass the same name to the cluster's `signed_identity.kms_key_name`, and leave the subjects unset.

    The cluster reads the public half of the key's latest enabled version when it plans. The bootstrap distributes it
    as the `flux-system` `cosign-pub` Secret, and publishes it as `COSIGN_PUBLIC_KEY` so the manifests can render the
    same Secret where each component needs it. The key name is published as `SIGNED_IDENTITY_KMS_KEY`, and kyverno's
    controllers get `roles/cloudkms.verifier` and `roles/cloudkms.viewer` on the key to resolve it. The private key
    never leaves KMS.

    ```hcl
    signed_identity = {
      kms_key_name = module.signing_key.key_name
    }
    ```

### What gets verified

| Artifact                | Verified by                                                                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------------------------- |
| The platform entrypoint | A kustomize patch on the generated `flux-system` `OCIRepository` (`matchOIDCIdentity`, or the `cosign-pub` key) |
| Every component image   | The `OCIRepository` the entrypoint emits for it                                                                 |
| Every application image | The `OCIRepository` its seed emits (keyless `verify.subject`, or `verify.keyed` in KMS mode)                    |
| Every container image   | Kyverno's image verification policy at admission                                                                |

`FluxInstance.spec.sync` has no verify field, which is why the entrypoint's verification arrives as a patch. An
application can't skip verification: each `applications` entry must set exactly one of `verify.subject` and
`verify.keyed`.
