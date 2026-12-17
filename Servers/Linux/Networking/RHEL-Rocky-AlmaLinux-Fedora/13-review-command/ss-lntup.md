---
tags: [cli, rhel-rocky-alma-fedora]
validation: not-lab-verified
---

# ss -lntup

[English](ss-lntup.md) · [Español](ss-lntup.es.md) · [Index](../README.md)

**Platform:** RHEL / Rocky / AlmaLinux / Fedora; verify the exact syntax and release before production use.

## Command

```bash
ss -lntup
```

- **Purpose:** List listening TCP and UDP sockets with processes.
- **Arguments:** Replace placeholders, addresses, job names and paths with values from the target environment.
- **Use case:** Use during controlled troubleshooting, inventory or pre/post-change validation.
- **Example:** Run the command against the lab target and compare the output with the expected interface, state or resource.
- **Official reference:** https://man7.org/linux/man-pages/man8/ss.8.html

> Not lab-verified; confirm permissions and version-specific behavior.
