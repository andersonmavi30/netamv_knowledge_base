---
tags: [cli, docker]
validation: not-lab-verified
---

# docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

[English](docker-ps-format-table-names-t-status-t-ports.md) · [Español](docker-ps-format-table-names-t-status-t-ports.es.md) · [Index](../README.md)

**Platform:** Docker Engine; verify the exact syntax and release before production use.

## Command

```bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

- **Purpose:** Display running containers in a compact operational table.
- **Arguments:** Replace placeholders, addresses, job names and paths with values from the target environment.
- **Use case:** Use during controlled troubleshooting, inventory or pre/post-change validation.
- **Example:** Run the command against the lab target and compare the output with the expected interface, state or resource.
- **Official reference:** https://docs.docker.com/reference/cli/docker/container/ls/

> Not lab-verified; confirm permissions and version-specific behavior.
