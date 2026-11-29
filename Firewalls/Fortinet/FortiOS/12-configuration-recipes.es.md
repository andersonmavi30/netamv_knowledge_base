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


## 4. Crear una política de LAN a WAN

**Objetivo:** Permitir HTTPS/DNS desde LAN a WAN aplicando SNAT con la IP de interfaz.

**Pasos (CLI):**

```text
config firewall policy
    edit 0
        set name "LAB-LAN-TO-WAN"
        set srcintf "port2"
        set dstintf "port1"
        set srcaddr "LAB-LOCAL"
        set dstaddr "all"
        set action accept
        set schedule "always"
        set service "HTTPS" "DNS"
        set nat enable
        set logtraffic all
    next
end
```

- **Parámetros:** `edit 0`: nuevo ID de política; `srcintf/dstintf`: sentido; `srcaddr/dstaddr`: objetos; `service`: protocolos autorizados; `nat`: SNAT de interfaz; `logtraffic`: registros.
- **Caso de uso:** Permitir salida controlada a internet desde la LAN del laboratorio.
- **Verificación:** `show firewall policy` — Revisar la entrada y el ID asignado.
- **Precaución:** Adaptar interfaces y redes alcanzables. El orden de políticas y el SNAT centralizado pueden cambiar el comportamiento. Revisar impactos antes de producción.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Pendiente de validación en laboratorio.

## 5. Crear un IP pool NAT tipo overload

**Objetivo:** Definir un pool SNAT explícito para tráfico saliente de laboratorio.

**Pasos (CLI):**

```text
config firewall ippool
    edit "POOL-LAB-WAN"
        set type overload
        set startip 198.51.100.50
        set endip 198.51.100.50
        set arp-reply disable
    next
end
```

- **Parámetros:** `type overload`: compartir IP con puertos; `startip/endip`: rango del pool; `arp-reply disable`: no responder ARP en este ejemplo.
- **Caso de uso:** Documentar SNAT con pool antes de asociarlo a una política.
- **Verificación:** `show firewall ippool POOL-LAB-WAN` — Revisar la entrada y el ID asignado.
- **Precaución:** Adaptar interfaces y redes alcanzables. El orden de políticas y el SNAT centralizado pueden cambiar el comportamiento. Revisar impactos antes de producción.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Pendiente de validación en laboratorio.

## 6. Aplicar el IP pool NAT en una política

**Objetivo:** Crear una política de salida que utilice el pool IP definido anteriormente.

**Pasos (CLI):**

```text
config firewall policy
    edit 0
        set name "LAB-LAN-SNAT-POOL"
        set srcintf "port2"
        set dstintf "port1"
        set srcaddr "LAB-LOCAL"
        set dstaddr "all"
        set action accept
        set schedule "always"
        set service "HTTPS"
        set nat enable
        set ippool enable
        set poolname "POOL-LAB-WAN"
        set logtraffic all
    next
end
```

- **Parámetros:** `ippool enable`: usar NAT por pool; `poolname`: elegir pool; `edit 0`: nueva política; `nat enable`: activar SNAT.
- **Caso de uso:** Controlar la IP de origen pública de ciertos flujos HTTPS.
- **Verificación:** `show firewall policy` — Revisar la entrada y el ID asignado.
- **Precaución:** Adaptar interfaces y redes alcanzables. El orden de políticas y el SNAT centralizado pueden cambiar el comportamiento. Revisar impactos antes de producción.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Pendiente de validación en laboratorio.

## 7. Agregar una ruta estática con edit 0

**Objetivo:** Crear una ruta IPv4 nueva sin seleccionar un ID de ruta existente.

**Pasos (CLI):**

```text
config router static
    edit 0
        set dst 203.0.113.0 255.255.255.0
        set gateway 198.51.100.1
        set device "port1"
        set distance 10
        set comment "Documentation-only lab route"
    next
end
```

- **Parámetros:** `edit 0`: asignar siguiente entrada libre; `dst`: red destino; `gateway`: siguiente salto alcanzable; `device`: interfaz; `distance`: distancia administrativa.
- **Caso de uso:** Enrutar una red de documentación hacia un gateway WAN de laboratorio.
- **Verificación:** `get router info routing-table all` — Revisar la entrada y el ID asignado.
- **Precaución:** Adaptar interfaces y redes alcanzables. El orden de políticas y el SNAT centralizado pueden cambiar el comportamiento. Revisar impactos antes de producción.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Pendiente de validación en laboratorio.
