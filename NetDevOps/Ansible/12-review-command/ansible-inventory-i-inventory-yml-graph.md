---
tags: [cli, ansible]
validation: not-lab-verified
---

# ansible-inventory -i inventory.yml --graph

[English](ansible-inventory-i-inventory-yml-graph.md) · [Español](ansible-inventory-i-inventory-yml-graph.es.md) · [Index](../README.md)

**Platform:** Ansible; verify the exact syntax and release before production use.

## Command

```bash
ansible-inventory -i inventory.yml --graph
```

- **Purpose:** Render the inventory hierarchy in graph form.
- **Arguments:** Replace placeholders, addresses and paths with values from the target environment.
- **Use case:** Use during controlled troubleshooting, inventory or pre/post-change validation.
- **Official reference:** https://docs.ansible.com/ansible/latest/cli/ansible-inventory.html

> Not lab-verified; confirm permissions and version-specific behavior.
