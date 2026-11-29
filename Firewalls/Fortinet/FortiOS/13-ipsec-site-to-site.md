---
tags: [cli, fortinet, fortios, ipsec, vpn, site-to-site]
validation: not-lab-verified
---
# 🔐 Site-to-site IPsec VPN — two FortiGates, complete CLI walkthrough

[🇬🇧 English](13-ipsec-site-to-site.md) · [🇨🇴 Español](13-ipsec-site-to-site.es.md) · [↩ FortiOS index](README.md)

**Topology:** HQ WAN `port1` = 198.51.100.10; LAN `port2` = 10.10.10.0/24. Branch WAN `port1` = 203.0.113.20; LAN `port2` = 10.20.20.0/24. IKEv2 route-based IPsec, PSK authentication, single VDOM, interface-mode NAT (central SNAT disabled). These WAN IPs are **documentation-only and not internet-routable**. Replace with real reachable peer IPs. Each firewall needs pre-existing working WAN/LAN configuration, default route, upstream UDP 500/4500 and ESP reachability, and no overlapping subnets. Do not paste into production unchanged.

**Order:** prerequisites → both sites' address objects → HQ IKE/ESP/route/policies → branch IKE/ESP/route/policies → verification. Use the same strong private PSK on both ends, generated and stored securely, not the literal placeholder.

## Step 1 — Check prerequisites on both FortiGates

- **Goal:** Confirm firmware, WAN/LAN addresses and internet reachability before configuration.
- **Run on:** both FortiGates

```text
get system status
get system interface
get router info routing-table all
get vpn ipsec tunnel summary
```

- **Arguments:** `get system status`: firmware; `get system interface`: interface addresses; `get router info routing-table all`: routing; `get vpn ipsec tunnel summary`: existing tunnels.
- **Use case / check:** On both FortiGates, record port1 WAN, port2 LAN and default route. Confirm peer reachability upstream.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Not lab-verified; check exact FortiOS release and existing configuration.

## Step 2 — Create HQ's local and remote address objects

- **Goal:** Create address objects for HQ policy source and branch destination.
- **Run on:** HQ FortiGate

```text
config firewall address
    edit "S2S-HQ-LAN"
        set subnet 10.10.10.0 255.255.255.0
    next
    edit "S2S-BR-LAN"
        set subnet 10.20.20.0 255.255.255.0
    next
end
```

- **Arguments:** `edit`: object name; `set subnet`: IPv4 network and mask; `next`: save each object; `end`: exit.
- **Use case / check:** show firewall address S2S-HQ-LAN
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Not lab-verified; check exact FortiOS release and existing configuration.

## Step 3 — Create branch's local and remote address objects

- **Goal:** Prepare the same two subnet objects on the branch FortiGate.
- **Run on:** branch FortiGate

```text
config firewall address
    edit "S2S-BR-LAN"
        set subnet 10.20.20.0 255.255.255.0
    next
    edit "S2S-HQ-LAN"
        set subnet 10.10.10.0 255.255.255.0
    next
end
```

- **Arguments:** `edit`: create/select an address object; `set subnet`: matching protected subnet; `next/end`: save and leave.
- **Use case / check:** show firewall address S2S-BR-LAN
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Not lab-verified; check exact FortiOS release and existing configuration.


## Step 4 — Configure IKEv2 phase 1 at HQ

- **Goal:** Create HQ's route-based IKE peer; turn off automatic routes because the guide installs an explicit route.
- **Run on:** HQ FortiGate

```text
config vpn ipsec phase1-interface
    edit "S2S-HQ-BR"
        set interface "port1"
        set ike-version 2
        set remote-gw 203.0.113.20
        set proposal aes256-sha256
        set dhgrp 14
        set add-route disable
        set psksecret "REPLACE_WITH_PRIVATE_PSK"
    next
end
```

- **Arguments:** `interface`: WAN; `ike-version 2`: IKEv2; `remote-gw`: branch WAN; `proposal`: IKE encryption/integrity; `dhgrp`: key exchange group; `add-route disable`: use manual route; `psksecret`: shared key.
- **Verification:** `show vpn ipsec phase1-interface S2S-HQ-BR`
- **Use case:** Use an identical strong PSK on the branch and confirm peer IP/crypto match.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Not lab-verified; change secrets, WAN interfaces and IPs for the real site.

## Step 5 — Configure IPsec phase 2 at HQ

- **Goal:** Bind phase 2 to the HQ tunnel with HQ-to-branch selectors.
- **Run on:** HQ FortiGate

```text
config vpn ipsec phase2-interface
    edit "S2S-HQ-BR-P2"
        set phase1name "S2S-HQ-BR"
        set proposal aes256-sha256
        set pfs enable
        set dhgrp 14
        set src-subnet 10.10.10.0 255.255.255.0
        set dst-subnet 10.20.20.0 255.255.255.0
        set auto-negotiate enable
    next
end
```

- **Arguments:** `phase1name`: parent tunnel; `proposal`: ESP profile; `pfs/dhgrp`: perfect forward secrecy; `src-subnet/dst-subnet`: traffic selectors; `auto-negotiate`: initiate phase2.
- **Verification:** `show vpn ipsec phase2-interface S2S-HQ-BR-P2`
- **Use case:** Confirm the branch uses the same crypto and inverted selectors.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Not lab-verified; change secrets, WAN interfaces and IPs for the real site.

## Step 6 — Install the HQ branch-subnet static route

- **Goal:** Send traffic to branch LAN over HQ's virtual IPsec interface.
- **Run on:** HQ FortiGate

```text
config router static
    edit 0
        set dst 10.20.20.0 255.255.255.0
        set device "S2S-HQ-BR"
        set comment "S2S branch LAN via IPsec"
    next
end
```

- **Arguments:** `edit 0`: allocate a new route ID; `dst`: remote LAN; `device`: virtual IPsec interface; `comment`: label; no next-hop gateway required for this example.
- **Verification:** `get router info routing-table all`
- **Use case:** Check route selection and record the actual allocated static route ID.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Not lab-verified; change secrets, WAN interfaces and IPs for the real site.

## Step 7 — Create HQ LAN-to-IPsec firewall policy

- **Goal:** Permit defined HQ-initiated traffic to branch without NAT.
- **Run on:** HQ FortiGate

```text
config firewall policy
    edit 0
        set name "S2S-HQ-TO-BR"
        set srcintf "port2"
        set dstintf "S2S-HQ-BR"
        set srcaddr "S2S-HQ-LAN"
        set dstaddr "S2S-BR-LAN"
        set action accept
        set schedule "always"
        set service "PING" "HTTPS"
        set nat disable
        set logtraffic all
    next
end
```

- **Arguments:** `edit 0`: new policy ID; `srcintf/dstintf`: LAN to VPN; `srcaddr/dstaddr`: address objects; `service`: PING/HTTPS; `nat disable`: preserve origin IP; `logtraffic all`: record traffic.
- **Verification:** `show firewall policy`
- **Use case:** Allow approved HQ-to-branch sessions; check policy order after creation.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Not lab-verified; verify real policy priority, crypto compatibility and VDOM.

## Step 8 — Create HQ IPsec-to-LAN firewall policy

- **Goal:** Allow the branch to initiate new sessions toward HQ LAN.
- **Run on:** HQ FortiGate

```text
config firewall policy
    edit 0
        set name "S2S-BR-TO-HQ"
        set srcintf "S2S-HQ-BR"
        set dstintf "port2"
        set srcaddr "S2S-BR-LAN"
        set dstaddr "S2S-HQ-LAN"
        set action accept
        set schedule "always"
        set service "PING" "HTTPS"
        set nat disable
        set logtraffic all
    next
end
```

- **Arguments:** `srcintf/dstintf`: VPN to LAN; `srcaddr/dstaddr`: remote to local; `service`: permitted services; `nat disable`: no SNAT.
- **Verification:** `show firewall policy`
- **Use case:** Only required for branch-initiated sessions; return packets for an established HQ session are stateful.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Not lab-verified; verify real policy priority, crypto compatibility and VDOM.

## Step 9 — Configure IKEv2 phase 1 at branch

- **Goal:** Create branch's reciprocal phase 1 pointing at HQ's WAN.
- **Run on:** branch FortiGate

```text
config vpn ipsec phase1-interface
    edit "S2S-BR-HQ"
        set interface "port1"
        set ike-version 2
        set remote-gw 198.51.100.10
        set proposal aes256-sha256
        set dhgrp 14
        set add-route disable
        set psksecret "REPLACE_WITH_PRIVATE_PSK"
    next
end
```

- **Arguments:** `interface`: branch WAN; `ike-version`: IKEv2; `remote-gw`: HQ WAN; `proposal/dhgrp`: must match HQ; `add-route disable`: manual route; `psksecret`: shared PSK.
- **Verification:** `show vpn ipsec phase1-interface S2S-BR-HQ`
- **Use case:** Use exactly the same securely generated PSK and compatible IKE proposals on both peers.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Not lab-verified; verify real policy priority, crypto compatibility and VDOM.

## Step 10 — Configure IPsec phase 2 at branch

- **Goal:** Create phase 2 selectors reversed from HQ, with compatible ESP and PFS.
- **Run on:** branch FortiGate

```text
config vpn ipsec phase2-interface
    edit "S2S-BR-HQ-P2"
        set phase1name "S2S-BR-HQ"
        set proposal aes256-sha256
        set pfs enable
        set dhgrp 14
        set src-subnet 10.20.20.0 255.255.255.0
        set dst-subnet 10.10.10.0 255.255.255.0
        set auto-negotiate enable
    next
end
```

- **Arguments:** `phase1name`: tunnel reference; `proposal`: ESP; `pfs/dhgrp`: PFS; `src-subnet`: branch LAN; `dst-subnet`: HQ LAN; `auto-negotiate`: start phase2.
- **Verification:** `show vpn ipsec phase2-interface S2S-BR-HQ-P2`
- **Use case:** Check proposal and selectors match HQ in reverse.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Not lab-verified; check model, release, VDOM and existing policy order.

## Step 11 — Install branch route to HQ LAN

- **Goal:** Route HQ traffic from branch through its IPsec virtual interface.
- **Run on:** branch FortiGate

```text
config router static
    edit 0
        set dst 10.10.10.0 255.255.255.0
        set device "S2S-BR-HQ"
        set comment "HQ LAN over IPsec"
    next
end
```

- **Arguments:** `edit 0`: allocate ID; `dst`: HQ LAN; `device`: route-based IPsec interface; `comment`: description.
- **Verification:** `get router info routing-table all`
- **Use case:** Record the real created route ID and inspect route preference.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Not lab-verified; check model, release, VDOM and existing policy order.

## Step 12 — Create branch LAN-to-IPsec policy

- **Goal:** Permit permitted sessions initiated from branch LAN towards HQ without NAT.
- **Run on:** branch FortiGate

```text
config firewall policy
    edit 0
        set name "S2S-BR-TO-HQ"
        set srcintf "port2"
        set dstintf "S2S-BR-HQ"
        set srcaddr "S2S-BR-LAN"
        set dstaddr "S2S-HQ-LAN"
        set action accept
        set schedule "always"
        set service "PING" "HTTPS"
        set nat disable
        set logtraffic all
    next
end
```

- **Arguments:** `edit 0`: new ID; `srcintf/dstintf`: LAN/VPN; `srcaddr/dstaddr`: protected networks; `service`: PING, HTTPS; `nat disable`: preserve IP.
- **Verification:** `show firewall policy`
- **Use case:** Ensure this policy is above more general deny/egress policies where needed.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Not lab-verified; check model, release, VDOM and existing policy order.

## Step 13 — Create branch IPsec-to-LAN policy

- **Goal:** Allow HQ to initiate new sessions toward branch LAN with matching source/destination objects.
- **Run on:** branch FortiGate

```text
config firewall policy
    edit 0
        set name "S2S-HQ-TO-BR"
        set srcintf "S2S-BR-HQ"
        set dstintf "port2"
        set srcaddr "S2S-HQ-LAN"
        set dstaddr "S2S-BR-LAN"
        set action accept
        set schedule "always"
        set service "PING" "HTTPS"
        set nat disable
        set logtraffic all
    next
end
```

- **Arguments:** `srcintf/dstintf`: VPN-to-LAN; `srcaddr/dstaddr`: HQ/branch networks; `nat disable`: no SNAT; `service`: restrict to test services.
- **Verification:** `show firewall policy`
- **Use case:** Return traffic to established branch sessions is stateful; this policy handles HQ-initiated traffic.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Not lab-verified. Capture only authorized traffic; stop running diagnostics after use.

## Step 14 — Verify S2S tunnel and diagnose common problems

- **Goal:** Validate IKE/ESP SAs, selectors, static routes and test flow visibility on each device.
- **Run on:** both FortiGates

```text
get vpn ipsec tunnel summary
diagnose vpn tunnel list
get router info routing-table all
diagnose sniffer packet any 'host 10.10.10.10 and host 10.20.20.10' 4 10 a
```

- **Arguments:** `get vpn ipsec tunnel summary`: condensed tunnel state; `diagnose vpn tunnel list`: phase2/selectors and counters; `get router info routing-table all`: active routes; `diagnose sniffer packet`: capture packets; `any`: all interfaces; filter: test hosts; `4`: packet detail level; `10`: up to ten packets; `a`: absolute timestamp.
- **Verification:** `get vpn ipsec tunnel summary`
- **Use case:** Generate an authorized PING/HTTPS flow between reachable test hosts, checking host firewalls and return routes. If down: examine peer WAN/UDP 500/4500, PSK, proposals, selectors and policy order; captures can contain sensitive data.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Not lab-verified. Capture only authorized traffic; stop running diagnostics after use.
