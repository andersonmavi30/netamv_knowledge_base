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

## 8. Configurar fase 1 de VPN IPsec route-based (IKEv2)

**Objetivo:** Definir el extremo IKEv2 y parámetros criptográficos para un peer remoto estático.

**Pasos (CLI):**

```text
config vpn ipsec phase1-interface
    edit "VPN-LAB-BRANCH"
        set interface "port1"
        set ike-version 2
        set remote-gw 203.0.113.2
        set proposal aes256-sha256
        set dhgrp 14
        set psksecret "REPLACE_WITH_A_STRONG_UNIQUE_PSK"
    next
end
```

- **Parámetros:** `interface`: WAN física; `ike-version 2`: IKEv2; `remote-gw`: IP del peer; `proposal`: cifrado/integridad; `dhgrp`: grupo Diffie–Hellman; `psksecret`: secreto compartido.
- **Caso de uso:** Preparar un enlace de laboratorio con IKE compatible en ambos extremos.
- **Verificación:** `show vpn ipsec phase1-interface VPN-LAB-BRANCH`
- **Precaución:** Las IP son ejemplos reservados para documentación. El peer requiere configuración simétrica y una clave fuerte autorizada; revisar WAN, redes solapadas y orden de políticas. Restringir `ALL` en producción.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Pendiente de validación en laboratorio.

## 9. Configurar fase 2 IPsec con selectores de subred

**Objetivo:** Definir cifrado de datos y selectores de tráfico local/remoto.

**Pasos (CLI):**

```text
config vpn ipsec phase2-interface
    edit "VPN-LAB-BRANCH-P2"
        set phase1name "VPN-LAB-BRANCH"
        set proposal aes256-sha256
        set pfs enable
        set dhgrp 14
        set src-subnet 10.10.10.0 255.255.255.0
        set dst-subnet 10.20.20.0 255.255.255.0
        set auto-negotiate enable
    next
end
```

- **Parámetros:** `phase1name`: fase 1 asociada; `proposal`: ESP; `pfs/dhgrp`: secreto perfecto; `src-subnet/dst-subnet`: selectores; `auto-negotiate`: iniciar fase 2.
- **Caso de uso:** Hacer coincidir selectores en el peer remoto, invirtiendo los roles local/remoto.
- **Verificación:** `show vpn ipsec phase2-interface VPN-LAB-BRANCH-P2`
- **Precaución:** Las IP son ejemplos reservados para documentación. El peer requiere configuración simétrica y una clave fuerte autorizada; revisar WAN, redes solapadas y orden de políticas. Restringir `ALL` en producción.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Pendiente de validación en laboratorio.

## 10. Agregar ruta estática por la interfaz virtual IPsec

**Objetivo:** Enrutar la subred de la sucursal por la interfaz IPsec route-based.

**Pasos (CLI):**

```text
config router static
    edit 0
        set dst 10.20.20.0 255.255.255.0
        set device "VPN-LAB-BRANCH"
        set comment "Route lab remote network over IPsec"
    next
end
```

- **Parámetros:** `edit 0`: nueva ruta; `dst`: red remota; `device`: interfaz virtual IPsec; omitir `gateway` en este ejemplo route-based.
- **Caso de uso:** Establecer ruta explícita a la red remota cuando no se usa creación automática de rutas.
- **Verificación:** `get router info routing-table all`
- **Precaución:** Las IP son ejemplos reservados para documentación. El peer requiere configuración simétrica y una clave fuerte autorizada; revisar WAN, redes solapadas y orden de políticas. Restringir `ALL` en producción.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Pendiente de validación en laboratorio.

## 11. Permitir tráfico LAN a VPN sin NAT

**Objetivo:** Permitir sesiones originadas en LAN hacia el túnel IPsec sin traducir origen.

**Pasos (CLI):**

```text
config firewall policy
    edit 0
        set name "LAB-LAN-TO-IPSEC"
        set srcintf "port2"
        set dstintf "VPN-LAB-BRANCH"
        set srcaddr "LAB-LOCAL"
        set dstaddr "LAB-REMOTE"
        set action accept
        set schedule "always"
        set service "ALL"
        set nat disable
        set logtraffic all
    next
end
```

- **Parámetros:** `srcintf/dstintf`: LAN/túnel; `srcaddr/dstaddr`: redes; `service ALL`: servicios amplios solo en laboratorio; `nat disable`: preservar IP origen.
- **Caso de uso:** Probar acceso LAN a sucursal después de disponer de peer y ruta.
- **Verificación:** `show firewall policy`
- **Precaución:** Las IP son ejemplos reservados para documentación. El peer requiere configuración simétrica y una clave fuerte autorizada; revisar WAN, redes solapadas y orden de políticas. Restringir `ALL` en producción.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Pendiente de validación en laboratorio.

## 12. Permitir sesiones VPN a LAN sin NAT

**Objetivo:** Permitir sesiones iniciadas por la sucursal remota; el retorno de sesiones iniciadas desde LAN es stateful y no requiere esta segunda regla.

**Pasos (CLI):**

```text
config firewall policy
    edit 0
        set name "LAB-IPSEC-TO-LAN"
        set srcintf "VPN-LAB-BRANCH"
        set dstintf "port2"
        set srcaddr "LAB-REMOTE"
        set dstaddr "LAB-LOCAL"
        set action accept
        set schedule "always"
        set service "ALL"
        set nat disable
        set logtraffic all
    next
end
```

- **Parámetros:** `srcintf/dstintf`: sentido VPN-LAN; `srcaddr/dstaddr`: redes remota/local; `nat disable`: sin traducción; `edit 0`: nueva política.
- **Caso de uso:** Permitir que la sucursal inicie sesiones autorizadas hacia la sede principal.
- **Verificación:** `show firewall policy`
- **Precaución:** Limitar servicios amplios al laboratorio. Registrar los IDs reales de política/ruta; `edit 0` crea un ID y no identifica la entrada 0 para editarla después. No divulgar PSK reales.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Pendiente de validación en laboratorio.

## 13. Validar objetos, ruta, políticas y túnel IPsec

**Objetivo:** Comprobar objetos, políticas, rutas instaladas y presencia del túnel negociado.

**Pasos (CLI):**

```text
show firewall address LAB-LOCAL
show firewall address LAB-REMOTE
show firewall addrgrp GRP-LAB-NETWORKS
show firewall ippool POOL-LAB-WAN
show firewall policy
get router info routing-table all
get vpn ipsec tunnel summary
diagnose vpn tunnel list
```

- **Parámetros:** `show`: consultar configuración; `get router info`: tabla de rutas operativa; `get vpn ipsec tunnel summary`: resumen VPN; `diagnose vpn tunnel list`: estados y selectores detallados.
- **Caso de uso:** Confirmar la VPN después de configurar el peer remoto y generar tráfico autorizado.
- **Verificación:** `get vpn ipsec tunnel summary`
- **Precaución:** Limitar servicios amplios al laboratorio. Registrar los IDs reales de política/ruta; `edit 0` crea un ID y no identifica la entrada 0 para editarla después. No divulgar PSK reales.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/cli-reference

> Pendiente de validación en laboratorio.

## 🔐 Configuración completa de VPN sitio a sitio (ambos extremos)

Para un **procedimiento numerado completo en dos FortiGate**, consulta la [guía IPsec site-to-site en español](13-ipsec-site-to-site.es.md) o [inglés](13-ipsec-site-to-site.md). Esta página reúne recetas de configuración breves; la guía independiente incluye ambos extremos y verificaciones.
