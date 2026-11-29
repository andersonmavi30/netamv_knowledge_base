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

