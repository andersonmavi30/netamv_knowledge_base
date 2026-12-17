---
tags: [cli, windows-server]
validation: not-lab-verified
---

# Get-NetTCPConnection -State Listen

[English](get-nettcpconnection-state-listen.md) · [Español](get-nettcpconnection-state-listen.es.md) · [Index](../README.md)

**Platform:** Windows Server PowerShell; verify the exact syntax and release before production use.

## Command

```powershell
Get-NetTCPConnection -State Listen
```

- **Purpose:** List TCP sockets currently listening on the server.
- **Arguments:** Replace placeholders, addresses, job names and paths with values from the target environment.
- **Use case:** Use during controlled troubleshooting, inventory or pre/post-change validation.
- **Example:** Run the command against the lab target and compare the output with the expected interface, state or resource.
- **Official reference:** https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection

> Not lab-verified; confirm permissions and version-specific behavior.
