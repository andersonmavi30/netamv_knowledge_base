# Fortinet — FortiOS

[🇬🇧 English](README.md) · [🇨🇴 Español](README.es.md) · [↩ Firewalls](../README.md)

FortiGate system information, diagnostics, interface configuration and CLI filters.

## 📋 CLI quick reference

- [Show / status](FortiOS/01-show.md) · [ES](FortiOS/01-show.es.md)
- [Troubleshooting](FortiOS/02-troubleshooting.md) · [ES](FortiOS/02-troubleshooting.es.md)
- [Interface configuration](FortiOS/03-interfaces.md) · [ES](FortiOS/03-interfaces.es.md)
- [Output filters](FortiOS/04-filters.md) · [ES](FortiOS/04-filters.es.md)
- [General configuration](FortiOS/05-configuration.md) · [ES](FortiOS/05-configuration.es.md)

**Versions:** FortiOS 7.x (illustrative; verify exact command syntax on the target release). Examples are **not marked as lab-verified**.

**Safety:** configuration and debug commands can affect production traffic. Test in a lab first.

---

## 📚 Full FortiOS CLI quick reference — all commands on this page

This page embeds the full bilingual command topics below; you do not need to open individual files to view CLI examples. Source files remain available for deep links and maintenance.

## 1. Status and show commands

### 🔎 Show & status


**Platform:** Fortinet / FortiOS · **Compatibility:** FortiOS 7.x (verify your exact release).

#### `get system status`

```text
get system status | grep -i hostname
```

- **Purpose:** Show hostname, firmware and system identifiers.
- **Arguments:** No arguments.
- **Use case:** Identify the firmware before troubleshooting.

- **Practical filter:** `get system status | grep -i hostname` — Locate hostname quickly.

#### `get system performance status`

```text
get system performance status | grep -i cpu
```

- **Purpose:** Check CPU, memory, uptime and session statistics.
- **Arguments:** No arguments.
- **Use case:** Quick health check.

- **Practical filter:** `get system performance status | grep -i cpu` — Focus on CPU-related lines.

#### `get system interface`

```text
get system interface | grep -i port3
```

- **Purpose:** List interface status and addressing.
- **Arguments:** No arguments.
- **Use case:** Find an interface IP.

- **Practical filter:** `get system interface | grep -i port3` — Find port3; other properties may require full output.

#### `get router info routing-table all`

```text
get router info routing-table all | grep 198.51.100
```

- **Purpose:** Display the routing table.
- **Arguments:** all: show routes across protocols.
- **Use case:** Validate the next hop for a destination.

- **Practical filter:** `get router info routing-table all | grep 198.51.100` — Find a prefix; text filtering is not a forwarding lookup.

#### `get system arp`

```text
get system arp | grep 192.0.2.10
```

- **Purpose:** Inspect the IPv4 ARP table and find the MAC address and interface associated with an IP.
- **Arguments:** `grep 192.0.2.10`: show only lines containing that IP; this is a text filter.
- **Use case:** Verify whether the FortiGate has learned a gateway or server MAC before troubleshooting connectivity.
- **Caution:** A missing match can mean no active ARP entry; check the relevant interface and VDOM.


> **Note:** Quick reference, not lab-verified; confirm syntax and permissions on your model and release.

**Vendor reference:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

#### `get router info routing-table database`

```text
get router info routing-table database
```

- **Purpose:** Show the IPv4 routing information base, including candidates not in the active table.
- **Arguments:** `database`: show routing database rather than active-only forwarding entries.
- **Use case:** Check whether a route was learned but not installed.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.8/administration-guide/139692/routing-concepts

> Not lab-verified; verify release support.

#### `get router info routing-table connected`

```text
get router info routing-table connected
```

- **Purpose:** List connected IPv4 routes reported by the FortiGate.
- **Arguments:** `connected`: limit to directly connected routes; exact availability varies by FortiOS release.
- **Use case:** Review subnets directly attached to the FortiGate.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.8/administration-guide/139692/routing-concepts

> Not lab-verified; verify release support.

#### `get router info routing-table static`

```text
get router info routing-table static
```

- **Purpose:** List installed static IPv4 routes.
- **Arguments:** `static`: filter IPv4 routing table by static route source.
- **Use case:** Validate a static route between internal VDOMs.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.8/administration-guide/139692/routing-concepts

> Not lab-verified; verify release support.

#### `show full-configuration`

```text
show full-configuration
```

- **Purpose:** Display the complete configuration, including default values, in the current CLI scope.
- **Arguments:** `full-configuration`: include default settings omitted from ordinary `show`; output may contain secrets.
- **Use case:** Compare settings during a private configuration audit.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-reference

> Not lab-verified; never publish configurations, logs or secrets.

#### `get system interface port1`

```text
get system interface port1
```

- **Purpose:** Inspect the IPv4 addressing and operational details of a specific interface without scrolling through all interfaces.
- **Arguments:** `get system interface`: interface information; `port1`: interface name (replace with the actual port); no flags.
- **Use case:** Before an ISP failover, confirm the WAN `port1` address and interface status. If the exact lookup is unsupported on your release, use `get system interface` or `show system interface port1`.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.8/administration-guide/901037/connecting-to-the-cli

> Not lab-verified; confirm CLI support on the installed FortiOS release.

---

## 2. Troubleshooting

### 🛠️ Troubleshooting


**Platform:** Fortinet / FortiOS · **Compatibility:** FortiOS 7.x (verify your exact release).

#### `execute ping 192.0.2.10`

```text
execute ping 192.0.2.10
```

- **Purpose:** Test ICMP reachability to a host.
- **Arguments:** Replace the documentation IP with your lab target.
- **Use case:** Test reachability before inspecting policy.

- **Practical filter:** `get router info routing-table all | grep 192.0.2` — After ping failure, check the lab prefix.

#### `execute traceroute 192.0.2.10`

```text
execute traceroute 192.0.2.10
```

- **Purpose:** Inspect network hops toward a destination.
- **Arguments:** The IP is the destination.
- **Use case:** Look for an unexpected routing path.

- **Practical filter:** `get router info routing-table all | grep 192.0.2` — Check the route after traceroute.

#### `diagnose sniffer packet any 'host 192.0.2.10 and tcp port 443' 4 20 l`

```text
diagnose sniffer packet any 'host 192.0.2.10 and tcp port 443' 4 20 l
```

- **Purpose:** Capture matching packets; stop automatically after 20 packets.
- **Arguments:** any: all interfaces; filter: host and TCP port; 4: interface plus packet header; 20: maximum packets; l: local timestamps.
- **Use case:** Confirm ingress and egress interface for TCP/443.
- **Caution:** Packet captures may expose traffic metadata. Limit scope; Ctrl+C stops early.

- **Practical filter:** `diagnose sniffer packet any 'host 192.0.2.10 and tcp port 443' 4 20 l` — Packet filter is already inside the sniffer (BPF), without a pipe.

#### `diagnose vpn tunnel list`

```text
diagnose vpn tunnel list | grep -i name=
```

- **Purpose:** Inspect IPsec VPN tunnel diagnostic information.
- **Arguments:** No arguments.
- **Use case:** Check established SAs during VPN troubleshooting.

- **Practical filter:** `diagnose vpn tunnel list | grep -i name=` — Find tunnel names; inspect full output for tunnel state.


> **Note:** Quick reference, not lab-verified; confirm syntax and permissions on your model and release.

**Vendor reference:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

#### `sudo root execute ping 1.1.1.1`

```text
sudo root execute ping 1.1.1.1
```

- **Purpose:** Run ping within root VDOM when authorized.
- **Arguments:** `sudo root`: target VDOM; `execute ping`: connectivity test.
- **Use case:** Validate outbound routing from the appropriate VDOM.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/597696/vdom-overview

> Not lab-verified; check release and context.

#### `execute ping-options view-settings`

```text
execute ping-options view-settings
```

- **Purpose:** Show current FortiOS ping settings without changing them.
- **Arguments:** `ping-options`: ICMP settings; `view-settings`: read current values.
- **Use case:** Confirm the source address and repetition count before testing.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-reference/93620/execute-ping-options

> Not lab-verified; check release and context.

#### `execute ping-options source 192.0.2.1`

```text
execute ping-options source 192.0.2.1
```

- **Purpose:** Choose source IPv4 address for subsequent FortiGate pings.
- **Arguments:** `source 192.0.2.1`: example local interface address; affects subsequent tests.
- **Use case:** Test reachability from a specific internal interface.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-reference/93620/execute-ping-options

> Not lab-verified; check release and context.

#### `execute traceroute-options view-settings`

```text
execute traceroute-options view-settings
```

- **Purpose:** Display current FortiOS traceroute settings.
- **Arguments:** `traceroute-options`: path diagnostic settings; `view-settings`: read-only.
- **Use case:** Inspect tracing source and output interface before a route test.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-reference

> Not lab-verified; check release and context.

#### `diagnose debug crashlog read`

```text
diagnose debug crashlog read
```

- **Purpose:** Read recorded FortiOS process or system crash logs.
- **Arguments:** `crashlog read`: print available crash history; output can include diagnostics.
- **Use case:** Diagnose sudden daemon restarts or unexpected service outages.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

> Not lab-verified; verify release.

#### `execute traceroute-options source 192.0.2.1`

```text
execute traceroute-options source 192.0.2.1
```

- **Purpose:** Select a local IPv4 source for subsequent traceroute probes.
- **Arguments:** `source`: local IPv4 to use for traceroute.
- **Use case:** Test path selection from a VDOM-facing interface.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-reference

> Not lab-verified.

#### `diagnose sniffer packet any 'host 192.0.2.50' 4 20 a`

```text
diagnose sniffer packet any 'host 192.0.2.50' 4 20 a
```

- **Purpose:** Inspect bounded traffic to or from an illustrative FortiAnalyzer IP.
- **Arguments:** `any`: all interfaces; `host`: FAZ address; `4`: detail; `20`: limit; `a`: absolute timestamps.
- **Use case:** Check whether logs traffic enters/leaves the expected interface.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.8/administration-guide/680228/performing-a-sniffer-trace-or-packet-capture

> Not lab-verified.

---

## 3. Interface configuration

### 🔌 Interface configuration


**Platform:** Fortinet / FortiOS · **Compatibility:** FortiOS 7.x (verify your exact release).

#### `show system interface`

```text
show system interface | grep -f port3
```

- **Purpose:** Display existing interface configuration.
- **Arguments:** No arguments.
- **Use case:** Review before changing an interface.

- **Practical filter:** `show system interface | grep -f port3` — See the port's configuration block with context.

#### `config system interface`

```text
config system interface
    edit "port3"
        set alias "LAB-LAN"
        set ip 192.0.2.1 255.255.255.0
        set allowaccess ping
    next
end
```

- **Purpose:** Configure a lab interface IPv4 address, alias and management access.
- **Arguments:** edit: select port3; set ip: IPv4/netmask; set allowaccess: permitted management protocols; next/end: save and exit.
- **Use case:** Enable ICMP management on an isolated lab LAN.
- **Caution:** Changes take effect immediately. set allowaccess replaces the previous protocol list; never paste blindly in production.

- **Practical filter:** `show system interface | grep -f port3` — Validate port3 IP, alias and access after applying changes.


> **Note:** Quick reference, not lab-verified; confirm syntax and permissions on your model and release.

**Vendor reference:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

#### `diagnose hardware deviceinfo nic port1`

```text
diagnose hardware deviceinfo nic port1
```

- **Purpose:** Inspect physical NIC link details, counters and driver information where supported.
- **Arguments:** `diagnose hardware deviceinfo nic`: hardware NIC diagnostics; `port1`: interface name, replace as appropriate; no flags.
- **Use case:** Diagnose port1 negotiation or errors when the WAN link is unstable.
- **Caution:** Available fields vary by FortiGate model, ASIC and FortiOS release.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

> Not lab-verified.

---

## 4. Output filters

### 🔍 Output filters


**Platform:** Fortinet / FortiOS · **Compatibility:** FortiOS 7.x (verify your exact release).

#### `get system status | grep Version`

```text
get system status | grep Version
```

- **Purpose:** Show lines containing Version.
- **Arguments:** |: pipe; grep: text match.
- **Use case:** Find firmware version quickly.

- **Practical filter:** `get system status | grep -i hostname` — Real example: search hostname regardless of case.

#### `get system status | grep -i hostname`

```text
get system status | grep -i hostname
```

- **Purpose:** Search output ignoring case.
- **Arguments:** -i: case-insensitive.
- **Use case:** Find hostname even if capitalization differs.

- **Practical filter:** `get system status | grep -i version` — Search firmware version with -i.

#### `show system interface | grep -f port3`

```text
show system interface | grep -f port3
```

- **Purpose:** Show the matching configuration block with context (where supported).
- **Arguments:** -f: configuration-context output.
- **Use case:** Locate the port3 settings.

- **Practical filter:** `show firewall address | grep -f LAB-NET` — Keep the configuration context of a matching object.

#### `get system interface | grep -n port3`

```text
get system interface | grep -n port3
```

- **Purpose:** Show matching lines with line numbers.
- **Arguments:** -n: line numbers.
- **Use case:** Find port3 in long output.

- **Practical filter:** `diagnose vpn tunnel list | grep -n name=` — Find tunnel names with matching line numbers.


> **Note:** Quick reference, not lab-verified; confirm syntax and permissions on your model and release.

**Vendor reference:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

#### `get system global | grep vdom-mode`

```text
get system global | grep vdom-mode
```

- **Purpose:** Check the configured virtual-domain operating mode.
- **Arguments:** `get system global`: global settings; `grep vdom-mode`: filter relevant field.
- **Use case:** Confirm multi-VDOM mode after a controlled configuration change.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/317358

> Not lab-verified; verify context and backups.

#### `get system performance status | grep Uptime`

```text
get system performance status | grep Uptime
```

- **Purpose:** Extract FortiGate uptime from performance status.
- **Arguments:** `performance status`: system metrics; `grep Uptime`: filter uptime line (case-sensitive).
- **Use case:** Correlate an outage with a recent device restart.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

> Not lab-verified; verify release.

#### `show | grep -f FW_SITE_A`

```text
show | grep -f FW_SITE_A
```

- **Purpose:** Locate an object or setting within the current configuration context with related matching lines.
- **Arguments:** `show`: current context; `grep -f FW_SITE_A`: FortiOS filter with context; verify output and quoting.
- **Use case:** Find references to a named address or policy object.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-reference

> Not lab-verified; never publish configurations, logs or secrets.

---

