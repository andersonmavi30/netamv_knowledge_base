---
tags: [cli, fortinet, fortios, configuration, recipes]
validation: not-lab-verified
---
# 🧪 FortiOS configuration recipes — step by step

[🇬🇧 English](12-configuration-recipes.md) · [🇨🇴 Español](12-configuration-recipes.es.md) · [↩ FortiOS](README.md)

**Lab scope:** FortiOS 7.x, single VDOM. Examples use non-routable/private or documentation-only IPs; change names, interfaces, gateways and secrets for your environment. Configuration modifies live state. Back up and validate syntax before applying in production.

## 1. Create the local IPv4 address object

**Goal:** Create a reusable subnet address object for LAN and VPN policies.

**Steps (CLI):**

```text
config firewall address
    edit "LAB-LOCAL"
        set subnet 10.10.10.0 255.255.255.0
        set comment "Local laboratory network"
    next
end
```

- **Arguments:** `edit`: object name; `set subnet`: network/netmask; `set comment`: description; `next/end`: save and exit.
- **Use case:** Reference the local subnet in the upcoming address group.
- **Verification:** `show firewall address LAB-LOCAL`
- **Caution:** Confirm object names, VDOM scope and pre-existing references; never overwrite live settings blindly.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Not lab-verified.

## 2. Create the remote IPv4 address object

**Goal:** Create the destination subnet object for a site-to-site IPsec VPN.

**Steps (CLI):**

```text
config firewall address
    edit "LAB-REMOTE"
        set subnet 10.20.20.0 255.255.255.0
        set comment "Remote VPN laboratory network"
    next
end
```

- **Arguments:** `edit`: object name; `set subnet`: remote network and mask; `next/end`: save.
- **Use case:** Match the remote subnet in outbound and inbound VPN rules.
- **Verification:** `show firewall address LAB-REMOTE`
- **Caution:** Confirm object names, VDOM scope and pre-existing references; never overwrite live settings blindly.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Not lab-verified.

## 3. Create an address group from existing objects

**Goal:** Group existing address objects into a reusable list.

**Steps (CLI):**

```text
config firewall addrgrp
    edit "GRP-LAB-NETWORKS"
        set member "LAB-LOCAL" "LAB-REMOTE"
        set comment "Example group for lab references"
    next
end
```

- **Arguments:** `edit`: group name; `set member`: replace full member list; `set comment`: label; `next/end`: save.
- **Use case:** Simplify policies or inventory checks referencing several subnets.
- **Verification:** `show firewall addrgrp GRP-LAB-NETWORKS`
- **Caution:** Confirm object names, VDOM scope and pre-existing references; never overwrite live settings blindly.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Not lab-verified.


## 4. Create a LAN-to-WAN firewall policy

**Goal:** Allow controlled HTTPS/DNS traffic from an internal LAN to the WAN with interface-address SNAT.

**Steps (CLI):**

```text
config firewall policy
    edit 0
        set name "LAB-LAN-TO-WAN"
        set srcintf "port2"
        set dstintf "port1"
        set srcaddr "LAB-LOCAL"
        set dstaddr "all"
        set action accept
        set schedule "always"
        set service "HTTPS" "DNS"
        set nat enable
        set logtraffic all
    next
end
```

- **Arguments:** `edit 0`: create a new policy ID; `srcintf/dstintf`: traffic direction; `srcaddr/dstaddr`: address objects; `service`: allowed applications/ports; `nat`: interface SNAT; `logtraffic`: logging.
- **Use case:** Offer controlled internet egress to the local lab network.
- **Verification:** `show firewall policy` — Inspect the new entry and its actual ID.
- **Caution:** Examples require real interface names and reachable networks. Existing policy order and central SNAT mode may alter behavior. Check route/policy impact before any live change.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Not lab-verified.

## 5. Create an overload NAT IP pool

**Goal:** Define an explicit source-NAT pool for outbound lab traffic.

**Steps (CLI):**

```text
config firewall ippool
    edit "POOL-LAB-WAN"
        set type overload
        set startip 198.51.100.50
        set endip 198.51.100.50
        set arp-reply disable
    next
end
```

- **Arguments:** `type overload`: share source IP using ports; `startip/endip`: inclusive pool range; `arp-reply disable`: do not answer ARP for lab example.
- **Use case:** Document IP-pool-based SNAT before attaching it to a policy.
- **Verification:** `show firewall ippool POOL-LAB-WAN` — Inspect the new entry and its actual ID.
- **Caution:** Examples require real interface names and reachable networks. Existing policy order and central SNAT mode may alter behavior. Check route/policy impact before any live change.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Not lab-verified.

## 6. Apply a NAT IP pool in a firewall policy

**Goal:** Create a specific egress policy using the previously defined IP pool.

**Steps (CLI):**

```text
config firewall policy
    edit 0
        set name "LAB-LAN-SNAT-POOL"
        set srcintf "port2"
        set dstintf "port1"
        set srcaddr "LAB-LOCAL"
        set dstaddr "all"
        set action accept
        set schedule "always"
        set service "HTTPS"
        set nat enable
        set ippool enable
        set poolname "POOL-LAB-WAN"
        set logtraffic all
    next
end
```

- **Arguments:** `ippool enable`: use pool NAT; `poolname`: select pool; `edit 0`: assign new policy ID; `nat enable`: turn on SNAT.
- **Use case:** Control explicit public source IP for selected HTTPS flows.
- **Verification:** `show firewall policy` — Inspect the new entry and its actual ID.
- **Caution:** Examples require real interface names and reachable networks. Existing policy order and central SNAT mode may alter behavior. Check route/policy impact before any live change.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Not lab-verified.

## 7. Add a static route with edit 0

**Goal:** Create a new numbered IPv4 route without selecting an existing route ID.

**Steps (CLI):**

```text
config router static
    edit 0
        set dst 203.0.113.0 255.255.255.0
        set gateway 198.51.100.1
        set device "port1"
        set distance 10
        set comment "Documentation-only lab route"
    next
end
```

- **Arguments:** `edit 0`: allocate next unused entry; `dst`: destination prefix; `gateway`: reachable next-hop; `device`: output interface; `distance`: administrative distance.
- **Use case:** Route a documentation subnet via a lab WAN gateway.
- **Verification:** `get router info routing-table all` — Inspect the new entry and its actual ID.
- **Caution:** Examples require real interface names and reachable networks. Existing policy order and central SNAT mode may alter behavior. Check route/policy impact before any live change.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Not lab-verified.

## 8. Configure route-based IPsec VPN phase 1 (IKEv2)

**Goal:** Define the IKEv2 tunnel endpoint and cryptographic parameters for a static remote peer.

**Steps (CLI):**

```text
config vpn ipsec phase1-interface
    edit "VPN-LAB-BRANCH"
        set interface "port1"
        set ike-version 2
        set remote-gw 203.0.113.2
        set proposal aes256-sha256
        set dhgrp 14
        set psksecret "REPLACE_WITH_A_STRONG_UNIQUE_PSK"
    next
end
```

- **Arguments:** `interface`: physical WAN; `ike-version 2`: IKEv2; `remote-gw`: peer public IP; `proposal`: encryption/integrity; `dhgrp`: Diffie–Hellman; `psksecret`: shared secret.
- **Use case:** Prepare a lab connection with the same IKE settings at both ends.
- **Verification:** `show vpn ipsec phase1-interface VPN-LAB-BRANCH`
- **Caution:** Example IPs are documentation placeholders. The peer must be configured symmetrically, with an authorized strong secret; verify WAN reachability, subnet overlap and policy precedence. Restrict `ALL` services in production.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Not lab-verified.

## 9. Configure IPsec phase 2 with subnet selectors

**Goal:** Define the data-plane encryption profile and local/remote traffic selectors.

**Steps (CLI):**

```text
config vpn ipsec phase2-interface
    edit "VPN-LAB-BRANCH-P2"
        set phase1name "VPN-LAB-BRANCH"
        set proposal aes256-sha256
        set pfs enable
        set dhgrp 14
        set src-subnet 10.10.10.0 255.255.255.0
        set dst-subnet 10.20.20.0 255.255.255.0
        set auto-negotiate enable
    next
end
```

- **Arguments:** `phase1name`: linked phase 1; `proposal`: ESP cipher/integrity; `pfs/dhgrp`: forward secrecy; `src-subnet/dst-subnet`: selectors; `auto-negotiate`: initiate phase 2.
- **Use case:** Match selectors with the remote peer, reversing local/remote roles there.
- **Verification:** `show vpn ipsec phase2-interface VPN-LAB-BRANCH-P2`
- **Caution:** Example IPs are documentation placeholders. The peer must be configured symmetrically, with an authorized strong secret; verify WAN reachability, subnet overlap and policy precedence. Restrict `ALL` services in production.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Not lab-verified.

## 10. Add a static route through the IPsec virtual interface

**Goal:** Route the branch subnet through the route-based IPsec interface.

**Steps (CLI):**

```text
config router static
    edit 0
        set dst 10.20.20.0 255.255.255.0
        set device "VPN-LAB-BRANCH"
        set comment "Route lab remote network over IPsec"
    next
end
```

- **Arguments:** `edit 0`: create new route; `dst`: remote subnet; `device`: virtual tunnel interface; omit `gateway` for this route-based example.
- **Use case:** Provide an explicit route to the peer subnet when auto-route is disabled or not used.
- **Verification:** `get router info routing-table all`
- **Caution:** Example IPs are documentation placeholders. The peer must be configured symmetrically, with an authorized strong secret; verify WAN reachability, subnet overlap and policy precedence. Restrict `ALL` services in production.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Not lab-verified.

## 11. Allow LAN-to-VPN traffic without NAT

**Goal:** Permit LAN-initiated flows into the IPsec tunnel without source translation.

**Steps (CLI):**

```text
config firewall policy
    edit 0
        set name "LAB-LAN-TO-IPSEC"
        set srcintf "port2"
        set dstintf "VPN-LAB-BRANCH"
        set srcaddr "LAB-LOCAL"
        set dstaddr "LAB-REMOTE"
        set action accept
        set schedule "always"
        set service "ALL"
        set nat disable
        set logtraffic all
    next
end
```

- **Arguments:** `srcintf/dstintf`: LAN/tunnel; `srcaddr/dstaddr`: subnet objects; `service ALL`: lab-only broad service match; `nat disable`: keep original source IP.
- **Use case:** Test LAN-initiated branch access after the peer and route are ready.
- **Verification:** `show firewall policy`
- **Caution:** Example IPs are documentation placeholders. The peer must be configured symmetrically, with an authorized strong secret; verify WAN reachability, subnet overlap and policy precedence. Restrict `ALL` services in production.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Not lab-verified.

## 12. Allow VPN-to-LAN sessions without NAT

**Goal:** Allow sessions initiated by the remote branch; established return traffic for LAN-initiated sessions is stateful and does not separately require this policy.

**Steps (CLI):**

```text
config firewall policy
    edit 0
        set name "LAB-IPSEC-TO-LAN"
        set srcintf "VPN-LAB-BRANCH"
        set dstintf "port2"
        set srcaddr "LAB-REMOTE"
        set dstaddr "LAB-LOCAL"
        set action accept
        set schedule "always"
        set service "ALL"
        set nat disable
        set logtraffic all
    next
end
```

- **Arguments:** `srcintf/dstintf`: tunnel-to-LAN direction; `srcaddr/dstaddr`: remote/local objects; `nat disable`: no translation; `edit 0`: new policy.
- **Use case:** Permit branch users to initiate authorized sessions toward the headquarters.
- **Verification:** `show firewall policy`
- **Caution:** Limit broad services to the lab. Record generated policy and route IDs; `edit 0` allocates an ID and must not be assumed to refer to item 0 for later edits. Never expose actual PSKs.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Not lab-verified.

## 13. Verify objects, route, policies and IPsec tunnel

**Goal:** Check that the prerequisite objects and policies exist, routes are installed and the negotiated tunnel is present.

**Steps (CLI):**

```text
show firewall address LAB-LOCAL
show firewall address LAB-REMOTE
show firewall addrgrp GRP-LAB-NETWORKS
show firewall ippool POOL-LAB-WAN
show firewall policy
get router info routing-table all
get vpn ipsec tunnel summary
diagnose vpn tunnel list
```

- **Arguments:** `show`: inspect configuration; `get router info`: operational routing table; `get vpn ipsec tunnel summary`: IPsec summary; `diagnose vpn tunnel list`: detailed tunnel/selector state.
- **Use case:** Confirm VPN connectivity after applying matching peer-side configuration and generating permitted test traffic.
- **Verification:** `get vpn ipsec tunnel summary`
- **Caution:** Limit broad services to the lab. Record generated policy and route IDs; `edit 0` allocates an ID and must not be assumed to refer to item 0 for later edits. Never expose actual PSKs.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Not lab-verified.

## 🔐 Full site-to-site VPN deployment (both peers)

For a **complete numbered configuration on two FortiGates**, use the dedicated [IPsec site-to-site walkthrough in English](13-ipsec-site-to-site.md) or [Spanish](13-ipsec-site-to-site.es.md). This page is a collection of shorter configuration recipes; the separate guide includes both endpoints and validation.
