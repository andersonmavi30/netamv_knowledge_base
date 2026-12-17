---
tags: [cli, terraform]
validation: not-lab-verified
---

# terraform state list

[English](terraform-state-list.md) · [Español](terraform-state-list.es.md) · [Index](../README.md)

**Platform:** Terraform / OpenTofu-compatible workflow; verify the exact syntax and release before production use.

## Command

```bash
terraform state list
```

- **Purpose:** List resources currently tracked in the state file.
- **Arguments:** Replace placeholders, addresses, job names and paths with values from the target environment.
- **Use case:** Use during controlled troubleshooting, inventory or pre/post-change validation.
- **Example:** Run the command against the lab target and compare the output with the expected interface, state or resource.
- **Official reference:** https://developer.hashicorp.com/terraform/cli/commands/state/list

> Not lab-verified; confirm permissions and version-specific behavior.
