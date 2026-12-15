# 🌐 NETAMV Knowledge Base

[🇬🇧 English](README.md) · [🇨🇴 Español](README.es.md)

**Bilingual IT & NetDevOps CLI knowledge base.** Practical commands, concise flag explanations, operational filters and short examples.

## 🌳 Knowledge tree

- 🛡️ **[Firewalls](Firewalls/README.md)**
  - ↳ [Fortinet · FortiOS 7.x](Firewalls/Fortinet/README.md)
  - ↳ [Palo Alto Networks · PAN-OS](Firewalls/Palo-Alto/README.md)
  - ↳ [Check Point · Gaia / Security Gateway](Firewalls/Check-Point/README.md)
- 🌐 **[Networking](Networking/README.md)**
  - ↳ [Cisco · IOS / IOS XE / NX-OS](Networking/Cisco/README.md)
  - ↳ [MikroTik · RouterOS 7.x](Networking/MikroTik/README.md)
  - ↳ [Huawei · VRP](Networking/Huawei/README.md)
  - ↳ [Aruba · AOS-CX](Networking/Aruba/README.md)
  - ↳ [Juniper · Junos OS](Networking/Juniper/README.md)
  - ↳ [Dell · OS6 / OS9 / OS10](Networking/Dell/README.md)
- ⚖️ **[Load Balancers](Load-Balancers/README.md)**
  - ↳ [F5 · BIG-IP TMOS / LTM](Load-Balancers/F5/README.md)
- 🖥️ **[Servers](Servers/README.md)**
  - ↳ [Linux · Networking](Servers/Linux/Networking/README.md)
    - [RHEL / Rocky Linux / AlmaLinux / Fedora](Servers/Linux/Networking/RHEL-Rocky-AlmaLinux-Fedora/README.md)
    - [Debian / Ubuntu Server](Servers/Linux/Networking/Debian-Ubuntu-Server/README.md)
  - ↳ [Windows Server · PowerShell](Servers/Windows-Server/README.md)
-   - 🖥️ **[Virtualization](Virtualization/README.md)**
    - [Proxmox VE](Virtualization/Proxmox/README.md)
    - [VMware ESXi](Virtualization/VMware-ESXi/README.md)
- ⚙️ **[NetDevOps & Network Automation - DevNet](NetDevOps/README.md)**
  - ↳ [Python](NetDevOps/Python/README.md)
  - ↳ [Git](NetDevOps/Git/README.md)
  - ↳ [Docker](NetDevOps/Docker/README.md)
  - ↳ [Podman](NetDevOps/Podman/README.md)
  - ↳ [Ansible](NetDevOps/Ansible/README.md)
  - ↳ [Terraform](NetDevOps/Terraform/README.md)
  - ↳ [Kubernetes](NetDevOps/Kubernetes/README.md)
  - ↳ [Jenkins](NetDevOps/Jenkins/README.md)

Choose a **pillar → vendor → operating system → command topic**. Each vendor page links to its short CLI references.

> **Compatibility:** OS versions are guidelines, not guarantees. Use the device's version command and contextual CLI help (`?`) before applying any change. Configuration examples are for controlled lab use, not validated production procedures.

## ✍️ Contributing

Use the [English](Templates/command-reference.md) or [Spanish](Templates/command-reference.es.md) template. Keep every entry focused: **command, purpose, options, practical example/filter**. Do not publish credentials, client IP addresses or confidential configuration.

## 📄 License

Original documentation © 2026 Anderson Martínez Virviescas · [CC BY 4.0](LICENSE). Trademarks belong to their owners.


---

## 🧭 Current repository scope

Bilingual CLI knowledge base covering firewalls, networking, Linux, Git, Docker, Ansible, Python, Podman and NetDevOps.

This README is kept aligned with the repository’s current implementation and documentation structure. Contributions, experiments and improvements should preserve reproducibility, security and clear operational intent.

## ✍️ Author

**Anderson Martinez Virviescas**  
*Network Administrator | Firewall Administrator | Linux Administrator | NetDevOps - Network Automation Specialist*

## 🛡️ FortiOS configuration walkthroughs

The [FortiOS step-by-step configuration recipes](Firewalls/Fortinet/FortiOS/12-configuration-recipes.md) document address objects and groups, LAN/WAN and IP-pool SNAT policies, IPv4 static routes with `edit 0`, and route-based IKEv2 IPsec site-to-site VPNs (phase 1/2, routing, bidirectional policy and operational verification). Every example has a [Spanish counterpart](Firewalls/Fortinet/FortiOS/12-configuration-recipes.es.md), command context and lab-safety notes.

> Lab-only examples, not validated on a physical FortiGate. Replace sample networks, interface names and the PSK before execution.

## 🔐 FortiGate-to-FortiGate IPsec VPN lab (CLI)

- **[Complete step-by-step site-to-site VPN walkthrough — English](Firewalls/Fortinet/FortiOS/13-ipsec-site-to-site.md)**
- **[Guía completa VPN sitio a sitio — Español](Firewalls/Fortinet/FortiOS/13-ipsec-site-to-site.es.md)**

Includes both peers (HQ and branch): prerequisites, address objects, IKEv2 phase 1, IPsec phase 2, `edit 0` routes, firewall policies in both directions, NAT handling, and operational validation. The examples are for a lab and require site-specific interfaces/IPs and a private PSK.

## 📚 Updated firewall references

- [Fortinet complete one-page CLI quick reference](Firewalls/Fortinet/README.md)
- [Palo Alto Networks site-to-site VPN — complete CLI guide](Firewalls/Palo-Alto/PAN-OS/11-ipsec-site-to-site.md)

## 🔐 Check Point Management CLI / VPN guide

- [Check Point — 15 bilingual CLI recipes, NAT and IPsec site-to-site VPN](Firewalls/Check-Point/Gaia/09-management-cli-vpn-lab.md)
- [Guía en español](Firewalls/Check-Point/Gaia/09-management-cli-vpn-lab.es.md)
