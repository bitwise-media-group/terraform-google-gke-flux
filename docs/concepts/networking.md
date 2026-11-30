# Networking

The module creates no network. cloud-accounts owns the shared VPC, its subnet and secondary ranges, Cloud NAT, the
firewall rules, the delegated Cloud DNS zone and the `ingress` global static IP. The cluster joins that network and
references the rest by name.

## VPC-native on the shared-VPC subnet

The cluster is a shared-VPC service project's tenant. `network` takes self-links into the **host** project and the names
of the GKE secondary ranges on the subnet:

```hcl
network = {
  network             = "projects/<host project>/global/networks/<network>"
  subnetwork          = "projects/<host project>/regions/<region>/subnetworks/<subnet>"
  pods_range_name     = "<pods range>"
  services_range_name = "<services range>"
}
```

The cluster runs with `networking_mode = "VPC_NATIVE"`. Pods take addresses from the pods range and Services from the
services range, both by name, so they're routable in the VPC without an overlay. Nodes take the shared VPC's firewall
rules; the module has no firewall or security-group surface of its own.

`location` takes a region for a regional cluster or a zone for a zonal one. Moving between the two replaces the cluster.
`zones` narrows where nodes run, for cost control. Left empty, nodes run in every zone of the region, or in the
control-plane zone alone for a zonal cluster.

## Dataplane V2

`datapath_provider = "ADVANCED_DATAPATH"` selects Dataplane V2, GKE's built-in Cilium. It's the eBPF datapath and the
NetworkPolicy enforcer, with no Calico. GKE installs, runs and upgrades it, so there's no CNI release in Terraform, no
CNI cluster vars and nothing for flux to adopt.

The bootstrap `FluxInstance` is rendered with `cluster.type = gcp` and `cluster.networkPolicy = true`, so flux's own
controllers come up behind network policies from the first reconcile.

## Private nodes and Cloud NAT

Nodes never get public IPs (`enable_private_nodes = true`). Their egress goes through Cloud NAT on the shared VPC, which
cloud-accounts creates. The cluster needs that egress from the start: Sigstore for keyless verification, Let's Encrypt
for certificates and GitHub all live on the internet.

Pods reach Google APIs as their own Workload Identity, through the GKE metadata server. Every pool built by
`modules/node-pool` sets `workload_metadata_config.mode = "GKE_METADATA"`, so a pod never sees the node service account.
See [Identity & secrets](identity.md).

## The control-plane endpoint

By default the control-plane endpoint is public, so Terraform and helm can bootstrap from CI or a workstation without a
VPN path into the shared VPC. Two inputs close it down:

| Input                        | Default | Effect                                                                            |
| ---------------------------- | ------- | --------------------------------------------------------------------------------- |
| `master_authorized_networks` | `[]`    | CIDRs allowed to reach the public endpoint. Empty leaves it open to any address.  |
| `private_endpoint`           | `false` | Serve the endpoint privately only. Callers then need a route into the shared VPC. |

The empty default is a proof-of-concept posture. Constrain the endpoint as soon as you have a stable egress CIDR.

!!! warning "A private endpoint moves your Terraform too"

    With `private_endpoint = true`, the helm provider that installs the flux bootstrap has to reach the private
    address. Plan and apply from inside the VPC, or over a VPN into it.

The `endpoint` output is the control-plane IP, and `ca_certificate` its CA. The examples configure the helm provider
from them with a Google access token. Who can do what once connected is Google IAM plus Kubernetes RBAC: Google Groups
for RBAC (`rbac`) or [kubectl through dex](kubectl.md).

## The Gateway

The cluster enables the GKE Gateway controller (`gateway_api_config`, `CHANNEL_STANDARD`), which brings the `gke-l7-*`
GatewayClasses. The platform's gateway component builds the one Gateway every human-facing and webhook HTTPS route
attaches to. Its class is `gke-l7-global-external-managed`, a global external Application Load Balancer, which serves
from a **global** static IP.

```mermaid
flowchart LR
    client["client"] --> alb["global external<br/>Application Load Balancer"]
    ip["global static IP<br/>GATEWAY_ADDRESS_NAME"] -. "NamedAddress" .-> alb
    alb --> gw["Gateway<br/>PLATFORM_DOMAIN"]
    gw --> r1["HTTPRoute<br/>platform"]
    gw --> r2["HTTPRoute<br/>application"]
```

The gateway component attaches the address by name, through `spec.addresses` of type `NamedAddress`. The module
publishes the name as `GATEWAY_ADDRESS_NAME` and the IP as `GATEWAY_IP`.

The module has no private Gateway mode, and nothing like the internal load-balancer subnets of the EKS sibling.

### Gateway addresses

The address lives outside the Gateway's lifecycle. There are two ways to supply it:

- **Reserve it here** (`gateway.reserve_static_ip = true`, the default). The module creates a global address named
  `gateway.address_name`, defaulting to `<name>-gateway`. It sits in this root's state beside the cluster: replacing the
  cluster keeps it, but a `terraform destroy` of the root releases it.
- **Reference an existing one** (`reserve_static_ip = false` with `address_name`). The module only looks it up. This is
  the shape for cloud-accounts' `ingress` address, which it reserves beside the DNS zone, and the one
  [`examples/complete`](../getting-started/examples.md) uses.

With `reserve_static_ip = false` and no `address_name`, both cluster vars are empty and the `gateway` output is null.

## DNS

The delegated Cloud DNS zone (for example `patchy.example.com`) is created by cloud-accounts and delegated from its
parent once. The module only looks it up by `dns.zone_name`, in the cluster's project.

Setting `dns.zone_name` turns on the whole DNS and TLS surface:

- **The cluster vars.** `DNS_ZONE_NAME`, `DNS_DOMAIN` (the zone apex without its trailing dot), `PLATFORM_DOMAIN` and
  `ACME_EMAIL`. All four are empty without a zone.
- **external-dns**, which gets `roles/dns.admin` on the project to publish the Gateway's records into the zone.
- **cert-manager**, which gets the same role so its issuers can prove control of the zone to Let's Encrypt.
  `dns.acme_email` is required with a zone, for the ACME registration.

`PLATFORM_DOMAIN` is the zone apex unless `dns.host` narrows it to a sub-host. The platform's own hosts hang off it,
`dex.<PLATFORM_DOMAIN>` and `flux.<PLATFORM_DOMAIN>`, and `sso` requires a zone for that reason. The `dns` output
carries the zone name, the apex, the served host and the zone's name servers.

There's one zone, and it's public. The module has no private zone or split-horizon mode.

## Why DNS and TLS survive recreation

Nothing a client depends on lives in the cluster's lifecycle:

- **The zone and its delegation** live in cloud-accounts. Destroying a cluster never touches them, so the parent's NS
  records never need editing again.
- **The Gateway's address** is referenced by name (or reserved in this root), not allocated by the load balancer. A
  recreated cluster's Gateway comes up on the same IP, so external-dns records barely change.
- **Certificates** are reissued by cert-manager on the new cluster through the same zone and ACME account email.

You can destroy and recreate a cluster, and it serves the same domain with no manual steps. When the whole root is
disposable, reference an address that cloud-accounts owns rather than reserving one here.
