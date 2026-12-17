---
tags: [cli, ansible]
validation: not-lab-verified
---

# ansible all -i inventory.yml -m ping

[English](ansible-all-i-inventory-yml-m-ping.md) · [Español](ansible-all-i-inventory-yml-m-ping.es.md) · [Index](../README.md)

**Platform:** Ansible; verify the exact syntax and release before production use.

## Command

```bash
ansible all -i inventory.yml -m ping
```

- **Purpose:** Test reachability and Python execution on inventory hosts.
- **Arguments:** Replace placeholders, addresses, job names and paths with values from the target environment.
- **Use case:** Use during controlled troubleshooting, inventory or pre/post-change validation.
- **Example:** Run the command against the lab target and compare the output with the expected interface, state or resource.
- **Official reference:** https://docs.ansible.com/ansible/latest/cli/ansible.html

> Not lab-verified; confirm permissions and version-specific behavior.
