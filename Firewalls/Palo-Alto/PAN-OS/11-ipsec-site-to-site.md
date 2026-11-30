---
tags: [cli, palo-alto-networks, pan-os, ipsec, vpn, site-to-site]
validation: not-lab-verified
---
# 🔐 PAN-OS IPsec Site-to-Site VPN — Complete CLI Configuration

[🇬🇧 English](11-ipsec-site-to-site.md) · [🇨🇴 Español](11-ipsec-site-to-site.es.md) · [↩ PAN-OS](README.md)

**Reference:** standalone PAN-OS NGFW with a legacy virtual router (`default`), local vsys, IKEv2 and route-based VPN. HQ WAN `ethernet1/1` = `198.51.100.10`, LAN `ethernet1/2` = `10.10.10.0/24`; branch WAN = `203.0.113.20`, LAN = `10.20.20.0/24`. WAN addresses are RFC 5737 documentation-only, **not routable on the internet**. Use real WAN IPs, existing WAN/LAN Layer3 interfaces, peer accessibility and correct virtual routers/zones. Do not modify production without reviewed backups and change control.

**Execution:** enter `configure` once on the HQ firewall, then run the `set` commands for Steps 1–13 in order. Check candidate values with `show ... | match ...`; only commit after review. These snippets illustrate **the HQ side**, with a **branch-side mirror checklist and reciprocal commands** at the end. A command-level example may need adjustment by PAN-OS version. Filters use PAN-OS `| match` or `| except`, **not Linux `grep` or Cisco `include`**.

## 1. Create HQ address object

- **Purpose:** Create the headquarters LAN network object in the appropriate vsys.
- **Command (configuration mode):**

```text
set address S2S-HQ-LAN ip-netmask 10.10.10.0/24
```

- **Arguments / flags:** `set address`: address object; `S2S-HQ-LAN`: identifier; `ip-netmask`: prefix.
- **Use case:** Use this object as source in the HQ-to-branch security policy.
- **Candidate check:** `show address S2S-HQ-LAN` (configuration mode; optionally `show | match S2S-` for a focused text filter).
- **Official reference:** https://docs.paloaltonetworks.com/network-security/ipsec-vpn/administration/site-to-site-vpn-quick-configs/site-to-site-vpn-with-static-routing

> Pending lab validation. No commit at this step.

## 2. Create branch address object

- **Purpose:** Create the remote branch LAN object for VPN policies.
- **Command (configuration mode):**

```text
set address S2S-BR-LAN ip-netmask 10.20.20.0/24
```

- **Arguments / flags:** `set address`: create address; `S2S-BR-LAN`: object name; `ip-netmask`: remote subnet.
- **Use case:** Reference the branch network as destination for outbound sessions.
- **Candidate check:** `show address S2S-BR-LAN` (configuration mode; optionally `show | match S2S-` for a focused text filter).
- **Official reference:** https://docs.paloaltonetworks.com/network-security/ipsec-vpn/administration/site-to-site-vpn-quick-configs/site-to-site-vpn-with-static-routing

> Pending lab validation. No commit at this step.


## 3. Create and populate trust LAN zone

- **Purpose:** Associate the existing Layer3 LAN interface with a trust zone.

```text
set zone S2S-TRUST network layer3 ethernet1/2
```

- **Arguments / flags:** `zone S2S-TRUST`: zone name; `network layer3`: Layer3 membership; `ethernet1/2`: LAN port.
- **Use case:** Control traffic coming from the local protected subnet.
- **Candidate check:** `show zone S2S-TRUST`; filter `show | match S2S-` (PAN-OS `match`, not `grep`).
- **Caution:** Check if interfaces already belong to another zone; moving them can alter traffic.
- **Official reference:** https://docs.paloaltonetworks.com/ngfw/getting-started/segment-your-network-using-interfaces-and-zones/configure-interfaces-and-zones-on-the-ngfw

> Not lab-verified.

## 4. Create VPN zone and add tunnel interface

- **Purpose:** Create the dedicated VPN security zone and associate the logical tunnel.

```text
set zone S2S-VPN network layer3 tunnel.1
```

- **Arguments / flags:** `zone S2S-VPN`: VPN zone; `network layer3`: interface membership; `tunnel.1`: logical tunnel.
- **Use case:** Use distinct LAN/VPN zones for outbound/inbound security policies.
- **Candidate check:** `show zone S2S-VPN`; filter `show | match S2S-` (PAN-OS `match`, not `grep`).
- **Caution:** Check if interfaces already belong to another zone; moving them can alter traffic.
- **Official reference:** https://docs.paloaltonetworks.com/ngfw/getting-started/segment-your-network-using-interfaces-and-zones/configure-interfaces-and-zones-on-the-ngfw

> Not lab-verified.

## 5. Create the logical tunnel interface

- **Purpose:** Define a route-based tunnel interface for the IPSec VPN.

```text
set network interface tunnel units tunnel.1
```

- **Arguments / flags:** `network interface tunnel`: tunnel interface hierarchy; `units tunnel.1`: tunnel number.
- **Use case:** Use the interface as the next hop in the static route; an IP on tunnel.1 is optional for this static route example.
- **Candidate check:** `show network interface tunnel` (narrow using `| match tunnel.1` if supported in current CLI context).
- **Caution:** Classic `virtual-router` is used in this lab; PAN-OS Advanced Routing Engine uses different CLI paths.
- **Official reference:** https://docs.paloaltonetworks.com/network-security/ipsec-vpn/administration/site-to-site-vpn-quick-configs/site-to-site-vpn-with-static-routing

> Not lab-verified.

## 6. Add tunnel interface to virtual router

- **Purpose:** Attach tunnel.1 to the existing classic virtual router.

```text
set network virtual-router default interface tunnel.1
```

- **Arguments / flags:** `virtual-router default`: example VR; `interface tunnel.1`: participate in routing.
- **Use case:** Allow route installation toward the remote branch through tunnel.1.
- **Candidate check:** `show network virtual-router default` (narrow using `| match tunnel.1` if supported in current CLI context).
- **Caution:** Classic `virtual-router` is used in this lab; PAN-OS Advanced Routing Engine uses different CLI paths.
- **Official reference:** https://docs.paloaltonetworks.com/network-security/ipsec-vpn/administration/site-to-site-vpn-quick-configs/site-to-site-vpn-with-static-routing

> Not lab-verified.

## 7. Define IKEv2 phase-1 crypto profile

- **Purpose:** Create a named IKE phase-1 encryption/integrity/DH proposal.

```text
set network ike crypto-profiles ike-crypto-profiles S2S-IKE encryption aes-256-cbc
set network ike crypto-profiles ike-crypto-profiles S2S-IKE hash sha256
set network ike crypto-profiles ike-crypto-profiles S2S-IKE dh-group group14
set network ike crypto-profiles ike-crypto-profiles S2S-IKE lifetime hours 8
```

- **Arguments / flags:** `encryption`: AES-256-CBC; `hash`: SHA-256; `dh-group`: group14; `lifetime hours 8`: SA lifetime.
- **Use case:** Negotiate compatible parameters on both IPsec peers.
- **Candidate check:** `show network ike crypto-profiles ike-crypto-profiles S2S-IKE`; `show | match S2S-` is a text filter, not proof of negotiation.
- **Caution:** Every peer must agree on IKE and ESP proposals; confirm syntax with `?` for your PAN-OS version.
- **Official reference:** https://docs.paloaltonetworks.com/network-security/ipsec-vpn/administration/set-up-site-to-site-vpn

> Not lab-verified.

## 8. Define IPsec phase-2 crypto profile

- **Purpose:** Specify ESP encryption, integrity, PFS group and tunnel SA lifetime.

```text
set network ike crypto-profiles ipsec-crypto-profiles S2S-ESP esp encryption aes-256-cbc
set network ike crypto-profiles ipsec-crypto-profiles S2S-ESP esp authentication sha256
set network ike crypto-profiles ipsec-crypto-profiles S2S-ESP dh-group group14
set network ike crypto-profiles ipsec-crypto-profiles S2S-ESP lifetime hours 1
```

- **Arguments / flags:** `esp encryption`: AES-256-CBC; `esp authentication`: SHA-256; `dh-group`: PFS group14; `lifetime`: hours.
- **Use case:** Match the branch phase-2 parameters to prevent tunnel negotiation failures.
- **Candidate check:** `show network ike crypto-profiles ipsec-crypto-profiles S2S-ESP`; `show | match S2S-` is a text filter, not proof of negotiation.
- **Caution:** Every peer must agree on IKE and ESP proposals; confirm syntax with `?` for your PAN-OS version.
- **Official reference:** https://docs.paloaltonetworks.com/network-security/ipsec-vpn/administration/set-up-site-to-site-vpn

> Not lab-verified.

## 9. Configure HQ IKEv2 peer gateway

- **Purpose:** Define IKEv2 authentication, local WAN, remote peer and crypto profile.

```text
set network ike gateway S2S-BRANCH authentication pre-shared-key key REPLACE_WITH_PRIVATE_STRONG_PSK
set network ike gateway S2S-BRANCH local-address interface ethernet1/1
set network ike gateway S2S-BRANCH local-address ip 198.51.100.10
set network ike gateway S2S-BRANCH peer-address ip 203.0.113.20
set network ike gateway S2S-BRANCH protocol ikev2 ike-crypto-profile S2S-IKE
```

- **Arguments / flags:** `authentication pre-shared-key key`: shared secret; `local-address`: outgoing interface/IP; `peer-address`: remote WAN; `protocol ikev2`: IKEv2 profile.
- **Use case:** Establish IKE SA to the branch using matching peer PSK and profile.
- **Candidate check:** `show network ike gateway S2S-BRANCH`; filter `show | match S2S-` for selected configuration lines.
- **Caution:** The PSK is a nonsecret placeholder. Never commit a real PSK to Git or paste unreviewed configurations; local/remote IPs must be reachable.
- **Official reference:** https://docs.paloaltonetworks.com/network-security/ipsec-vpn/administration/set-up-site-to-site-vpn

> Not lab-verified.

## 10. Create route-based IPsec tunnel

- **Purpose:** Bind logical tunnel.1 to the configured IKE gateway and ESP profile.

```text
set network tunnel ipsec S2S-IPSEC tunnel-interface tunnel.1
set network tunnel ipsec S2S-IPSEC auto-key ike-gateway S2S-BRANCH
set network tunnel ipsec S2S-IPSEC auto-key ipsec-crypto-profile S2S-ESP
```

- **Arguments / flags:** `tunnel-interface`: logical interface; `auto-key ike-gateway`: IKE peer; `ipsec-crypto-profile`: ESP suite.
- **Use case:** Carry packets matching routing and security policies over the VPN.
- **Candidate check:** `show network tunnel ipsec S2S-IPSEC`; filter `show | match S2S-` for selected configuration lines.
- **Caution:** The PSK is a nonsecret placeholder. Never commit a real PSK to Git or paste unreviewed configurations; local/remote IPs must be reachable.
- **Official reference:** https://docs.paloaltonetworks.com/network-security/ipsec-vpn/administration/set-up-site-to-site-vpn

> Not lab-verified.

## 11. Install static route to branch network

- **Purpose:** Send branch LAN traffic through tunnel.1 on the classic default virtual router.

```text
set network virtual-router default routing-table ip static-route S2S-TO-BR destination 10.20.20.0/24
set network virtual-router default routing-table ip static-route S2S-TO-BR interface tunnel.1
set network virtual-router default routing-table ip static-route S2S-TO-BR metric 10
```

- **Arguments / flags:** `static-route S2S-TO-BR`: route name; `destination`: remote prefix; `interface`: tunnel egress; `metric`: preference.
- **Use case:** Select route-based VPN forwarding to 10.20.20.0/24; confirm the virtual-router actually owns LAN and tunnel interfaces.
- **Candidate check:** `show network virtual-router default routing-table ip static-route` (optionally `show | match S2S-`); operating mode routing: `show routing route | match 10.20.20` where supported.
- **Caution:** Confirm zone and routing mode, policy order and App-ID availability before commit; **no SNAT** for nonoverlapping site-to-site networks is assumed. Review existing NAT rules separately.
- **Official reference:** https://docs.paloaltonetworks.com/network-security/ipsec-vpn/administration/site-to-site-vpn-quick-configs/site-to-site-vpn-with-static-routing

> Not lab-verified.

## 12. Allow HQ-to-branch security policy

- **Purpose:** Allow specific HQ-initiated apps to reach the branch VPN zone.

```text
set rulebase security rules S2S-HQ-TO-BR from S2S-TRUST
set rulebase security rules S2S-HQ-TO-BR to S2S-VPN
set rulebase security rules S2S-HQ-TO-BR source S2S-HQ-LAN
set rulebase security rules S2S-HQ-TO-BR destination S2S-BR-LAN
set rulebase security rules S2S-HQ-TO-BR application [ ping ssl web-browsing ]
set rulebase security rules S2S-HQ-TO-BR service application-default
set rulebase security rules S2S-HQ-TO-BR action allow
set rulebase security rules S2S-HQ-TO-BR log-end yes
```

- **Arguments / flags:** `from/to`: security zones; `source/destination`: address objects; `application`: App-IDs; `service application-default`: application port mapping; `action allow`: permit; `log-end`: log session end.
- **Use case:** Restrict HQ traffic to ping/HTTPS-oriented applications instead of permitting all.
- **Candidate check:** `show rulebase security rules S2S-HQ-TO-BR` (optionally `show | match S2S-`); operating mode routing: `show routing route | match 10.20.20` where supported.
- **Caution:** Confirm zone and routing mode, policy order and App-ID availability before commit; **no SNAT** for nonoverlapping site-to-site networks is assumed. Review existing NAT rules separately.
- **Official reference:** https://docs.paloaltonetworks.com/network-security/ipsec-vpn/administration/site-to-site-vpn-quick-configs/site-to-site-vpn-with-static-routing

> Not lab-verified.

## 13. Allow branch-to-HQ security policy

- **Purpose:** Allow new connections initiated at the branch toward the HQ.

```text
set rulebase security rules S2S-BR-TO-HQ from S2S-VPN
set rulebase security rules S2S-BR-TO-HQ to S2S-TRUST
set rulebase security rules S2S-BR-TO-HQ source S2S-BR-LAN
set rulebase security rules S2S-BR-TO-HQ destination S2S-HQ-LAN
set rulebase security rules S2S-BR-TO-HQ application [ ping ssl web-browsing ]
set rulebase security rules S2S-BR-TO-HQ service application-default
set rulebase security rules S2S-BR-TO-HQ action allow
set rulebase security rules S2S-BR-TO-HQ log-end yes
```

- **Arguments / flags:** `from`: VPN zone; `to`: HQ zone; `source/destination`: branch/HQ; `application`/`service`: limit ports and App-ID; `action`: allow.
- **Use case:** Only required for branch-initiated sessions; established return traffic remains stateful.
- **Verification / filter:** `show rulebase security rules S2S-BR-TO-HQ` (in the relevant CLI mode; use `| match` to narrow output).
- **Caution:** Follow approved change-control; a commit can activate unrelated pending modifications. Never run unreviewed in production.
- **Official reference:** https://docs.paloaltonetworks.com/ngfw/pan-os-cli-quick-start/use-the-cli/cli-jump-start

> Not lab-verified.

## 14. Review candidate and commit explicitly

- **Purpose:** Review the collected configuration and commit the approved candidate changes.

```text
show | match S2S-
commit
```

- **Arguments / flags:** `show | match S2S-`: text filter for S2S objects, not a complete diff; `commit`: applies all pending candidate changes; check full diff before applying.
- **Use case:** Approve the change set with peer review and ensure no unrelated admin edits are pending.
- **Verification / filter:** `show config diff` (in the relevant CLI mode; use `| match` to narrow output).
- **Caution:** Follow approved change-control; a commit can activate unrelated pending modifications. Never run unreviewed in production.
- **Official reference:** https://docs.paloaltonetworks.com/ngfw/pan-os-cli-quick-start/use-the-cli/cli-jump-start

> Not lab-verified.

## 15. Verify IKE/IPsec SAs, route and policies

- **Purpose:** Check IKE phase 1, ESP phase 2, traffic counters and route installation after a reviewed commit.

```text
show vpn ike-sa
show vpn ipsec-sa
show vpn flow
show routing route
```

- **Arguments / flags:** `show vpn ike-sa`: IKE security associations; `show vpn ipsec-sa`: ESP security associations; `show vpn flow`: VPN tunnel and packet counters; `show routing route`: learned/installed routes (classic VR mode).
- **Filters / practical use:** `show vpn ike-sa | match S2S`; `show vpn ipsec-sa | match S2S`; `show routing route | match 10.20.20`. A text match is not proof that packets traverse the VPN.
- **Use case:** Generate authorized ICMP/HTTPS between hosts, confirm symmetric routing, permit rules, IKE/ESP proposals, PSK and WAN UDP/500, UDP/4500/ESP when no SAs appear.
- **Official reference:** https://docs.paloaltonetworks.com/ngfw/pan-os-cli-quick-start/cli-cheat-sheet-networking

> Not lab-verified. PAN-OS syntax/availability varies across classic vs advanced routing and software releases.

## Branch firewall — reciprocal setup checklist

The above 15 steps configure the HQ side. **On the branch firewall**, create the same two address objects (`S2S-HQ-LAN`, `S2S-BR-LAN`); use its existing Layer3 WAN `ethernet1/1` and LAN `ethernet1/2`, zone `S2S-TRUST` for its **local branch LAN**, zone `S2S-VPN` for `tunnel.1`, and attach both to its `default` virtual router. Duplicate the IKE/ESP crypto profiles from Steps 7–8. Then apply the **reciprocal peer, tunnel, route and policies** below, in configuration mode:

```text
configure
set network ike gateway S2S-HQ authentication pre-shared-key key REPLACE_WITH_PRIVATE_STRONG_PSK
set network ike gateway S2S-HQ local-address interface ethernet1/1
set network ike gateway S2S-HQ local-address ip 203.0.113.20
set network ike gateway S2S-HQ peer-address ip 198.51.100.10
set network ike gateway S2S-HQ protocol ikev2 ike-crypto-profile S2S-IKE
set network tunnel ipsec S2S-IPSEC-BR tunnel-interface tunnel.1
set network tunnel ipsec S2S-IPSEC-BR auto-key ike-gateway S2S-HQ
set network tunnel ipsec S2S-IPSEC-BR auto-key ipsec-crypto-profile S2S-ESP
set network virtual-router default routing-table ip static-route S2S-TO-HQ destination 10.10.10.0/24
set network virtual-router default routing-table ip static-route S2S-TO-HQ interface tunnel.1
set rulebase security rules S2S-BR-TO-HQ from S2S-TRUST
set rulebase security rules S2S-BR-TO-HQ to S2S-VPN
set rulebase security rules S2S-BR-TO-HQ source S2S-BR-LAN
set rulebase security rules S2S-BR-TO-HQ destination S2S-HQ-LAN
set rulebase security rules S2S-BR-TO-HQ application [ ping ssl web-browsing ]
set rulebase security rules S2S-BR-TO-HQ service application-default
set rulebase security rules S2S-BR-TO-HQ action allow
set rulebase security rules S2S-HQ-TO-BR from S2S-VPN
set rulebase security rules S2S-HQ-TO-BR to S2S-TRUST
set rulebase security rules S2S-HQ-TO-BR source S2S-HQ-LAN
set rulebase security rules S2S-HQ-TO-BR destination S2S-BR-LAN
set rulebase security rules S2S-HQ-TO-BR application [ ping ssl web-browsing ]
set rulebase security rules S2S-HQ-TO-BR service application-default
set rulebase security rules S2S-HQ-TO-BR action allow
show | match S2S-
```

**Branch checks:** review candidate with `show config diff`, approve and `commit` separately; then use `show vpn ike-sa | match S2S`, `show vpn ipsec-sa | match S2S`, `show routing route | match 10.10.10`. **Do not use the example WAN addresses or PSK in production.** For mixed Palo Alto/FortiGate peers, align selectors/proxy IDs and routing explicitly. Check inherited/shared Panorama rules, NAT exemptions and service matches. Existing source NAT policies may need an explicit no-NAT exemption above them; this guide assumes none matches site-to-site traffic.
