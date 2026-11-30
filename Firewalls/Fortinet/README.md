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

