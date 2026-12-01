---
tags: [cli, checkpoint, gaia, mgmt-cli, nat, vpn, site-to-site]
validation: not-lab-verified
---
# 🔐 Check Point — 15 CLI workflows: objects, NAT, policy and site-to-site VPN

[🇬🇧 English](09-management-cli-vpn-lab.md) · [🇨🇴 Español](09-management-cli-vpn-lab.es.md) · [↩ Index](README.md)

**Scope:** Lab-only Check Point Quantum Security Management and two **already managed** Security Gateways (objects `CP-HQ-GW` and `CP-BR-GW`), Gaia R81.20/R82-family. HQ LAN `10.10.10.0/24`, branch LAN `10.20.20.0/24`; peer WAN IP examples `198.51.100.10` and `203.0.113.20` are **RFC 5737 documentation addresses, not public routable IPs**. Replace with real values. A management session must be established and **both gateway objects must already have the VPN blade enabled, valid peer IPs, working interfaces/topology, and IKE/IPsec settings supported on both ends**. Configure VPN domains and access policy centrally; Gaia routes are separate from domain-based VPN.

**Environment:** Run `mgmt_cli` from the **Management Server Expert shell** (not Gaia Clish); `-s id.txt` uses the session saved by `login`. Run route commands **on the appropriate Security Gateway in Gaia Clish**, not the Management Server. `publish` saves the management database; `install-policy` deploys an approved policy. No actual credentials or VPN PSK are included in Git.

**Safety:** No production execution without backups, review, real topology, permission, and version-specific `mgmt_cli --help` / API validation. These are example commands **not tested against a lab**. Some steps depend on an already prepared Security Management policy package `Standard` and access layer `Network` (replace their names).

## 1. Open a management session

**Purpose:** Start an authenticated session from the Management Server's Expert shell.

```bash
mgmt_cli login -r true > id.txt
```

- **Arguments / flags:** `login`: create API session; `-r true`: local management-root authorization (only when permitted); `>`: redirect sensitive session JSON to a local file.
- **Use case:** Use a protected temporary session file; never commit it to Git.
- **Verify:** `mgmt_cli show sessions -s id.txt`
- **Official reference:** https://sc1.checkpoint.com/documents/latest/APIs/

> Not lab-verified. Confirm context and privileges.

## 2. Create HQ network object

**Purpose:** Create the headquarters protected subnet in the management database.

```bash
mgmt_cli add network name "S2S-HQ-LAN" subnet 10.10.10.0 subnet-mask 255.255.255.0 -s id.txt
```

- **Arguments / flags:** `add network`: create object; `name`: unique identifier; `subnet/subnet-mask`: network; `-s`: existing session file.
- **Use case:** Reference HQ LAN in the VPN domain and rules.
- **Verify:** `mgmt_cli show network name S2S-HQ-LAN -s id.txt`
- **Official reference:** https://sc1.checkpoint.com/documents/latest/APIs/

> Not lab-verified. Confirm context and privileges.

## 3. Create branch network object

**Purpose:** Create the remote branch protected subnet object.

```bash
mgmt_cli add network name "S2S-BR-LAN" subnet 10.20.20.0 subnet-mask 255.255.255.0 -s id.txt
```

- **Arguments / flags:** `add network`: add a network; `subnet`: remote network; `subnet-mask`: mask; `-s`: session.
- **Use case:** Use branch subnet as remote encryption domain and destination.
- **Verify:** `mgmt_cli show network name S2S-BR-LAN -s id.txt`
- **Official reference:** https://sc1.checkpoint.com/documents/latest/APIs/

> Not lab-verified. Confirm context and privileges.

## 4. Create a network group

**Purpose:** Collect existing network objects into a reusable policy group.

```bash
mgmt_cli add group name "S2S-PROTECTED-NETS" members.1 "S2S-HQ-LAN" members.2 "S2S-BR-LAN" -s id.txt
```

- **Arguments / flags:** `add group`: create group; `members.1/.2`: first and second member; `-s`: session.
- **Use case / caution:** Use group for reporting, not as each peer's encryption domain (domains must stay site-specific).
- **Verify:** `mgmt_cli show group name S2S-PROTECTED-NETS -s id.txt`
- **Official reference:** https://sc1.checkpoint.com/documents/latest/APIs/

> Not lab-verified; check API schema and existing object/rule names.

## 5. Create an SNAT translation address object

**Purpose:** Create a single translated IPv4 host object for Hide NAT (closest analogue to a one-IP NAT pool).

```bash
mgmt_cli add host name "S2S-SNAT-IP" ip-address 198.51.100.50 -s id.txt
```

- **Arguments / flags:** `add host`: create an IP host; `name`: object name; `ip-address`: external SNAT IP; `-s`: session.
- **Use case / caution:** Use only with an IP truly assigned/routed by the ISP; documentation WAN IP is not usable.
- **Verify:** `mgmt_cli show host name S2S-SNAT-IP -s id.txt`
- **Official reference:** https://sc1.checkpoint.com/documents/latest/APIs/

> Not lab-verified; check API schema and existing object/rule names.

## 6. Create a manual Hide NAT rule

**Purpose:** Stage source Hide NAT for permitted internet-bound HQ traffic, using the new translation IP.

```bash
mgmt_cli add nat-rule package "Standard" position top original-source "S2S-HQ-LAN" original-destination "Any" original-service "Any" translated-source "S2S-SNAT-IP" translated-destination "Original" translated-service "Original" method hide -s id.txt
```

- **Arguments / flags:** `add nat-rule`: NAT rule; `package`: policy package; `position top`: priority; `original-*`: match; `translated-*`: result; `method hide`: PAT/Hide NAT; `-s`: session.
- **Use case / caution:** **Important:** Scope this example to actual internet egress: as written it can overlap VPN flows. Add an appropriate no-NAT exemption above it or narrow the destination before enabling. Do not deploy unchanged.
- **Verify:** `mgmt_cli show nat-rulebase package Standard -s id.txt`
- **Official reference:** https://sc1.checkpoint.com/documents/latest/APIs/

> Not lab-verified; check API schema and existing object/rule names.

## 7. Inspect both existing VPN gateway objects

**Purpose:** Confirm managed gateway objects already exist, with correct topology, VPN blade and peer-facing interface IPs.

```bash
mgmt_cli show simple-gateway name "CP-HQ-GW" details-level full -s id.txt
mgmt_cli show simple-gateway name "CP-BR-GW" details-level full -s id.txt
```

- **Arguments / flags:** `show simple-gateway`: inspect manager object; `name`: exact object name; `details-level full`: expanded settings; `-s`: session.
- **Use case / caution:** If gateways are clusters, use the matching cluster API instead of simple-gateway. Validate topology/link-selection separately.
- **Verify:** `mgmt_cli show gateways-and-servers -s id.txt`
- **Official reference:** https://sc1.checkpoint.com/documents/latest/APIs/

> Not lab-verified; gateway topology and Management API version affect support.

## 8. Set HQ VPN encryption domain

**Purpose:** Assign HQ protected network as manually defined VPN domain on HQ Security Gateway object.

```bash
mgmt_cli set simple-gateway name "CP-HQ-GW" vpn true vpn-settings.vpn-domain-type manual vpn-settings.vpn-domain "S2S-HQ-LAN" -s id.txt
```

- **Arguments / flags:** `set simple-gateway`: edit existing gateway; `vpn true`: enable VPN blade property; `vpn-settings.vpn-domain-type manual`: manually defined domain; `vpn-settings.vpn-domain`: subnet object; `-s`: session.
- **Use case / caution:** Do not replace existing encryption domains without analyzing all other VPN communities and gateway topology.
- **Verify:** `mgmt_cli show simple-gateway name CP-HQ-GW details-level full -s id.txt`
- **Official reference:** https://sc1.checkpoint.com/documents/latest/APIs/

> Not lab-verified; gateway topology and Management API version affect support.

## 9. Set branch VPN encryption domain

**Purpose:** Assign branch subnet as its own remote encryption domain.

```bash
mgmt_cli set simple-gateway name "CP-BR-GW" vpn true vpn-settings.vpn-domain-type manual vpn-settings.vpn-domain "S2S-BR-LAN" -s id.txt
```

- **Arguments / flags:** `name`: existing branch gateway object; `vpn true`: VPN enabled; `vpn-domain-type manual`: explicit domain; `vpn-domain`: remote network object; `-s`: session.
- **Use case / caution:** Each gateway encrypts traffic for its own domain, not the combined HQ-and-branch group.
- **Verify:** `mgmt_cli show simple-gateway name CP-BR-GW details-level full -s id.txt`
- **Official reference:** https://sc1.checkpoint.com/documents/latest/APIs/

> Not lab-verified; gateway topology and Management API version affect support.

## 10. Create a meshed site-to-site VPN community

**Purpose:** Create a VPN community containing both managed Check Point gateway objects.

```bash
mgmt_cli add vpn-community-meshed name "S2S-HQ-BR" gateways '["CP-HQ-GW","CP-BR-GW"]' -s id.txt
```

- **Arguments / flags:** `add vpn-community-meshed`: create encrypted mesh; `gateways`: JSON-style list of object names; `-s`: session.
- **Use case / caution:** Validate IKEv2/ESP encryption suites, certificate/PSK choice, trusted certificates, permanent tunnels, topology and NAT exclusion on your actual Management version; defaults are not a complete security design.
- **Verify:** `mgmt_cli show vpn-community-meshed name S2S-HQ-BR -s id.txt`
- **Official reference:** https://sc1.checkpoint.com/documents/latest/APIs/

> Not lab-verified; validate rules, implied access and VPN community settings.

## 11. Create HQ-to-branch access rule

**Purpose:** Permit a narrowly scoped HTTPS connection initiated from HQ to branch in the VPN community.

```bash
mgmt_cli add access-rule layer "Network" position top name "S2S-HQ-TO-BR" source "S2S-HQ-LAN" destination "S2S-BR-LAN" service "https" action "Accept" vpn "S2S-HQ-BR" track.type "Log" -s id.txt
```

- **Arguments / flags:** `layer`: access layer; `position top`: precedence; `source/destination`: network objects; `service`: allowed service; `action Accept`: permit; `vpn`: VPN community match; `track.type Log`: log; `-s`: session.
- **Use case / caution:** Review access layer, HTTPS object naming, implied rules, and existing rules so this policy does not override restrictions.
- **Verify:** `mgmt_cli show access-rulebase name Network details-level standard -s id.txt`
- **Official reference:** https://sc1.checkpoint.com/documents/latest/APIs/

> Not lab-verified; validate rules, implied access and VPN community settings.

## 12. Create branch-to-HQ access rule

**Purpose:** Permit new branch-initiated HTTPS sessions; return traffic for established sessions is stateful.

```bash
mgmt_cli add access-rule layer "Network" position top name "S2S-BR-TO-HQ" source "S2S-BR-LAN" destination "S2S-HQ-LAN" service "https" action "Accept" vpn "S2S-HQ-BR" track.type "Log" -s id.txt
```

- **Arguments / flags:** `source/destination`: reversed; `vpn`: community; `service https`: constrained; `action Accept`: allow; `track.type Log`: log; `-s`: session.
- **Use case / caution:** Use only when new connections must be initiated from the branch; do not duplicate solely for return packets.
- **Verify:** `mgmt_cli show access-rulebase name Network -s id.txt`
- **Official reference:** https://sc1.checkpoint.com/documents/latest/APIs/

> Not lab-verified; validate rules, implied access and VPN community settings.

## 13. Add an optional Gaia static route to the WAN peer

**Purpose:** Demonstrate optional underlay routing towards the peer public WAN, **not a route to the protected remote subnet**.

```bash
set static-route 203.0.113.20/32 nexthop gateway address 198.51.100.1 on
show route static
save config
```

- **Arguments / flags:** `set static-route`: Gaia Clish; `203.0.113.20/32`: example peer WAN; `nexthop gateway address`: reachable ISP router; `on`: enable; `show route static`: inspect; `save config`: persist.
- **Use case / caution:** Run on HQ Security Gateway's Gaia Clish only if its default/underlay routing does not already reach the peer. Policy-based/domain-based VPN normally does not require a static route to remote LAN; VTI route-based VPN has a different design.
- **Verify:** `show route static`
- **Official reference:** https://sc1.checkpoint.com/documents/R81.20/WebAdminGuides/EN/CP_R81.20_Gaia_AdminGuide/Content/Topics-GAG/IPv4-Static-Routes-Gaia-Clish.htm

> Not lab-verified; validate release and change impact.

## 14. Publish approved management changes

**Purpose:** Save object, NAT, community and access-rule changes to the Security Management database.

```bash
mgmt_cli publish -s id.txt
```

- **Arguments / flags:** `publish`: publish API session; `-s id.txt`: session with staged changes; does not itself install policy.
- **Use case / caution:** Review all pending session changes first, especially NAT ordering and VPN domain changes; publishing affects shared management database.
- **Verify:** `mgmt_cli show vpn-community-meshed name S2S-HQ-BR -s id.txt`
- **Official reference:** https://sc1.checkpoint.com/documents/latest/APIs/

> Not lab-verified; validate release and change impact.

## 15. Install policy to reviewed gateways

**Purpose:** Deploy the reviewed access/NAT/VPN policy package to both managed gateways after publishing.

```bash
mgmt_cli install-policy policy-package "Standard" targets.1 "CP-HQ-GW" targets.2 "CP-BR-GW" access true threat-prevention false -s id.txt
```

- **Arguments / flags:** `install-policy`: deployment; `policy-package`: existing package; `targets.1/.2`: gateway names; `access true`: access policy; `threat-prevention false`: skip TP; `-s`: session.
- **Use case / caution:** Verify installation task succeeds, IKE SAs and VPN traffic on both gateways; inspect NAT exemptions and logs. Finish with `mgmt_cli logout -s id.txt` and securely remove id.txt. Never use sample WAN or NAT public IPs in production.
- **Verify:** `mgmt_cli show tasks -s id.txt`
- **Official reference:** https://sc1.checkpoint.com/documents/latest/APIs/

> Not lab-verified; validate release and change impact.

