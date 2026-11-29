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

## 2. Crear el objeto IPv4 remoto

**Objetivo:** Crear el objeto de red destino para una VPN IPsec site-to-site.

**Pasos (CLI):**

```text
config firewall address
    edit "LAB-REMOTE"
        set subnet 10.20.20.0 255.255.255.0
        set comment "Remote VPN laboratory network"
    next
end
```

- **Parámetros:** `edit`: nombre del objeto; `set subnet`: red remota y máscara; `next/end`: guardar.
- **Caso de uso:** Usar la subred remota en reglas de VPN entrantes y salientes.
- **Verificación:** `show firewall address LAB-REMOTE`
- **Precaución:** Confirmar nombres, VDOM y referencias previas; no sobrescribir configuraciones de producción sin revisar.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Pendiente de validación en laboratorio.

## 3. Crear un grupo con objetos existentes

**Objetivo:** Agrupar objetos de dirección ya existentes.

**Pasos (CLI):**

```text
config firewall addrgrp
    edit "GRP-LAB-NETWORKS"
        set member "LAB-LOCAL" "LAB-REMOTE"
        set comment "Example group for lab references"
    next
end
```

- **Parámetros:** `edit`: nombre del grupo; `set member`: reemplaza la lista completa de miembros; `set comment`: descripción; `next/end`: guardar.
- **Caso de uso:** Simplificar políticas o revisiones de inventario de varias redes.
- **Verificación:** `show firewall addrgrp GRP-LAB-NETWORKS`
- **Precaución:** Confirmar nombres, VDOM y referencias previas; no sobrescribir configuraciones de producción sin revisar.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Pendiente de validación en laboratorio.

