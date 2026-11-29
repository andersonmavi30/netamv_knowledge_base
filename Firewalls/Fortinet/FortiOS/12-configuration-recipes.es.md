---
tags: [cli, fortinet, fortios, configuration, recipes]
validation: not-lab-verified
---
# 🧪 Recetas de configuración FortiOS — paso a paso

[🇬🇧 English](12-configuration-recipes.md) · [🇨🇴 Español](12-configuration-recipes.es.md) · [↩ FortiOS](README.es.md)

**Alcance del laboratorio:** FortiOS 7.x, un VDOM. Los ejemplos usan IP privadas o reservadas para documentación; reemplaza nombres, interfaces, gateways y secretos por los de tu entorno. La configuración tiene efectos inmediatos. Respalda y verifica sintaxis antes de producción.

## 1. Crear el objeto IPv4 local

**Objetivo:** Crear un objeto reutilizable para políticas LAN y VPN.

**Pasos (CLI):**

```text
config firewall address
    edit "LAB-LOCAL"
        set subnet 10.10.10.0 255.255.255.0
        set comment "Local laboratory network"
    next
end
```

- **Parámetros:** `edit`: nombre; `set subnet`: red/máscara; `set comment`: descripción; `next/end`: guardar/salir.
- **Caso de uso:** Referenciar la red local dentro del grupo que se creará.
- **Verificación:** `show firewall address LAB-LOCAL`
- **Precaución:** Confirmar nombres, VDOM y referencias previas; no sobrescribir configuraciones de producción sin revisar.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Pendiente de validación en laboratorio.

