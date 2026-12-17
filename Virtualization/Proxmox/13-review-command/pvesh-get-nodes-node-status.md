---
tags: [cli, proxmox]
validation: not-lab-verified
---

# pvesh get /nodes/<node>/status

[English](pvesh-get-nodes-node-status.md) · [Español](pvesh-get-nodes-node-status.es.md) · [Index](../README.md)

**Platform:** Proxmox VE; verify the exact syntax and release before production use.

## Command

```bash
pvesh get /nodes/<node>/status
```

- **Purpose:** Display status and resource information for a Proxmox node.
- **Arguments:** Replace placeholders, addresses, job names and paths with values from the target environment.
- **Use case:** Use during controlled troubleshooting, inventory or pre/post-change validation.
- **Example:** Run the command against the lab target and compare the output with the expected interface, state or resource.
- **Official reference:** https://pve.proxmox.com/pve-docs/pvesh.1.html

> Not lab-verified; confirm permissions and version-specific behavior.
