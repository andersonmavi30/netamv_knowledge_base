---
tags: [cli, kubernetes]
validation: not-lab-verified
---

# kubectl get nodes -o wide

[English](kubectl-get-nodes-o-wide.md) · [Español](kubectl-get-nodes-o-wide.es.md) · [Index](../README.md)

**Platform:** Kubernetes; verify the exact syntax and release before production use.

## Command

```bash
kubectl get nodes -o wide
```

- **Purpose:** List cluster nodes with addresses, roles, versions and OS details.
- **Arguments:** Replace placeholders, addresses and paths with values from the target environment.
- **Use case:** Use during controlled troubleshooting, inventory or pre/post-change validation.
- **Official reference:** https://kubernetes.io/docs/reference/kubectl/generated/kubectl_get/

> Not lab-verified; confirm permissions and version-specific behavior.
