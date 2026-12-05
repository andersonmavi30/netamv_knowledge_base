---
tags: [cli, f5, big-ip, tmos, field-commands]
vendor: F5
os: BIG-IP TMOS
validation: not-lab-verified
---

# Additional operational checks

[🇬🇧 English](07-field-commands.md) · [🇨🇴 Español](07-field-commands.es.md) · [↩ Index](README.md)

**Platform:** F5 BIG-IP / TMOS · **Context:** Bash (tmsh prefix). Version and modules vary; verify using `tmsh show sys version`.

## `tmsh list sys ntp`

```text
tmsh list sys ntp
```

- **Purpose:** Inspect configured NTP peers.
- **Arguments:** sys ntp: NTP configuration.
- **Use case:** Check event-time accuracy.

## `tmsh list sys dns`

```text
tmsh list sys dns
```

- **Purpose:** Inspect device DNS resolvers.
- **Arguments:** sys dns: management DNS.
- **Use case:** Troubleshoot FQDN health monitor issues.

## `tmsh show sys version detail | grep -i hotfix`

```text
tmsh show sys version detail | grep -i hotfix
```

- **Purpose:** Find hotfix details for change planning.
- **Arguments:** detail: extended release; grep -i: filter.
- **Use case:** Check release after patch.

## `tmsh list ltm monitor http | grep -i lab`

```text
tmsh list ltm monitor http | grep -i lab
```

- **Purpose:** Find custom HTTP monitors.
- **Arguments:** list: monitor config; grep -i: name match.
- **Use case:** Audit app health-check names.

## `tmsh show ltm persistence persist-records | grep 192.0.2.10`

```text
tmsh show ltm persistence persist-records | grep 192.0.2.10
```

- **Purpose:** Search LTM persistence records for a specific client IP.
- **Arguments:** show ltm persistence persist-records: active persistence bindings; | grep: select the client's matching lines.
- **Use case:** Investigate why a client keeps returning to the same backend even after load-balancing changes.
- **Official reference:** https://clouddocs.f5.com/training/community/adc/html/class7/modules/module02.html

## `tmsh list ltm virtual-address | grep 198.51.100.10`

```text
tmsh list ltm virtual-address | grep 198.51.100.10
```

- **Purpose:** Locate the virtual-address configuration matching one VIP address.
- **Arguments:** list ltm virtual-address: virtual IP configuration; | grep: match the desired VIP.
- **Use case:** Confirm whether a VIP address exists before investigating its virtual server.
- **Reference:** https://clouddocs.f5.com/cli/tmsh-reference/v15/modules/ltm/ltm_virtual-address.html

> Not lab-verified. Some commands require LTM, HA or Bash privileges; release capabilities differ.

**Official documentation:** [1](https://clouddocs.f5.com/cli/tmsh-reference/v16/general/tmsh.html)

## Pool member health

```text
tmsh show ltm pool
```

- **Purpose:** Display LTM pool and member health statistics.
- **Arguments:** show: runtime state; ltm pool: load-balancer pool objects; requires LTM.
- **Use case:** Identify offline members before changing load-balancing policy.
- **Reference:** https://clouddocs.f5.com/cli/tmsh-reference/v16/

## Virtual server statistics

```text
tmsh show ltm virtual
```

- **Purpose:** Inspect LTM virtual servers and current traffic statistics.
- **Parameters / flags:** show: runtime statistics; ltm virtual: virtual servers; requires LTM.
- **Operational use:** Find virtual servers with unexpected traffic or availability.

## System memory statistics

```text
tmsh show sys memory
```

- **Purpose:** Inspect BIG-IP memory consumption from tmsh.
- **Parameters / flags:** show: runtime stats; sys memory: memory statistics; output depends on TMOS release.
- **Operational use:** Check memory pressure before deeper traffic diagnostics.
- **Validation:** Not lab-verified; check version and privileges.

## BIG-IP CPU performance

```text
tmsh show sys cpu
```

- **Purpose:** Display runtime CPU usage reported by BIG-IP TMOS.
- **Parameters / flags:** show: runtime counters; sys cpu: system CPU utilization; release-dependent.
- **Operational use:** Check CPU pressure during application traffic latency.
- **Validation:** Not lab verified; confirm release and CLI context.

## Traffic sniffer with tcpdump

```bash
tcpdump -nni 0.0:nnn -s0 host 192.0.2.10 and port 443
```

- **Purpose:** Capture traffic for one host and port across all TMM interfaces.
- **Flags:** `-nn` disables name and service resolution; `-i 0.0:nnn` listens on all TMM VLANs with flow details; `-s0` captures complete packets.
- **Use:** Confirm whether an HTTPS connection enters BIG-IP and leaves toward the server. Run from Bash and stop with `Ctrl+C`.

## Create an HTTP health check

```bash
tmsh create ltm monitor http monitor_http_app defaults-from http interval 5 timeout 16 send "GET /health HTTP/1.1\r\nHost: app.example.com\r\nConnection: close\r\n\r\n" recv "200 OK"
```

- **Purpose:** Validate the `/health` endpoint.
- **Parameters:** `interval 5` probes every 5 seconds; `timeout 16` marks failure after 16 seconds; `send` and `recv` define the request and expected response.

## Create an HTTPS health check

```bash
tmsh create ltm monitor https monitor_https_app defaults-from https interval 5 timeout 16 send "GET /health HTTP/1.1\r\nHost: app.example.com\r\nConnection: close\r\n\r\n" recv "200 OK"
```

- **Purpose:** Validate application availability over TLS.
- **Parameters:** `defaults-from https` inherits the base HTTPS monitor; `interval`, `timeout`, `send`, and `recv` control the check.

## Create an LTM node

```bash
tmsh create ltm node node_app_01 address 10.10.20.11
```

- **Purpose:** Register a reusable backend server.
- **Parameters:** `node_app_01` is the object name and `address` defines its IP.

## Create a pool with a health check

```bash
tmsh create ltm pool pool_https_app load-balancing-mode round-robin monitor monitor_https_app
```

- **Purpose:** Create the backend set and attach the HTTPS monitor.
- **Parameters:** `round-robin` rotates connections; `monitor` assigns the health check.

## Add a pool member

```bash
tmsh modify ltm pool pool_https_app members add { node_app_01:443 }
```

- **Purpose:** Add the node and its HTTPS port to the pool.
- **Parameters:** `members add` preserves existing members and appends `node_app_01:443`.

## Create a virtual server

```bash
tmsh create ltm virtual vs_https_app destination 198.51.100.20:443 ip-protocol tcp pool pool_https_app profiles add { tcp clientssl http } source-address-translation { type automap }
```

- **Purpose:** Publish the HTTPS application through a VIP.
- **Parameters:** `destination` defines VIP and port; `pool` selects the backends; `profiles add` applies TCP, Client SSL, and HTTP; `automap` uses a Self IP for SNAT.

## Create a SNAT pool (IP pool)

```bash
tmsh create ltm snatpool snatpool_app members add { 10.10.30.10 10.10.30.11 }
```

- **Purpose:** Create a source-IP set for connections toward the backends.
- **Parameters:** `ltm snatpool` creates the object and `members add` appends translation addresses.
- **Note:** On BIG-IP, `ltm snatpool` is the operational equivalent of an SNAT “IP pool.”

## Assign the SNAT pool to the virtual server

```bash
tmsh modify ltm virtual vs_https_app source-address-translation { type snat pool snatpool_app }
```

- **Purpose:** Replace Automap with controlled SNAT pool addresses.
- **Parameters:** `type snat` enables explicit SNAT and `pool snatpool_app` selects the address set.

## Create a static route

```bash
tmsh create net route route_backend_10_20 network 10.20.0.0/16 gw 10.10.10.1
```

- **Purpose:** Send a remote network through a specific gateway.
- **Parameters:** `network` defines the destination prefix and `gw` the next hop.

## Create the default route

```bash
tmsh create net route default_route network default gw 192.0.2.1
```

- **Purpose:** Define the next hop for destinations without a more specific route.
- **Parameters:** `network default` represents `0.0.0.0/0` and `gw` defines the gateway.

## Save the configuration

```bash
tmsh save sys config
```

- **Purpose:** Persist active configuration changes to disk.
- **Parameters:** `save` writes changes and `sys config` identifies the BIG-IP configuration.
- **Use:** Prevent loss of virtual servers, pools, monitors, or routes after a reboot.
