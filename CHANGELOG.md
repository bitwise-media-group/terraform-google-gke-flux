# Changelog

## [0.1.2](https://github.com/bitwise-media-group/terraform-google-gke-flux/compare/v0.1.1...v0.1.2) (2026-12-25)


### Bug Fixes

* **deps:** update bitwise-media-group/github-workflows action to v8.5.1 ([#77](https://github.com/bitwise-media-group/terraform-google-gke-flux/issues/77)) ([06e7edf](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/06e7edf1f9b524574f181a4d9164f5479d2d5186))
* **deps:** update bitwise-media-group/github-workflows action to v9 ([#85](https://github.com/bitwise-media-group/terraform-google-gke-flux/issues/85)) ([f5b523c](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/f5b523c759c97178a7f084ba557099cc03ce690b))

## [0.1.1](https://github.com/bitwise-media-group/terraform-google-gke-flux/compare/v0.1.0...v0.1.1) (2026-11-30)


### Bug Fixes

* upgrade local-chart releases when their chart changes ([8a3c0d0](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/8a3c0d09385b193d078f8731c30aa0a41569c714))

## 0.1.0 (2026-11-30)


### ⚠ BREAKING CHANGES

* **application:** modules/application reconciles its seed on every apply. An application image must stop shipping flux/ copies of the <name>-manifests ResourceSetInputProvider and ResourceSet before the module is bumped, or the image's Kustomization and terraform fight over them. image.channel = "stable" with image.semver is now rejected.
* staging is no longer a channel; promotion_environment, signed_identity_subjects.manifests_edge and manifest_publishers[*].subjects are removed, publishers are no longer impersonable from release tags or the promotion environment, and signed_identity_subjects.manifests now admits the release workflow on main of every github.manifest_signers repo rather than the platform repo's publish workflow on release tags.
* **flux:** a cluster on the edge, staging or stable channel now follows the newest immutable build (edge: <base>-edge.<ts>.g<commit>, staging: X.Y.Z-staging.<ts>.g<commit>, stable: vX.Y.Z) instead of a moving channel tag, so the platform manifests must publish builds in that shape before clusters take this version, and their flux component must apply the same ref patch.
* **artifact-store:** tagged manifest images outside the newest 20 of their package, older than 30 days and carrying no v* tag are now deleted; publishers must push immutable channel builds rather than moving the edge, staging and stable tags.
* **artifact-store:** github.manifests and github.manifests_id are replaced by github.platform and github.manifest_publishers (set manifest_publishers = { flux-manifests = { repository_id = <old manifests_id>, paths = ["manifests/*"] } }), and the manifest_publisher output is replaced by manifest_publishers["flux-manifests"]. moved blocks carry the existing service account, its WIF members, repository grant and KMS grants to the flux-manifests key in place; the platform publisher keeps its account id and email, so GCP_MANIFEST_PUBLISHER_SA does not change.
* the patchy and stack_components inputs and workload_identity.patchy_egress_broker are removed (patchy's settings now ride application_vars from patchy-app-manifests' modules/google), along with the STACK_COMPONENTS, PATCHY_DOMAIN, AGENT_HARNESSES, PATCHY_EVALUATION and CLAUDE_* cluster vars; sso.clients accepts flux-web and the kubectl client only. modules/secrets is renamed modules/sso-secrets and creates only the dex-<id>-<field> connector containers (stack_components, agent_harnesses and claude_provider are gone). modules/scc-notifications and examples/scc-notifications moved to patchy-app-manifests. flux-manifests >= 4.0.0 is required.
* the region variable is replaced by location; pass a region for a regional cluster or a zone for a zonal one.
* requires flux-manifests >= 3.0.0, whose artifact ships the aws/google/common trees; the old single ./stack entrypoint no longer exists there. Clusters applying this version sync sync.path "google" -- pin flux.sync.path explicitly only to override the tree.
* **sso:** sso.connectors (map) is replaced by sso.connector (a single object; id optional, defaulting to type) in the root module, examples/complete, and modules/secrets, and sso.client_rotation (map(number)) is replaced by sso.clients (map(object({ version = number }))).
* **secrets:** take the cluster module's sso value verbatim

### Features

* accept a zone as the cluster location ([d217b17](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/d217b173ff05f55ae72942d6ba8aefb5e2922ab8))
* add a managed OpenTelemetry (Preview) pilot toggle ([4bcc7f3](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/4bcc7f3c380917596460165437c93b531da624de))
* add a secret_sync toggle for Secret Manager CSI and Integrated Secret Sync ([7e10f18](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/7e10f189b496214f14363459fcaf6654b1386399))
* add claude model-provider surface as CLAUDE_* cluster vars ([31ff37f](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/31ff37f9d8d171c2c57a110d636118d37fdb3f0f))
* add edge release channel for dev clusters tracking trunk ([0bf3f99](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/0bf3f993ea11a290597c9186a462bcffb85569ab))
* add Google Groups for RBAC toggle ([be09d5b](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/be09d5b28f4917e95277e53fd3238246697fa44e))
* add KMS signing mode alongside keyless cosign verification ([3073f50](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/3073f501a2404a26e3b2eec0a6544dd915eb685b))
* add secrets submodule owning the secret-sync contract ([e80f4a9](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/e80f4a988826dbff791d1e20096721d29c64d817))
* allow electing kube-prometheus-stack and auth-proxy ([350dd01](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/350dd01b2786884a035f0121e829a5c4e74669b5))
* **application:** follow a channel's newest immutable build ([0017f2c](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/0017f2c81c64937def959dc46925b0fcb4ff7ca1))
* **application:** keep the seed under terraform and let semver bound edge ([b88fe2d](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/b88fe2d317c8958004e933797491c2c167c4938c))
* **artifact-store:** channels as immutable builds; age out old builds ([9ba80a7](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/9ba80a7623fc88a04a49c1ed561c850d0cadc5ab))
* **artifact-store:** one manifest publisher per repo ([62cbb96](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/62cbb96eb959003549f84701826ee1464d712423))
* build the system pool through modules/node-pool and add node_pools ([bb55fdf](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/bb55fdfece2199ac983b4e9060a39e106af1dbec))
* drop the staging channel and trust the release workflow on main ([8edae7d](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/8edae7de970b0d513c32e97c055ea920c83a9f5e))
* expose node facts on application_target ([1a15864](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/1a158643f3a0109eb0aa692050374f4256b7bbbb))
* **flux-operator:** add a web config secret knob for the status UI ([324017a](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/324017a40ea331ef6134aec3fbb171201d9000e1))
* **flux-operator:** demote the flux releases to bootstrap-only ([0aa74f7](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/0aa74f723477f0ff4ad4ac8eaa1b407c8ebf2403))
* **flux:** publish COSIGN_PUBLIC_KEY for the manifests' keyed verifies ([b68c5d2](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/b68c5d25729f91eb25fd99ee31f56ace6aef8a91))
* **flux:** sync the release channel's newest immutable build ([b63a324](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/b63a324a76f2c1930ac8f7371087b323ea3ffff0))
* generate per-cluster SSO client pairs and export the stack contract ([0018d45](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/0018d4554956a7561a70100b62a27e3547a14025))
* GKE cluster, artifact store and flux-operator bootstrap ([fc216c3](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/fc216c3945f8b3a6836e210e824aa77f3ab5fb37))
* **kms-signing-key:** add cosign signing key module ([b46c086](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/b46c086e8c4467d44f1c40915c5887fc6859665d))
* **node-pool:** add standalone node pool module ([03ff604](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/03ff604a512e7c5783100ab13a36a1424a6835bb))
* **patchy:** add the evaluation-controller toggle ([b75f0e2](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/b75f0e221600260855885181ba11728b89bf7386))
* platform election, application seeds and standalone application module ([5690292](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/5690292e74c82b4735bb66bad2ad331a01fc0e22))
* **rbac:** add an admins subject group published as RBAC_GROUP_ADMINS ([790a620](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/790a620da7a7358d2585ffef43beafb085682ade))
* **scc-notifications:** forward SCC findings to patchy ([701ce4a](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/701ce4a17c2fb4c18cbc173d1e5d2c31071c1db4))
* **secrets:** enable rotation on the Secret Manager sync add-on ([30b7918](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/30b7918f79f9fef790e61f10ed7eb52a6fe8c4e1))
* **sso-secrets:** optional user-managed replica locations ([5b80ee5](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/5b80ee5a7347b67c2fc453b669550e727ed8d131))
* **sso:** declare a single connector object with native config types ([e9a53b3](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/e9a53b3d56d9e6520af69a0ef8170ca6fd07f1e8))
* **sso:** support arbitrary dex connectors via sso.connectors ([5144f59](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/5144f59837cd10d6d58e67df53d9de19015e0c43))
* sync the per-cloud google manifests tree ([a367152](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/a3671528e6fe100e2d21f812c40ab475b1131155))


### Bug Fixes

* **application:** namespace the seed ResourceSet's FluxInstance dependency ([ddc4be2](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/ddc4be2df68bf7e24f59d7bb646e5a440a79b204))
* **application:** reference the manifest image by tag, not digest ([62f8678](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/62f8678701e827c95b9c34f4358bceb62f8a1ddf))
* **deps:** update bitwise-media-group/github-workflows action to v6.2.0 ([#19](https://github.com/bitwise-media-group/terraform-google-gke-flux/issues/19)) ([28e33f6](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/28e33f6c1301c5f551f086e96b1e16d4dd754ecf))
* **deps:** update bitwise-media-group/github-workflows action to v6.3.0 ([#31](https://github.com/bitwise-media-group/terraform-google-gke-flux/issues/31)) ([bd38ae9](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/bd38ae9bc73ca7a976d18f109bc8ba0114ba79b0))
* **deps:** update bitwise-media-group/github-workflows action to v7.0.1 ([#36](https://github.com/bitwise-media-group/terraform-google-gke-flux/issues/36)) ([c8acec0](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/c8acec0fd347290390839117654edb868cd28e15))
* **deps:** update bitwise-media-group/github-workflows action to v8 ([#37](https://github.com/bitwise-media-group/terraform-google-gke-flux/issues/37)) ([775d32f](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/775d32fc731c69b133d40f342cd497a831b28830))
* **deps:** update bitwise-media-group/github-workflows action to v8.0.1 ([#40](https://github.com/bitwise-media-group/terraform-google-gke-flux/issues/40)) ([761bf32](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/761bf32b6a9968315f9066b4a734cf7242f0cb8b))
* **deps:** update bitwise-media-group/github-workflows action to v8.1.0 ([#46](https://github.com/bitwise-media-group/terraform-google-gke-flux/issues/46)) ([8585e08](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/8585e0873529a86b0b85dfc00eb17fb04583d020))
* **deps:** update bitwise-media-group/github-workflows action to v8.1.1 ([#48](https://github.com/bitwise-media-group/terraform-google-gke-flux/issues/48)) ([5641308](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/5641308bbec074febd1135e088471cefecfd0a71))
* **deps:** update bitwise-media-group/github-workflows action to v8.3.0 ([#54](https://github.com/bitwise-media-group/terraform-google-gke-flux/issues/54)) ([add12fa](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/add12fa444d60eb4e62c99c41163b9a40a364e99))
* **deps:** update bitwise-media-group/github-workflows action to v8.4.0 ([#63](https://github.com/bitwise-media-group/terraform-google-gke-flux/issues/63)) ([cad3bce](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/cad3bce1b155d75feecfc1dec841088a37d7a331))
* **deps:** update bitwise-media-group/github-workflows action to v8.5.0 ([#66](https://github.com/bitwise-media-group/terraform-google-gke-flux/issues/66)) ([d98ed39](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/d98ed396958a5a692cc54549bb6c54687b380efd))
* **flux-operator:** ensure namespace exists before output ([7e9a5d0](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/7e9a5d033423592735cef6feb53dfc0ef753ed8b))
* **flux-operator:** gate off chart digest tracking at bootstrap ([92b90b2](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/92b90b2e739631895d6ccad07cf2da3aa8ab3932))
* **flux-operator:** substitute cluster-vars into the sync Kustomization ([53157ee](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/53157ee141eb55b4cdd32964c6db1837dcae7925))
* leave node_locations unset when zones is empty ([354c968](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/354c968730292bb4e39bd11c2d65201a16722e22))
* reserve the karpenter, kube-prometheus-stack and auth-proxy names ([c75f576](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/c75f576c5d085e5e29ee7ae8fc64ea093cde1b6f))
* **scc-notifications:** generate SCC notification agent before granting it ([331937d](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/331937deba09ef12967760328a05677d668040c7))
* survive first-cluster bootstrap in locked-down projects ([96aaf4b](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/96aaf4b5b263ad80e71254deac49a5ffd9d7d3cf))


### Code Refactoring

* **secrets:** take the cluster module's sso value verbatim ([13d00fb](https://github.com/bitwise-media-group/terraform-google-gke-flux/commit/13d00fbb812ef40e2a4a8c0902a009ba45c3a7d6))
