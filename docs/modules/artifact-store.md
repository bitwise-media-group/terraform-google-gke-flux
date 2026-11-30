# artifact-store

The central platform artifact store on Artifact Registry. It's one docker repository holding every artifact the clusters
consume, plus the GitHub Actions publishers allowed to write to it. Apply it **once**, before anything else: the
publishing repos need its outputs, and a cluster can't bootstrap until they have filled the registry.

```hcl
module "store" {
  source = "git::https://github.com/bitwise-media-group/terraform-google-gke-flux.git//modules/artifact-store?ref=vX.Y.Z"

  project  = "o-foundation-7e43"
  location = "us-central1"

  # cloud-accounts' github_wif output. The pool and provider are never created here.
  wif = {
    pool_name     = "projects/<number>/locations/global/workloadIdentityPools/<pool>"
    provider_name = "projects/<number>/locations/global/workloadIdentityPools/<pool>/providers/<provider>"
  }

  github = {
    manifest_publishers = {
      flux-manifests       = { repository_id = 123456789, paths = ["manifests/*"] }
      patchy-app-manifests = { repository_id = 987654321, paths = ["manifests/patchy"] }
    }
  }

  reader_members = module.cluster.registry_reader_members # or coarse principal sets
}
```

The runnable version is `examples/artifact-store`, described in [Examples](../getting-started/examples.md).

## What it creates

| Resource                                        | Purpose                                                                                                    |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `google_artifact_registry_repository`           | The `DOCKER` repository (`repository_id`, default `platform`) in `location`, with four cleanup policies    |
| Chart publisher service account                 | `<name>-chart-publisher`: flux-containers pushes charts and images from `main`                             |
| One manifest publisher service account per repo | Each `github.manifest_publishers` key, impersonable from that repo's `main` branch                         |
| Workload Identity Federation bindings           | `roles/iam.workloadIdentityUser` on each publisher, for its repo's `main` subject in the org's pool        |
| Repository writer grants                        | `roles/artifactregistry.writer` on the whole repository, for every publisher                               |
| Repository reader grants                        | `roles/artifactregistry.reader` for each of `reader_members`                                               |
| KMS signing grants (optional)                   | `roles/cloudkms.signerVerifier` and `roles/cloudkms.viewer` on `signing_kms_key_name`, for every publisher |

The store holds no signing key. Artifacts are signed keylessly by the publishing workflows, or with the
[kms-signing-key](kms-signing-key.md) when `signing_kms_key_name` is set.

## How it works

### Paths and publishers

| Path                                          | Published by                                               |
| --------------------------------------------- | ---------------------------------------------------------- |
| `charts/<name>`, `images/<original-path>`     | flux-containers (the chart publisher)                      |
| `manifests/platform`, `manifests/<component>` | the platform repo (`github.platform`, paths `manifests/*`) |
| `manifests/<application>`                     | that application's repo (paths `manifests/<application>`)  |

Each repo sets its publisher's `manifest_publishers["<repo>"].email` output as its `GOOGLE_MANIFEST_PUBLISHER_SA`
variable. flux-containers takes `chart_publisher.email` as `GOOGLE_CHART_PUBLISHER_SA`. The publishing repos also take
`workload_identity_provider` as `GOOGLE_WORKLOAD_IDENTITY_PROVIDER` and `platform_registry` as
`GOOGLE_PLATFORM_REGISTRY`.

Service account ids cap at 30 characters. The platform publisher keeps `<name>-manifest-publisher`. Every other repo
gets `<name>-mp-<first 8 hex of sha256(repo)>`. That's why `name` is limited to 11 characters.

### Paths aren't enforced by IAM

Artifact Registry authorizes a docker push against the whole repository, and its IAM Conditions can't match package
paths. So every publisher holds `roles/artifactregistry.writer` on the repository, and the declared `paths` are
documentation only.

Path ownership rests on the consumer, and it's only as narrow as the subject the consumer verifies against:

- `signed_identity_subjects.manifests` admits the release workflow of every repo `github.manifest_signers` matches:
  `[^/]+`, every org repo, by default. A cluster verifying the platform against it trusts those repos with every path. A
  fork that only trusts some of its repos narrows it, for example to `aip-[^/]+`.
- `manifest_publishers["<repo>"].subject` admits one repo's release workflow on `main`. Pin it in an application's
  `verify.subject` (or a cluster's `signed_identity.manifests_subject`) to reject anything another publisher pushes.

A repository per publisher would make the separation IAM-enforced. The module doesn't make that layout change.

### Trust context

Every manifest publisher is trusted from one GitHub context, `main`, where the publish job of its release workflow runs:

| Release workflow run on `main` | Publishes                                                                                    |
| ------------------------------ | -------------------------------------------------------------------------------------------- |
| cuts no release                | an edge build (`<next version>-edge.<UTC yyyymmddhhmmss>.g<short commit>`)                   |
| cuts release `X.Y.Z`           | the stable `vX.Y.Z` tag, added to the newest `X.Y.Z` edge build (promotion, never a rebuild) |

Every build also carries `sha-<commit>`. See [Release channels](../concepts/supply-chain.md#release-channels).

GitHub repos created after 2026-07-15 present immutable subjects with numeric ids, so set each publisher's
`repository_id` as soon as the repo exists. Until then the subject falls back to the name-only form, which never matches
such a repo. `github.org_id` and `github.containers_id` default to the bitwise-media-group org and flux-containers.

### Immutable by contract, aged by policy

No tag ever moves, but the registry doesn't enforce it. Artifact Registry's `immutable_tags` is repository-wide, and
once on it stops cleanup policies from deleting any tagged artifact, so old builds could never age out. The publish
workflows refuse to overwrite a tag instead, and four cleanup policies age old builds out:

| Policy               | Action | Selects                                                                              |
| -------------------- | ------ | ------------------------------------------------------------------------------------ |
| `keep-releases`      | keep   | every version tagged `v*` (promoted releases, and mirrored upstream v-tags)          |
| `keep-recent-builds` | keep   | the newest `build_retention_count` (20) versions of every package, regardless of age |
| `expire-builds`      | delete | tagged versions under `manifests` older than `build_expiry_days` (30)                |
| `expire-untagged`    | delete | untagged versions older than `untagged_expiry_days` (14)                             |

A keep policy always wins over a delete policy. Artifact Registry matches tags by prefix only and counts versions per
package, so `build_retention_count` covers every build of a package. An edge build that was never promoted ages out once
that many newer builds of its package have landed and it's older than `build_expiry_days`. Mirrored charts and images
are never aged out, because the manifests pin them by digest.

### Reads

Reads are granted on the repository to `reader_members`. Coarse members are the intended shape, since content security
comes from cosign verification rather than read denial:

- `principalSet://cloudresourcemanager.googleapis.com/organizations/<org number>/type/ServiceAccount` covers the node
  service accounts of every cluster.
- One
  `principalSet://iam.googleapis.com/projects/<number>/locations/global/workloadIdentityPools/<project>.svc.id.goog/*`
  per cluster project covers the flux and kyverno workload identities, which aren't service accounts.

For per-identity least privilege, pass each cluster's `registry_reader_members` output instead. It's deterministic from
the cluster's inputs, so you can list it before the cluster exists.

### Upgrading from a single publisher

Before one publisher per repo, the store had a single manifests publisher (`github.manifests` / `github.manifests_id`).
`moved` blocks carry that service account and its grants to the `flux-manifests` key in place, with the same account id
and email.

--8<-- "modules/artifact-store/README.md:tf-docs"
