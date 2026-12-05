# Fortinet — FortiOS

[🇬🇧 English](README.md) · [🇨🇴 Español](README.es.md) · [↩ Firewalls](../README.md)

FortiGate system information, diagnostics, interface configuration and CLI filters.

## 📋 CLI quick reference — jump to commands on this page

- [Show / status](#1-status-and-show-commands)
- [Troubleshooting](#2-troubleshooting)
- [Interface configuration](#3-interface-configuration)
- [Output filters](#4-output-filters)
- [General configuration](#5-general-configuration)
- [Operations](#6-operational-commands)
- [Field commands](#7-field-commands)
- [Packet capture and debug](#8-packet-capture-and-debug)
- [Extended checks](#9-extended-operational-checks)
- [Targeted queries](#10-targeted-queries)
- [Configuration recipes](#11-step-by-step-configuration-recipes)
- [Full FortiGate-to-FortiGate IPsec VPN](#12-complete-site-to-site-ipsec-vpn-two-fortigates)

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

## 5. General configuration

### ⚙️ General configuration


**Platform:** Fortinet / FortiOS · **Reference versions:** FortiOS 7.x. Confirm each command on the installed release.

#### `config system global`

```text
config system global
    set hostname FGT-LAB
end
```

**Verify with:**

```text
get system status | grep -i hostname
```


- **Purpose:** Change the firewall hostname.
- **Arguments:** set hostname: new device name; end: apply and leave.
- **Use case:** Name a lab FortiGate.

- **Verify:** `get system status | grep -i hostname` — Verify the saved hostname.

#### `config system dns`

```text
config system dns
    set primary 1.1.1.1
    set secondary 9.9.9.9
end
```

**Verify with:**

```text
show system dns | grep -i primary
```


- **Purpose:** Set the device's DNS resolvers.
- **Arguments:** primary: preferred DNS; secondary: backup DNS.
- **Use case:** Resolve FQDNs from the firewall.
- **Caution:** Changing DNS can affect updates and FQDN objects.

- **Verify:** `show system dns | grep -i primary` — Verify the primary DNS resolver.

#### `config firewall address`

```text
config firewall address
    edit "LAB-NET"
        set subnet 192.0.2.0 255.255.255.0
    next
end
```

**Verify with:**

```text
show firewall address | grep -f LAB-NET
```


- **Purpose:** Create an IPv4 subnet address object.
- **Arguments:** edit: object name; set subnet: network and mask; next: save.
- **Use case:** Reference LAB-NET in a test policy.

- **Verify:** `show firewall address | grep -f LAB-NET` — Review the created object.

#### `config firewall addrgrp`

```text
config firewall addrgrp
    edit "LAB-SOURCES"
        set member "LAB-NET"
    next
end
```

**Verify with:**

```text
show firewall addrgrp | grep -f LAB-SOURCES
```


- **Purpose:** Create an address group from an existing object.
- **Arguments:** set member: list of existing address objects; replaces existing members.
- **Use case:** Group lab source addresses.
- **Caution:** Confirm LAB-NET exists; set member may overwrite previous members.

- **Verify:** `show firewall addrgrp | grep -f LAB-SOURCES` — Review the address group's members.

#### `config router static`

```text
config router static
    edit 0
        set dst 198.51.100.0 255.255.255.0
        set gateway 192.0.2.254
        set device "port3"
    next
end
```

**Verify with:**

```text
get router info routing-table all | grep 198.51.100
```


- **Purpose:** Add a static IPv4 route.
- **Arguments:** edit 0: create a new entry; dst: destination/mask; gateway: next hop; device: egress interface.
- **Use case:** Route a lab network through port3.
- **Caution:** Assumes port3 reaches 192.0.2.254; incorrect routes disrupt traffic.

- **Verify:** `get router info routing-table all | grep 198.51.100` — Look for the installed route; check reachability separately.

#### `config firewall service custom`

```text
config firewall service custom
    edit "LAB-HTTPS-8443"
        set tcp-portrange 8443
    next
end
```

**Verify with:**

```text
show firewall service custom | grep -f LAB-HTTPS-8443
```


- **Purpose:** Define a custom TCP service for policies.
- **Arguments:** tcp-portrange: TCP destination port or range.
- **Use case:** Use port 8443 in a lab policy.

- **Verify:** `show firewall service custom | grep -f LAB-HTTPS-8443` — Review custom TCP service settings.


> Short reference, not lab-verified. Validate using built-in CLI help and documentation for your model/release.

**Vendor documentation:** https://docs.fortinet.com/document/fortigate/7.4.2/administration-guide/777334/basic-configuration · https://docs.fortinet.com/document/fortigate/7.6.6/cli-reference/200835411/config-router-static

#### `config system global`

```text
config system global
    set vdom-mode multi-vdom
end
```

- **Purpose:** Enable multi-VDOM mode globally; changing mode may disrupt access and existing networking.
- **Arguments:** `set vdom-mode multi-vdom`: enable independent VDOMs; `end`: save/exit.
- **Use case:** Only in a planned maintenance window after backing up the configuration.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/317358

> Not lab-verified; verify context and backups.

#### `config vdom`

```text
config vdom
    edit LAB
    next
end
```

- **Purpose:** Enter or create the illustrative LAB VDOM for per-VDOM settings; creation may change system state.
- **Arguments:** `config vdom`: VDOM table; `edit LAB`: select or create VDOM; `next/end`: leave/save context.
- **Use case:** Prepare an isolated lab VDOM; verify actual VDOM names before editing.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/317358

> Not lab-verified; verify context and backups.

#### `config global`

```text
config global
```

- **Purpose:** Enter the global FortiOS CLI context from a multi-VDOM session.
- **Arguments:** `config global`: change CLI scope; not the same as `config system global`.
- **Use case:** Inspect global-only settings when the current prompt is within a VDOM.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/317358

> Not lab-verified; verify context and backups.

#### `config system sdwan`

```text
config system sdwan
```

- **Purpose:** Enter the FortiOS 7.x SD-WAN configuration context; no membership change occurs until explicit edits.
- **Arguments:** `config system sdwan`: replaces legacy `config system virtual-wan-link` in newer FortiOS.
- **Use case:** Inspect or prepare an approved SD-WAN member configuration.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-reference/76620/config-system-sdwan

> Not lab-verified. Caution: review the impact before execution.

#### `show system vdom-link`

```text
show system vdom-link
```

- **Purpose:** Inspect configured inter-VDOM links without modifying them.
- **Arguments:** `system vdom-link`: display link definitions; requires appropriate global context and platform support.
- **Use case:** Find the link between VDOMs before reviewing routes and firewall policies.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.10/cli-reference/232114316/config-system-vdom-link

> Not lab-verified.

---

## 6. Operational commands

### 📋 Additional operational commands


**Version family:** 7.x. Availability varies with model, license and release.

#### `get firewall policy`

```text
get firewall policy | grep -i name
```

- **Purpose:** List policy summary (available fields vary).
- **Parameters:** No flags.
- **Operational example:** Find active firewall rules.
- **Filter/verification:** `get firewall policy | grep -i name`

#### `diagnose sys session stat`

```text
diagnose sys session stat | grep -i session
```

- **Purpose:** Inspect session counts and resource usage.
- **Parameters:** stat: session statistics.
- **Operational example:** Check whether sessions approach limits.
- **Filter/verification:** `diagnose sys session stat | grep -i session`

#### `get router info routing-table details 198.51.100.0`

```text
get router info routing-table details 198.51.100.0
```

- **Purpose:** Inspect routes related to a destination; verify supported syntax.
- **Parameters:** details: detailed routing output.
- **Operational example:** Investigate a missing route.
- **Filter/verification:** `get router info routing-table all | grep 198.51.100`

#### `diagnose vpn ike gateway list`

```text
diagnose vpn ike gateway list | grep -i name=
```

- **Purpose:** Review IKE gateways and their state.
- **Parameters:** list: gateway output.
- **Operational example:** Review phase-1 status.
- **Filter/verification:** `diagnose vpn ike gateway list | grep -i name=`


#### `execute backup full-config tftp lab-backup.conf 192.0.2.20`

```text
execute backup full-config tftp lab-backup.conf 192.0.2.20
```

- **Purpose:** Export encrypted-sensitive full configuration to a trusted TFTP server.
- **Parameters:** filename, server IP: backup destination.
- **Operational example:** Backup before changing a lab firewall.
- **Filter/verification:** `execute backup full-config ?`

#### `diagnose debug reset`

```text
diagnose debug reset
```

- **Purpose:** Clear prior debug filter and state.
- **Parameters:** reset: clears debug settings.
- **Operational example:** Prepare a short debug session.
- **Filter/verification:** `diagnose debug status`


> Not lab-tested; verify against release-specific CLI help. Full backups and debug output may expose sensitive information.

#### `execute update-now`

```text
execute update-now
```

- **Purpose:** Trigger an immediate FortiGuard signature update check.
- **Arguments:** `update-now`: manually initiate update; requires reachability and may alter signature versions.
- **Use case:** Refresh IPS/AV definitions during an approved maintenance window.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

> Not lab-verified. Use only for authorized troubleshooting.

#### `diagnose log test`

```text
diagnose log test
```

- **Purpose:** Generate synthetic log entries to test FortiOS logging pipeline.
- **Arguments:** `log test`: generates test events, not a connectivity-only probe.
- **Use case:** Verify that a configured FortiAnalyzer receives test logs.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

> Not lab-verified; never publish configurations, logs or secrets.

#### `execute log fortianalyzer test-connectivity`

```text
execute log fortianalyzer test-connectivity
```

- **Purpose:** Test the FortiGate connection to configured FortiAnalyzer servers.
- **Arguments:** `log fortianalyzer test-connectivity`: active communication test; requires configured FAZ.
- **Use case:** Confirm connectivity before troubleshooting missing forwarded logs.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

> Not lab-verified; never publish configurations, logs or secrets.

#### `execute factoryreset`

```text
execute factoryreset
```

- **Purpose:** Reset a FortiGate to factory defaults and reboot, deleting most configuration.
- **Arguments:** `factoryreset`: destructive reset and reboot; export a backup and ensure console/recovery access.
- **Use case:** Use only for an approved decommissioning or isolated lab reset.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.7/administration-guide/702257/configuration-backups-and-reset

> Not lab-verified. Caution: review the impact before execution.

#### `execute factoryreset2`

```text
execute factoryreset2
```

- **Purpose:** Reset most configuration while retaining specified system/network elements, unlike a full factory reset.
- **Arguments:** `factoryreset2`: retains system settings, interfaces, VDOMs, static routes and virtual switches where supported; still destructive.
- **Use case:** Use only with verified restoration plan and local/console access.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.7/administration-guide/702257/configuration-backups-and-reset

> Not lab-verified. Caution: review the impact before execution.

#### `diagnose sys kill 11 1234`

```text
diagnose sys kill 11 1234
```

- **Purpose:** Send signal 11 to a process ID, forcefully interrupting or crashing it.
- **Arguments:** `kill 11`: send SIGSEGV; `1234`: dummy PID, never copy blindly.
- **Use case:** Only under Fortinet TAC instruction after identifying the correct daemon.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

> DANGER: do not run without explicit TAC approval.

---

## 7. Field commands

### 🧰 Operational commands — Fortinet FortiOS


**Reference version:** FortiOS 7.x. Verify against your device.

#### `get system ha status`

```text
get system ha status | grep -i mode
```

- **Purpose:** Inspect HA cluster state.
- **Parameters:** No flags
- **Filter / lookup:** `get system ha status | grep -i mode`




#### `show firewall address`

```text
show firewall address | grep -f LAB-NET
```

- **Purpose:** Inspect address objects.
- **Parameters:** No flags
- **Filter / lookup:** `show firewall address | grep -f LAB-NET`

#### `diagnose sys sdwan member 1`

```text
diagnose sys sdwan member 1
```

- **Purpose:** Show details for SD-WAN member sequence 1 without dumping all members.
- **Arguments:** member 1: select SD-WAN member sequence ID 1; the ID is configuration-dependent.
- **Use case:** Investigate which WAN member is configured and how it behaves during an ISP incident.
- **Filter / lookup:** The member ID is the built-in lookup; no pipe is required.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.7/cli-reference/235530229/diagnose-sys

#### `diagnose hardware sysinfo conserve`

```text
diagnose hardware sysinfo conserve
```

- **Purpose:** Inspect the current memory conserve-mode state.
- **Parameters:** diagnose hardware sysinfo: system diagnostics; conserve: memory protection details.
- **Use case:** Check whether memory pressure explains resource alerts or new connection issues.
- **Reference:** https://docs.fortinet.com/document/fortigate/7.2.13/cli-reference/473204947/diagnose-hardware

> Examples pending lab validation. Confirm the release and syntax with CLI help.

---

## 8. Packet capture and debug

### 🧪 Packet capture & debugging — Fortinet FortiOS


**Reference version:** FortiOS 7.x.

> ⚠️ Captures and debugging may consume resources or expose sensitive data. Use only on authorized networks, scope carefully and always stop afterward.

#### diagnose sniffer packet any 'host 192.0.2.10 and tcp port 443' 4 20 a

```text
diagnose sniffer packet any 'host 192.0.2.10 and tcp port 443' 4 20 a
```

- **Purpose:** Capture up to 20 TCP/443 packets for a host, including interface names.
- **Parameters:** any: all interfaces; BPF: host/port; 4: packet header + interface; 20: limit; a: absolute time.
- **Real-world use:** Identify inbound/outbound interfaces for a failed HTTPS connection.

#### diagnose sniffer packet any 'arp or icmp' 4 20 a

```text
diagnose sniffer packet any 'arp or icmp' 4 20 a
```

- **Purpose:** Inspect ARP resolution and ICMP with a bounded capture.
- **Parameters:** arp or icmp: BPF alternatives; 20: packet limit.
- **Real-world use:** Determine whether ARP and ping packets reach the firewall.

#### diagnose debug disable

```text
diagnose debug disable
diagnose debug reset
```

- **Purpose:** Stop active debugging and reset previous debug filters.
- **Parameters:** disable: stop debug; reset: clear debug settings.
- **Real-world use:** Leave the firewall clean after troubleshooting.

**Vendor reference:** https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/680228/performing-a-sniffer-trace-cli-and-packet-capture

**Note:** EPC/sniffer may not see hardware-offloaded packets. Protocol debugging is not the same as PCAP.

#### `diagnose sniffer packet any 'src host 192.0.2.10 and dst host 198.51.100.20' 4 20 a`

```text
diagnose sniffer packet any 'src host 192.0.2.10 and dst host 198.51.100.20' 4 20 a
```

- **Purpose:** Capture up to 20 packets between designated source and destination.
- **Arguments:** `any`: all interfaces; `src/dst host`: directional BPF filter; `4`: interface/header; `20`: limit; `a`: absolute timestamps.
- **Use case:** Find whether a test flow enters and leaves the firewall.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.8/administration-guide/680228/performing-a-sniffer-trace-or-packet-capture

> Not lab-verified. Use only for authorized troubleshooting.

#### `diagnose sniffer packet port1 'src host 192.0.2.10 and icmp' 4 20 a`

```text
diagnose sniffer packet port1 'src host 192.0.2.10 and icmp' 4 20 a
```

- **Purpose:** Capture a bounded ICMP trace from a source on port1.
- **Arguments:** `port1`: example interface; `src host`: source filter; `icmp`: protocol; `4 20 a`: verbosity, count, timestamp.
- **Use case:** Isolate whether ICMP reaches the expected internal port.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.8/administration-guide/680228/performing-a-sniffer-trace-or-packet-capture

> Not lab-verified. Use only for authorized troubleshooting.

#### `diagnose debug flow trace stop`

```text
diagnose debug flow trace stop
```

- **Purpose:** Stop any active packet flow tracing session.
- **Arguments:** `flow trace stop`: stop ongoing flow trace; use `diagnose debug reset` for complete cleanup.
- **Use case:** End flow diagnostics after collecting sufficient evidence.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Not lab-verified. Use only for authorized troubleshooting.

#### `diagnose debug flow filter clear`

```text
diagnose debug flow filter clear
```

- **Purpose:** Clear previously configured flow address/port filters.
- **Arguments:** `flow filter clear`: remove IPv4 flow filters.
- **Use case:** Prepare a clean diagnostic context.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Not lab-verified; stop and reset debugging after use.

#### `diagnose debug flow filter addr 192.0.2.10`

```text
diagnose debug flow filter addr 192.0.2.10
```

- **Purpose:** Trace traffic involving a specific host address.
- **Arguments:** `addr`: match host address; `192.0.2.10`: lab IP.
- **Use case:** Reduce logs to a single test host.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Not lab-verified; stop and reset debugging after use.

#### `diagnose debug flow filter saddr 192.0.2.10`

```text
diagnose debug flow filter saddr 192.0.2.10
```

- **Purpose:** Match packets sourced from a particular IPv4 address.
- **Arguments:** `saddr`: IPv4 source filter.
- **Use case:** Trace traffic leaving a workstation.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Not lab-verified; stop and reset debugging after use.

#### `diagnose debug flow filter daddr 198.51.100.20`

```text
diagnose debug flow filter daddr 198.51.100.20
```

- **Purpose:** Match packets destined for a particular IPv4 address.
- **Arguments:** `daddr`: IPv4 destination filter.
- **Use case:** Check policies for a server destination.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Not lab-verified; stop and reset debugging after use.

#### `diagnose debug flow trace start 20`

```text
diagnose debug flow trace start 20
```

- **Purpose:** Start tracing up to 20 matched flow records.
- **Arguments:** `trace start 20`: start bounded flow trace; configure filters first.
- **Use case:** Review policy and route decisions for a test session.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Not lab-verified; stop using `diagnose debug disable`, `diagnose debug flow trace stop`, and `diagnose debug reset`.

#### `diagnose debug flow show function-name enable`

```text
diagnose debug flow show function-name enable
```

- **Purpose:** Include internal function names in flow diagnostic messages.
- **Arguments:** `show function-name enable`: add function-name detail to trace output.
- **Use case:** Find the step where a packet is dropped.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Not lab-verified; stop using `diagnose debug disable`, `diagnose debug flow trace stop`, and `diagnose debug reset`.

#### `diagnose debug flow show iprope enable`

```text
diagnose debug flow show iprope enable
```

- **Purpose:** Include firewall policy processing details in flow diagnostics when supported.
- **Arguments:** `show iprope enable`: detailed policy-engine debug output; availability varies.
- **Use case:** Inspect policy matching during a controlled flow trace.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Not lab-verified; stop using `diagnose debug disable`, `diagnose debug flow trace stop`, and `diagnose debug reset`.

#### `diagnose debug enable`

```text
diagnose debug enable
```

- **Purpose:** Enable diagnostic output previously configured with filters and trace settings.
- **Arguments:** `debug enable`: starts printing debug output; stop later using disable and reset.
- **Use case:** Begin bounded policy-flow diagnosis after configuring trace count.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Not lab-verified; stop using `diagnose debug disable`, `diagnose debug flow trace stop`, and `diagnose debug reset`.

#### `diagnose debug flow filter proto 6`

```text
diagnose debug flow filter proto 6
```

- **Purpose:** Restrict IPv4 flow tracing to TCP traffic (IP protocol number 6).
- **Arguments:** `flow filter`: IPv4 flow-filter settings; `proto 6`: TCP protocol number. Configure a host filter and bounded trace before enabling debug.
- **Use case:** Diagnose TCP connection denial while excluding UDP and ICMP from flow output.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Not lab-verified. Scope IP/protocol/trace count before starting; afterwards run `diagnose debug disable`, `diagnose debug flow trace stop`, and `diagnose debug reset`.

#### `diagnose debug flow filter dport 443`

```text
diagnose debug flow filter dport 443
```

- **Purpose:** Restrict IPv4 flow tracing to destination TCP/UDP port 443; combine with `proto 6` for HTTPS over TCP.
- **Arguments:** `dport 443`: destination port 443; the filter is not inherently TCP-only; narrow source/destination IP as well.
- **Use case:** Trace a failed HTTPS/TCP connection to a lab server without dumping unrelated ports.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Not lab-verified. Scope IP/protocol/trace count before starting; afterwards run `diagnose debug disable`, `diagnose debug flow trace stop`, and `diagnose debug reset`.

#### `diagnose debug flow filter sport 12345`

```text
diagnose debug flow filter sport 12345
```

- **Purpose:** Restrict flow tracing to packets with an example source port of 12345.
- **Arguments:** `sport 12345`: source transport-layer port; replace with the observed client source port; combine with address/protocol filters.
- **Use case:** Follow one client connection with a known ephemeral source port while diagnosing policy selection.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Not lab-verified. Scope IP/protocol/trace count before starting; afterwards run `diagnose debug disable`, `diagnose debug flow trace stop`, and `diagnose debug reset`.

#### `diagnose debug flow filter vd -1`

```text
diagnose debug flow filter vd -1
```

- **Purpose:** Set the IPv4 flow-debug VDOM filter to match all VDOM IDs, where supported.
- **Arguments:** `vd -1`: match all virtual domains; `-1` broadens rather than narrows the scope; apply IP/port filters and a limited trace count.
- **Use case:** Compare policy-flow decisions across multiple VDOMs during a controlled inter-VDOM routing investigation.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Not lab-verified. Use only during authorized, scoped diagnostics; finish with `diagnose debug disable`, `diagnose debug flow trace stop`, `diagnose debug reset`.

#### `diagnose debug flow filter6 addr 2001:db8::10`

```text
diagnose debug flow filter6 addr 2001:db8::10
```

- **Purpose:** Restrict IPv6 flow debugging to a documentation-range IPv6 host address.
- **Arguments:** `filter6`: IPv6 flow filters; `addr`: match host IPv6 address; `2001:db8::10`: replace with a real authorized target.
- **Use case:** Diagnose a policy or route mismatch for IPv6 traffic without collecting all IPv6 flows.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Not lab-verified. Use only during authorized, scoped diagnostics; finish with `diagnose debug disable`, `diagnose debug flow trace stop`, `diagnose debug reset`.

#### `diagnose debug application ike -1`

```text
diagnose debug application ike -1
```

- **Purpose:** Set verbose diagnostic output for the IKE daemon when investigating IPsec VPN negotiation.
- **Arguments:** `application ike`: IKE daemon; `-1`: verbose debug level. Requires `diagnose debug enable` to display output; scope IKE logging where supported.
- **Use case:** Inspect failed Phase 1/Phase 2 VPN negotiation in a short authorized maintenance window.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.0.0/secgw-for-mobile-networks-deployment/945456

> Not lab-verified. Use only during authorized, scoped diagnostics; finish with `diagnose debug disable`, `diagnose debug reset`.

#### `diagnose debug application dnsproxy -1`

```text
diagnose debug application dnsproxy -1
```

- **Purpose:** Set detailed DNS proxy daemon debugging to investigate FortiGate DNS-proxy or DNS-filter behavior.
- **Arguments:** `application dnsproxy`: DNS proxy service; `-1`: verbose debug level; `diagnose debug enable` is also required to emit messages.
- **Use case:** Troubleshoot DNS Filter categorization or DNS proxy failures for a bounded test on an authorized client.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/150448/troubleshooting-for-dns-filter

> Not lab-verified. Enable output only for authorized diagnostics using `diagnose debug enable`; then stop with `diagnose debug disable` and `diagnose debug reset`. Review and protect possibly sensitive output.

#### `diagnose debug application fnbamd -1`

```text
diagnose debug application fnbamd -1
```

- **Purpose:** Set detailed debug for the authentication daemon used in remote-user authentication.
- **Arguments:** `application fnbamd`: remote authentication daemon; `-1`: verbose level; output begins after `diagnose debug enable`.
- **Use case:** Investigate a RADIUS/LDAP authentication failure during authorized VPN or captive-portal testing; logs may contain sensitive identifiers.
- **Official reference:** https://docs.fortinet.com/document/fortigate/latest/administration-guide/502390/debug-commands

> Not lab-verified. Enable output only for authorized diagnostics using `diagnose debug enable`; then stop with `diagnose debug disable` and `diagnose debug reset`. Review and protect possibly sensitive output.

#### `diagnose debug application update -1`

```text
diagnose debug application update -1
```

- **Purpose:** Set detailed logging for the FortiGuard update daemon during update/connectivity troubleshooting.
- **Arguments:** `application update`: FortiGuard update service; `-1`: verbose level; combine with `diagnose debug enable` for output.
- **Use case:** Investigate why a lab FortiGate cannot download AV/IPS/FortiGuard package updates; limit output and protect token-bearing logs.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966/cli-troubleshooting-cheat-sheet

> Not lab-verified. Enable output only for authorized diagnostics using `diagnose debug enable`; then stop with `diagnose debug disable` and `diagnose debug reset`. Review and protect possibly sensitive output.

#### `diagnose debug application miglogd 0x1000`

```text
diagnose debug application miglogd 0x1000
```

- **Purpose:** Set a targeted debug level on the log daemon to inspect log-search filter strings, where supported.
- **Arguments:** `application miglogd`: logging daemon; `0x1000`: documented diagnostic bitmask for log-search filters; requires debug output enabled.
- **Use case:** Investigate log-search filtering during FortiAnalyzer/log troubleshooting without enabling an unrestricted general log debug.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.1/administration-guide/668197

> Not lab-verified. Enable output only for authorized diagnostics using `diagnose debug enable`; then stop with `diagnose debug disable` and `diagnose debug reset`. Review and protect possibly sensitive output.

---

## 9. Extended operational checks

### 🧭 Operational checks — expanded · Fortinet FortiOS


**Compatibility:** FortiOS 7.x. Commands have not been tested on devices; confirm syntax using `?` and release-specific docs.

#### SD-WAN SLA status

```text
diagnose sys sdwan health-check | grep -i state
```

- **Purpose:** Inspect latency, loss and jitter per SD-WAN health check.
- **Parameters / flags:** health-check: SD-WAN probes; optional probe name depends on release.
- **Operational use:** Investigate whether an ISP is failing its SLA.
- **Filter / check:** `diagnose sys sdwan health-check | grep -i state`

#### Policy routes in the forwarding plane

```text
diagnose firewall proute list | grep 198.51.100
```

- **Purpose:** Display policy routes and SD-WAN steering decisions in the data plane.
- **Parameters / flags:** proute: policy-based routing; list: entries and counters.
- **Operational use:** Check the selected egress interface for a destination.
- **Filter / check:** `diagnose firewall proute list | grep 198.51.100`

#### Live process CPU inspection

```text
diagnose sys top 1 10
```

- **Purpose:** Watch the most active processes for a short troubleshooting window.
- **Parameters / flags:** 1: refresh period in seconds; 10: number of processes; q: quit interactively.
- **Operational use:** Investigate CPU spikes without enabling a packet capture.
- **Filter / check:** `Interactive: press q to quit (no pipe).`

#### OSPF neighbor state

```text
get router info ospf neighbor | grep 192.0.2
```

- **Purpose:** List OSPF neighbors and their current adjacency state.
- **Parameters / flags:** ospf neighbor: OSPF neighbor view; requires OSPF configuration.
- **Operational use:** Find a neighbor not reaching Full.
- **Filter / check:** `get router info ospf neighbor | grep 192.0.2`

#### Link monitor health

```text
diagnose sys link-monitor status | grep -i status
```

- **Purpose:** Inspect link-monitor probe and failover status.
- **Parameters / flags:** status: status of configured link monitors.
- **Operational use:** Identify a failing WAN probe before changing routes.
- **Filter / check:** `diagnose sys link-monitor status | grep -i status`

> ⚠️ Feature-specific commands may return no information if the feature is not configured. Stop interactive monitors when finished.

**Reference**: [Fortinet FortiOS](https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/818746/sd-wan-related-diagnose-commands)

#### Session table statistics

```text
diagnose sys session stat
```

- **Purpose:** Inspect session table utilization and setup/expiry counters.
- **Parameters / flags:** stat: aggregate session counters, not a per-flow dump.
- **Operational use:** Diagnose sudden session growth or session-table pressure.
- **Reference:** https://docs.fortinet.com/

#### IPsec tunnel summary

```text
get vpn ipsec tunnel summary
```

- **Purpose:** Review currently established IPsec tunnels and tunnel counters.
- **Parameters / flags:** summary: condensed tunnel status; available when IPsec is configured.
- **Operational use:** Check VPN health before enabling detailed IKE debug.

#### System performance status

```text
get system performance status
```

- **Purpose:** Review CPU, memory, session and uptime indicators.
- **Parameters / flags:** performance status: aggregate FortiOS system metrics; fields depend on release.
- **Operational use:** Check resource pressure before enabling an intrusive debug.
- **Validation:** Not lab-verified; check version and privileges.

#### HA cluster status

```text
get system ha status
```

- **Purpose:** Inspect HA operating mode, cluster membership and failover state.
- **Parameters / flags:** ha status: high-availability summary; relevant only on HA-configured FortiGates.
- **Operational use:** Confirm the primary unit and synchronization during a failover investigation.
- **Validation:** Not lab verified; confirm release and CLI context.

#### `diagnose sys top-summary`

```text
diagnose sys top-summary
```

- **Purpose:** Show summarized process resource consumption where supported.
- **Arguments:** `top-summary`: summary of CPU/memory-intensive processes; command availability varies by release.
- **Use case:** Look for high CPU utilization before starting intensive packet diagnostics.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

> Not lab-verified; verify release.

#### `diagnose autoupdate versions`

```text
diagnose autoupdate versions
```

- **Purpose:** Display installed FortiGuard signature and component versions.
- **Arguments:** `autoupdate versions`: list current security package versions; read-only.
- **Use case:** Confirm latest installed IPS/AV packages after updates.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

> Not lab-verified; verify release.

#### `diagnose sys vd list`

```text
diagnose sys vd list
```

- **Purpose:** Show configured VDOM IDs and associated operational statistics.
- **Arguments:** `sys vd list`: display virtual domain metadata and state.
- **Use case:** Confirm correct VDOM mapping before advanced diagnostics.
- **Official reference:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

> Not lab-verified; verify release support.

---

## 10. Targeted queries

### Targeted operational queries — Fortinet FortiOS


> Illustrative examples: verify platform, release and CLI help before use.

#### SD-WAN service steering

```text
diagnose sys sdwan service | grep -i member
```

- **Purpose:** SD-WAN service steering.
- **Options and filters:** service: health and member selection
- **Operational example:** Find relevant information while investigating an issue without reading all output.

#### Sessions by source address

```text
diagnose sys session list | grep 192.0.2.10
```

- **Purpose:** Sessions by source address.
- **Options and filters:** list: active sessions
- **Operational example:** Find relevant information while investigating an issue without reading all output.

#### BGP peer summary

```text
get router info bgp summary | grep 192.0.2
```

- **Purpose:** BGP peer summary.
- **Options and filters:** summary: condensed peers
- **Operational example:** Find relevant information while investigating an issue without reading all output.

#### Physical NIC counters

```text
diagnose hardware deviceinfo nic port1 | grep -i error
```

- **Purpose:** Physical NIC counters.
- **Options and filters:** nic port1: chosen interface
- **Operational example:** Find relevant information while investigating an issue without reading all output.

#### ARP entries for a host

See `get system arp | grep 192.0.2.10` in the [Show and status guide](01-show.md).

---

## 11. Step-by-step configuration recipes

### 🧪 FortiOS configuration recipes — step by step


**Lab scope:** FortiOS 7.x, single VDOM. Examples use non-routable/private or documentation-only IPs; change names, interfaces, gateways and secrets for your environment. Configuration modifies live state. Back up and validate syntax before applying in production.

#### 1. Create the local IPv4 address object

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

#### 2. Create the remote IPv4 address object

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

#### 3. Create an address group from existing objects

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


#### 4. Create a LAN-to-WAN firewall policy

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

#### 5. Create an overload NAT IP pool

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

#### 6. Apply a NAT IP pool in a firewall policy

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

#### 7. Add a static route with edit 0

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

#### 8. Configure route-based IPsec VPN phase 1 (IKEv2)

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

#### 9. Configure IPsec phase 2 with subnet selectors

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

#### 10. Add a static route through the IPsec virtual interface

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

#### 11. Allow LAN-to-VPN traffic without NAT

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

#### 12. Allow VPN-to-LAN sessions without NAT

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

#### 13. Verify objects, route, policies and IPsec tunnel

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

#### 🔐 Full site-to-site VPN deployment (both peers)

For a **complete numbered configuration on two FortiGates**, use the dedicated [IPsec site-to-site walkthrough in English](13-ipsec-site-to-site.md) or [Spanish](13-ipsec-site-to-site.es.md). This page is a collection of shorter configuration recipes; the separate guide includes both endpoints and validation.

---

## 12. Complete site-to-site IPsec VPN: two FortiGates

### 🔐 Site-to-site IPsec VPN — two FortiGates, complete CLI walkthrough


**Topology:** HQ WAN `port1` = 198.51.100.10; LAN `port2` = 10.10.10.0/24. Branch WAN `port1` = 203.0.113.20; LAN `port2` = 10.20.20.0/24. IKEv2 route-based IPsec, PSK authentication, single VDOM, interface-mode NAT (central SNAT disabled). These WAN IPs are **documentation-only and not internet-routable**. Replace with real reachable peer IPs. Each firewall needs pre-existing working WAN/LAN configuration, default route, upstream UDP 500/4500 and ESP reachability, and no overlapping subnets. Do not paste into production unchanged.

**Order:** prerequisites → both sites' address objects → HQ IKE/ESP/route/policies → branch IKE/ESP/route/policies → verification. Use the same strong private PSK on both ends, generated and stored securely, not the literal placeholder.

#### Step 1 — Check prerequisites on both FortiGates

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

#### Step 2 — Create HQ's local and remote address objects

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

#### Step 3 — Create branch's local and remote address objects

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


#### Step 4 — Configure IKEv2 phase 1 at HQ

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

#### Step 5 — Configure IPsec phase 2 at HQ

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

#### Step 6 — Install the HQ branch-subnet static route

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

#### Step 7 — Create HQ LAN-to-IPsec firewall policy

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

#### Step 8 — Create HQ IPsec-to-LAN firewall policy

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

#### Step 9 — Configure IKEv2 phase 1 at branch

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

#### Step 10 — Configure IPsec phase 2 at branch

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

#### Step 11 — Install branch route to HQ LAN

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

#### Step 12 — Create branch LAN-to-IPsec policy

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

#### Step 13 — Create branch IPsec-to-LAN policy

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

#### Step 14 — Verify S2S tunnel and diagnose common problems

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

---

## Additional commands

[10 additional commands](11-additional-commands/README.md)
