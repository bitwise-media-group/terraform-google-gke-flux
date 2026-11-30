# kms-signing-key

An asymmetric Cloud KMS key for **cosign signing** of platform artifacts. Use it only in KMS signing mode. Keyless
signing (the default) needs no key at all. See [Registry & signing](../concepts/supply-chain.md).

```hcl
module "signing_key" {
  source = "git::https://github.com/bitwise-media-group/terraform-google-gke-flux.git//modules/kms-signing-key?ref=vX.Y.Z"

  project = "o-security-1a2b" # a foundation project, not an app project
  verifier_members = [
    "principalSet://cloudresourcemanager.googleapis.com/organizations/<org number>/type/ServiceAccount",
  ]
}

module "store" {
  source               = "git::https://github.com/bitwise-media-group/terraform-google-gke-flux.git//modules/artifact-store?ref=vX.Y.Z"
  signing_kms_key_name = module.signing_key.key_name # grants the publishers signerVerifier
  # ...
}

module "cluster" {
  source          = "git::https://github.com/bitwise-media-group/terraform-google-gke-flux.git?ref=vX.Y.Z"
  signed_identity = { kms_key_name = module.signing_key.key_name } # selects KMS verification
  # ...
}
```

Publishers sign with `cosign sign --key gcpkms://<key resource name>`, which is the `cosign_key_ref` output. Verifiers
only ever need the public half.

## What it creates

- A key ring and a crypto key, both named `name` (default `platform-artifact-signing`), in `location` (default
  `global`).
- The key has purpose `ASYMMETRIC_SIGN` and a cosign-supported `algorithm` (default `EC_SIGN_P256_SHA256`, which is
  ECDSA P-256 / SHA-256, cosign's own default). Both are fixed once the key exists: an `ENCRYPT_DECRYPT` key, the KMS
  default, can't sign at all. `EC_SIGN_SECP256K1_SHA256` is refused, because sigstore doesn't accept it.
- `protection_level` is `SOFTWARE` by default. `HSM` needs a location that offers it, which `global` doesn't.
- The public key, exported as `public_key_pem` for offline verification (`cosign verify --key cosign.pub`).

## How it works

### It lives in its own module

**The signing identity has to outlive every store and cluster.** Artifacts that are already published verify against
this key forever. So its lifecycle is deliberately separate from the infrastructure that signs with it or verifies
against it. Apply it from a durable root.

Each signing identity gets a key ring of its own. Cloud KMS never deletes key rings or key names, so a dedicated ring
keeps that permanence self-contained.

### The grants

Cloud KMS IAM is additive and key-scoped, so there's no key policy to own. The module only adds members:

| Grant                                                     | To                 | Why                                                                                                       |
| --------------------------------------------------------- | ------------------ | --------------------------------------------------------------------------------------------------------- |
| `roles/cloudkms.signerVerifier`, `roles/cloudkms.viewer`  | `signer_members`   | Signers managed outside the artifact store. The store grants its own publishers, so this is usually empty |
| `roles/cloudkms.publicKeyViewer`, `roles/cloudkms.viewer` | `verifier_members` | Verification isn't a privilege. Coarse principal sets let a new cluster project onboard without an edit   |

Pass coarse members to `verifier_members`, as you do for the artifact store's `reader_members`: the org-wide service
account set, or a cluster project's whole workload identity pool. The grant can never sign.

The cluster module also grants kyverno's controllers `roles/cloudkms.verifier` and `roles/cloudkms.viewer` on the key in
KMS mode, so they can resolve it at admission time.

### No rotation, maximum destroy window

There's deliberately no automatic rotation. Cloud KMS can't rotate asymmetric keys, and rotating a signing key changes
the signing identity. It means a new key, re-signing everything, and re-pointing every verifier, coordinated by people.

For the same reason `destroy_scheduled_days` defaults to 120, the Cloud KMS maximum. A destroyed key version stays
restorable for that long. Destroying the key permanently breaks verification of everything it ever signed.

--8<-- "modules/kms-signing-key/README.md:tf-docs"
