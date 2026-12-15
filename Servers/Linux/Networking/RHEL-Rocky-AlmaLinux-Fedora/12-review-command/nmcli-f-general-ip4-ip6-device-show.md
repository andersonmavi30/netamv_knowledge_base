---
tags: [cli, rhel-rocky-alma-fedora]
validation: not-lab-verified
---

# nmcli -f GENERAL,IP4,IP6 device show

[English](nmcli-f-general-ip4-ip6-device-show.md) · [Español](nmcli-f-general-ip4-ip6-device-show.es.md) · [Index](../README.md)

**Platform:** RHEL / Rocky / AlmaLinux / Fedora; verify the exact syntax and release before production use.

## Command

```bash
nmcli -f GENERAL,IP4,IP6 device show
```

- **Purpose:** Display detailed NetworkManager state and IP information for devices.
- **Arguments:** Replace placeholders, addresses and paths with values from the target environment.
- **Use case:** Use during controlled troubleshooting, inventory or pre/post-change validation.
- **Official reference:** https://networkmanager.pages.freedesktop.org/NetworkManager/NetworkManager/nmcli.html

> Not lab-verified; confirm permissions and version-specific behavior.
