---
tags: [cli, windows-server]
validation: not-lab-verified
---

# Test-NetConnection -ComputerName 192.0.2.10 -Port 443

[English](test-netconnection-computername-192-0-2-10-port-443.md) · [Español](test-netconnection-computername-192-0-2-10-port-443.es.md) · [Index](../README.md)

**Platform:** Windows Server PowerShell; verify the exact syntax and release before production use.

## Command

```powershell
Test-NetConnection -ComputerName 192.0.2.10 -Port 443
```

- **Purpose:** Test TCP reachability to a destination port.
- **Arguments:** Replace placeholders, addresses and paths with values from the target environment.
- **Use case:** Use during controlled troubleshooting, inventory or pre/post-change validation.
- **Official reference:** https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection

> Not lab-verified; confirm permissions and version-specific behavior.
