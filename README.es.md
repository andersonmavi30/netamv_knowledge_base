# 🌐 NETAMV Knowledge Base

[🇬🇧 English](README.md) · [🇨🇴 Español](README.es.md)

**Base de conocimiento bilingüe de IT y NetDevOps.** Comandos prácticos, explicación breve de parámetros, filtros de operación y ejemplos sencillos.

## 🌳 Árbol de conocimiento

- 🛡️ **[Firewalls](Firewalls/README.es.md)**
  - ↳ [Fortinet · FortiOS 7.x](Firewalls/Fortinet/README.es.md)
  - ↳ [Palo Alto Networks · PAN-OS](Firewalls/Palo-Alto/README.es.md)
  - ↳ [Check Point · Gaia / Security Gateway](Firewalls/Check-Point/README.es.md)
- 🌐 **[Networking](Networking/README.es.md)**
  - ↳ [Cisco · IOS / IOS XE / NX-OS](Networking/Cisco/README.es.md)
  - ↳ [MikroTik · RouterOS 7.x](Networking/MikroTik/README.es.md)
  - ↳ [Huawei · VRP](Networking/Huawei/README.es.md)
  - ↳ [Aruba · AOS-CX](Networking/Aruba/README.es.md)
  - ↳ [Juniper · Junos OS](Networking/Juniper/README.es.md)
  - ↳ [Dell · OS6 / OS9 / OS10](Networking/Dell/README.es.md)
- ⚖️ **[Load Balancers](Load-Balancers/README.es.md)**
  - ↳ [F5 · BIG-IP TMOS / LTM](Load-Balancers/F5/README.es.md)
- 🖥️ **[Servidores](Servers/README.es.md)**
  - ↳ [Linux · Networking](Servers/Linux/Networking/README.es.md)
    - [RHEL / Rocky Linux / AlmaLinux / Fedora](Servers/Linux/Networking/RHEL-Rocky-AlmaLinux-Fedora/README.es.md)
    - [Debian / Ubuntu Server](Servers/Linux/Networking/Debian-Ubuntu-Server/README.es.md)
  - ↳ [Windows Server · PowerShell](Servers/Windows-Server/README.es.md) — interfaces, rutas, DNS, conectividad TCP, servicios y registros de eventos
-   - 🖥️ **[Virtualización](Virtualization/README.es.md)**
    - [Proxmox VE](Virtualization/Proxmox/README.es.md)
    - [VMware ESXi](Virtualization/VMware-ESXi/README.es.md)
- ⚙️ **[NetDevOps & Network Automation - DevNet](NetDevOps/README.es.md)**
  - ↳ [Python](NetDevOps/Python/README.es.md)
  - ↳ [Git](NetDevOps/Git/README.es.md)
  - ↳ [Docker](NetDevOps/Docker/README.es.md)
  - ↳ [Podman](NetDevOps/Podman/README.es.md)
  - ↳ [Ansible](NetDevOps/Ansible/README.es.md)
  - ↳ [Terraform](NetDevOps/Terraform/README.es.md)
  - ↳ [Kubernetes](NetDevOps/Kubernetes/README.es.md)
  - ↳ [Jenkins](NetDevOps/Jenkins/README.es.md)

Navega por **pilar → fabricante → sistema operativo → categoría de comandos**. Cada fabricante contiene sus guías CLI resumidas.

> **Compatibilidad:** las versiones son orientativas, no una garantía. Revisa la versión instalada y la ayuda contextual (`?`) antes de cambiar un equipo. Los ejemplos son para laboratorios controlados, no procedimientos validados en producción.

## ✍️ Contribuciones

Usa la [plantilla en español](Templates/command-reference.es.md) o [en inglés](Templates/command-reference.md). Cada entrada debe ir al grano: **comando, utilidad, parámetros y ejemplo/filtro real**. No publiques credenciales ni datos de clientes.

## 📄 Licencia

Documentación original © 2026 Anderson Martínez Virviescas · [CC BY 4.0](LICENSE). Las marcas pertenecen a sus titulares.


---

## 🧭 Alcance actual del repositorio

Base de conocimiento CLI bilingüe sobre firewalls, networking, Linux, Git, Docker, Ansible, Python, Podman y NetDevOps.

Este README se mantiene alineado con la implementación y la estructura documental actual del repositorio. Las contribuciones, experimentos y mejoras deben conservar la reproducibilidad, la seguridad y una intención operativa clara.

## ✍️ Autor

**Anderson Martinez Virviescas**  
*Network Administrator | Firewall Administrator | Linux Administrator | NetDevOps - Network Automation Specialist*

## 🛡️ Guías paso a paso de configuración FortiOS

Las [recetas de configuración FortiOS](Firewalls/Fortinet/FortiOS/12-configuration-recipes.es.md) incluyen objetos y grupos, políticas LAN/WAN con SNAT e IP pool, rutas estáticas IPv4 con `edit 0` y VPN IPsec site-to-site IKEv2 basada en rutas (fases 1/2, enrutamiento, políticas bidireccionales y verificación operativa). Cada ejemplo también está en [inglés](Firewalls/Fortinet/FortiOS/12-configuration-recipes.md), con explicación de comandos y precauciones.

> Ejemplos exclusivos de laboratorio, no validados en un FortiGate físico. Reemplazar IP, interfaces y PSK antes de aplicar.

## 🔐 Laboratorio VPN IPsec FortiGate a FortiGate (CLI)

- **[Guía paso a paso de VPN sitio a sitio — Español](Firewalls/Fortinet/FortiOS/13-ipsec-site-to-site.es.md)**
- **[Full site-to-site VPN walkthrough — English](Firewalls/Fortinet/FortiOS/13-ipsec-site-to-site.md)**

Incluye ambos equipos (sede y sucursal): requisitos, objetos de dirección, fase 1 IKEv2, fase 2 IPsec, rutas con `edit 0`, políticas en ambos sentidos, consideraciones NAT y verificación. Los ejemplos son de laboratorio y requieren IP, interfaces y PSK privadas propias.

## 📚 Referencias de firewalls actualizadas

- [Fortinet: referencia CLI completa en una página](Firewalls/Fortinet/README.es.md)
- [Palo Alto Networks: VPN sitio a sitio por CLI](Firewalls/Palo-Alto/PAN-OS/11-ipsec-site-to-site.es.md)

## 🔐 Check Point: gestión por CLI y VPN

- [Check Point — 15 recetas CLI, NAT y VPN IPsec sitio a sitio](Firewalls/Check-Point/Gaia/09-management-cli-vpn-lab.es.md)
- [English guide](Firewalls/Check-Point/Gaia/09-management-cli-vpn-lab.md)
