---
tags: [cli, kubernetes]
validation: not-lab-verified
---

# kubectl get svc -A

[English](kubectl-get-svc-a.md) · [Español](kubectl-get-svc-a.es.md) · [Index](../README.md)

**Platform:** Kubernetes; verify the exact syntax and release before production use.

## Command

```bash
kubectl get svc -A
```

- **Purpose:** List services across all namespaces.
- **Arguments:** Replace placeholders, addresses, job names and paths with values from the target environment.
- **Use case:** Use during controlled troubleshooting, inventory or pre/post-change validation.
- **Example:** Run the command against the lab target and compare the output with the expected interface, state or resource.
- **Official reference:** https://kubernetes.io/docs/reference/kubectl/generated/kubectl_get/

> Not lab-verified; confirm permissions and version-specific behavior.
