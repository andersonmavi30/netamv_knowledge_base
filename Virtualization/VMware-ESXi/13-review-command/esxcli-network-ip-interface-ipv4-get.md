---
tags: [cli, vmware-esxi]
validation: not-lab-verified
---

# esxcli network ip interface ipv4 get

[English](esxcli-network-ip-interface-ipv4-get.md) · [Español](esxcli-network-ip-interface-ipv4-get.es.md) · [Index](../README.md)

**Platform:** VMware ESXi; verify the exact syntax and release before production use.

## Command

```bash
esxcli network ip interface ipv4 get
```

- **Purpose:** Display IPv4 configuration for VMkernel network interfaces.
- **Arguments:** Replace placeholders, addresses, job names and paths with values from the target environment.
- **Use case:** Use during controlled troubleshooting, inventory or pre/post-change validation.
- **Example:** Run the command against the lab target and compare the output with the expected interface, state or resource.
- **Official reference:** https://docs.vmware.com/en/VMware-vSphere/8.0/vsphere-esxi-host-management/GUID-7D4B8E9A.html

> Not lab-verified; confirm permissions and version-specific behavior.
