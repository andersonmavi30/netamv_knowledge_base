---
tags: [cli, fortinet, fortios, ipsec, vpn, site-to-site]
validation: not-lab-verified
---
# 🔐 VPN IPsec sitio a sitio — dos FortiGate, guía CLI completa

[🇬🇧 English](13-ipsec-site-to-site.md) · [🇨🇴 Español](13-ipsec-site-to-site.es.md) · [↩ Índice FortiOS](README.es.md)

**Topología:** sede principal WAN `port1` = 198.51.100.10; LAN `port2` = 10.10.10.0/24. Sucursal WAN `port1` = 203.0.113.20; LAN `port2` = 10.20.20.0/24. IPsec route-based IKEv2, autenticación PSK, VDOM único, NAT por política (SNAT central deshabilitado). Las IP WAN son **reservadas para documentación y no enrutan en Internet**. Reemplazar por IP reales alcanzables. Cada equipo requiere WAN/LAN y ruta predeterminada operativas, accesibilidad UDP 500/4500 y ESP, y redes sin solapamiento. No ejecutar en producción sin adaptar.

**Orden:** requisitos → objetos de ambos sitios → IKE/ESP/ruta/políticas sede → IKE/ESP/ruta/políticas sucursal → verificaciones. Usar la misma PSK fuerte, privada y almacenada con seguridad, nunca el texto del ejemplo.

## Paso 1 — Revisar requisitos previos en ambos FortiGate

- **Objetivo:** Confirmar versión, direcciones WAN/LAN y conectividad antes de configurar.
- **Ejecutar en:** ambos FortiGate

```text
get system status
get system interface
get router info routing-table all
get vpn ipsec tunnel summary
```

- **Parámetros:** `get system status`: versión; `get system interface`: IP de interfaces; `get router info routing-table all`: rutas; `get vpn ipsec tunnel summary`: túneles existentes.
- **Caso de uso / validación:** En ambos FortiGate, registrar WAN port1, LAN port2 y ruta por defecto. Confirmar alcance del peer por el proveedor.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Pendiente de validación en laboratorio; revisar versión y configuración existente.

## Paso 2 — Crear objetos de red local y remota en sede principal

- **Objetivo:** Crear objetos de dirección para origen en sede principal y destino sucursal.
- **Ejecutar en:** FortiGate sede principal

```text
config firewall address
    edit "S2S-HQ-LAN"
        set subnet 10.10.10.0 255.255.255.0
    next
    edit "S2S-BR-LAN"
        set subnet 10.20.20.0 255.255.255.0
    next
end
```

- **Parámetros:** `edit`: nombre; `set subnet`: red y máscara; `next`: guardar objeto; `end`: salir.
- **Caso de uso / validación:** Reuse these objects in HQ's outgoing and incoming VPN policies.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Pendiente de validación en laboratorio; revisar versión y configuración existente.

## Paso 3 — Crear objetos locales y remotos en sucursal

- **Objetivo:** Preparar los objetos de las dos redes en el FortiGate de sucursal.
- **Ejecutar en:** FortiGate sucursal

```text
config firewall address
    edit "S2S-BR-LAN"
        set subnet 10.20.20.0 255.255.255.0
    next
    edit "S2S-HQ-LAN"
        set subnet 10.10.10.0 255.255.255.0
    next
end
```

- **Parámetros:** `edit`: crear/seleccionar objeto; `set subnet`: red protegida; `next/end`: guardar y salir.
- **Caso de uso / validación:** The branch uses 10.20.20.0/24 as source and 10.10.10.0/24 as destination.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Pendiente de validación en laboratorio; revisar versión y configuración existente.


## Paso 4 — Configurar fase 1 IKEv2 en sede

- **Objetivo:** Crear el peer IKE de sede y desactivar rutas automáticas para instalar una ruta explícita.
- **Ejecutar en:** FortiGate sede principal

```text
config vpn ipsec phase1-interface
    edit "S2S-HQ-BR"
        set interface "port1"
        set ike-version 2
        set remote-gw 203.0.113.20
        set proposal aes256-sha256
        set dhgrp 14
        set add-route disable
        set psksecret "REPLACE_WITH_PRIVATE_PSK"
    next
end
```

- **Parámetros:** `interface`: WAN; `ike-version 2`: IKEv2; `remote-gw`: WAN sucursal; `proposal`: cifrado/integridad IKE; `dhgrp`: grupo DH; `add-route disable`: ruta manual; `psksecret`: clave compartida.
- **Verificación:** `show vpn ipsec phase1-interface S2S-HQ-BR`
- **Caso de uso:** Usar la misma PSK fuerte en sucursal y confirmar IP/algoritmos.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Pendiente de validación en laboratorio; adaptar claves, interfaces WAN e IP a cada sede.

## Paso 5 — Configurar fase 2 IPsec en sede

- **Objetivo:** Vincular fase 2 con selectores origen sede y destino sucursal.
- **Ejecutar en:** FortiGate sede principal

```text
config vpn ipsec phase2-interface
    edit "S2S-HQ-BR-P2"
        set phase1name "S2S-HQ-BR"
        set proposal aes256-sha256
        set pfs enable
        set dhgrp 14
        set src-subnet 10.10.10.0 255.255.255.0
        set dst-subnet 10.20.20.0 255.255.255.0
        set auto-negotiate enable
    next
end
```

- **Parámetros:** `phase1name`: túnel asociado; `proposal`: ESP; `pfs/dhgrp`: secreto perfecto; `src-subnet/dst-subnet`: selectores; `auto-negotiate`: iniciar fase 2.
- **Verificación:** `show vpn ipsec phase2-interface S2S-HQ-BR-P2`
- **Caso de uso:** Confirmar cifrado idéntico en sucursal y selectores invertidos.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Pendiente de validación en laboratorio; adaptar claves, interfaces WAN e IP a cada sede.

## Paso 6 — Instalar ruta estática hacia sucursal en sede

- **Objetivo:** Enviar tráfico hacia la red sucursal mediante interfaz virtual IPsec.
- **Ejecutar en:** FortiGate sede principal

```text
config router static
    edit 0
        set dst 10.20.20.0 255.255.255.0
        set device "S2S-HQ-BR"
        set comment "S2S branch LAN via IPsec"
    next
end
```

- **Parámetros:** `edit 0`: crea ID nuevo; `dst`: LAN remota; `device`: interfaz IPsec; `comment`: descripción; no se requiere gateway en este ejemplo.
- **Verificación:** `get router info routing-table all`
- **Caso de uso:** Verificar selección de ruta y registrar el ID real asignado.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Pendiente de validación en laboratorio; adaptar claves, interfaces WAN e IP a cada sede.

## Paso 7 — Crear política LAN a IPsec en sede

- **Objetivo:** Permitir tráfico iniciado desde sede hacia sucursal sin NAT.
- **Ejecutar en:** FortiGate sede principal

```text
config firewall policy
    edit 0
        set name "S2S-HQ-TO-BR"
        set srcintf "port2"
        set dstintf "S2S-HQ-BR"
        set srcaddr "S2S-HQ-LAN"
        set dstaddr "S2S-BR-LAN"
        set action accept
        set schedule "always"
        set service "PING" "HTTPS"
        set nat disable
        set logtraffic all
    next
end
```

- **Parámetros:** `edit 0`: ID nuevo; `srcintf/dstintf`: LAN a VPN; `srcaddr/dstaddr`: objetos; `service`: PING/HTTPS; `nat disable`: sin traducción; `logtraffic all`: registrar tráfico.
- **Verificación:** `show firewall policy`
- **Caso de uso:** Autorizar sesiones sede-sucursal; revisar orden de las políticas.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Pendiente de validación en laboratorio; confirmar prioridad de políticas, cifrado y VDOM.

## Paso 8 — Crear política IPsec a LAN en sede

- **Objetivo:** Permitir que sucursal inicie nuevas sesiones hacia la LAN de sede.
- **Ejecutar en:** FortiGate sede principal

```text
config firewall policy
    edit 0
        set name "S2S-BR-TO-HQ"
        set srcintf "S2S-HQ-BR"
        set dstintf "port2"
        set srcaddr "S2S-BR-LAN"
        set dstaddr "S2S-HQ-LAN"
        set action accept
        set schedule "always"
        set service "PING" "HTTPS"
        set nat disable
        set logtraffic all
    next
end
```

- **Parámetros:** `srcintf/dstintf`: VPN a LAN; `srcaddr/dstaddr`: remoto a local; `service`: servicios autorizados; `nat disable`: sin SNAT.
- **Verificación:** `show firewall policy`
- **Caso de uso:** Solo para sesiones iniciadas desde sucursal; el retorno de sesiones establecidas es stateful.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Pendiente de validación en laboratorio; confirmar prioridad de políticas, cifrado y VDOM.

## Paso 9 — Configurar fase 1 IKEv2 en sucursal

- **Objetivo:** Crear fase 1 recíproca apuntando a la WAN de sede.
- **Ejecutar en:** FortiGate sucursal

```text
config vpn ipsec phase1-interface
    edit "S2S-BR-HQ"
        set interface "port1"
        set ike-version 2
        set remote-gw 198.51.100.10
        set proposal aes256-sha256
        set dhgrp 14
        set add-route disable
        set psksecret "REPLACE_WITH_PRIVATE_PSK"
    next
end
```

- **Parámetros:** `interface`: WAN sucursal; `ike-version`: IKEv2; `remote-gw`: WAN sede; `proposal/dhgrp`: iguales a sede; `add-route disable`: ruta manual; `psksecret`: PSK compartida.
- **Verificación:** `show vpn ipsec phase1-interface S2S-BR-HQ`
- **Caso de uso:** Usar la misma PSK generada de forma segura y propuestas IKE compatibles.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Pendiente de validación en laboratorio; confirmar prioridad de políticas, cifrado y VDOM.

## Paso 10 — Configurar fase 2 IPsec en sucursal

- **Objetivo:** Crear selectores de fase 2 invertidos respecto a sede, con ESP y PFS compatibles.
- **Ejecutar en:** FortiGate sucursal

```text
config vpn ipsec phase2-interface
    edit "S2S-BR-HQ-P2"
        set phase1name "S2S-BR-HQ"
        set proposal aes256-sha256
        set pfs enable
        set dhgrp 14
        set src-subnet 10.20.20.0 255.255.255.0
        set dst-subnet 10.10.10.0 255.255.255.0
        set auto-negotiate enable
    next
end
```

- **Parámetros:** `phase1name`: túnel; `proposal`: ESP; `pfs/dhgrp`: PFS; `src-subnet`: LAN sucursal; `dst-subnet`: LAN sede; `auto-negotiate`: iniciar fase 2.
- **Verificación:** `show vpn ipsec phase2-interface S2S-BR-HQ-P2`
- **Caso de uso:** Comprobar propuesta y selectores inversos.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Pendiente de validación en laboratorio; revisar equipo, versión, VDOM y orden de políticas.

## Paso 11 — Instalar ruta sucursal hacia LAN de sede

- **Objetivo:** Enrutar tráfico hacia sede mediante interfaz IPsec virtual de sucursal.
- **Ejecutar en:** FortiGate sucursal

```text
config router static
    edit 0
        set dst 10.10.10.0 255.255.255.0
        set device "S2S-BR-HQ"
        set comment "HQ LAN over IPsec"
    next
end
```

- **Parámetros:** `edit 0`: asignar ID; `dst`: LAN sede; `device`: interfaz IPsec; `comment`: descripción.
- **Verificación:** `get router info routing-table all`
- **Caso de uso:** Registrar ID real y verificar preferencia de ruta.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Pendiente de validación en laboratorio; revisar equipo, versión, VDOM y orden de políticas.

## Paso 12 — Crear política LAN a IPsec en sucursal

- **Objetivo:** Permitir sesiones desde LAN de sucursal hacia sede sin NAT.
- **Ejecutar en:** FortiGate sucursal

```text
config firewall policy
    edit 0
        set name "S2S-BR-TO-HQ"
        set srcintf "port2"
        set dstintf "S2S-BR-HQ"
        set srcaddr "S2S-BR-LAN"
        set dstaddr "S2S-HQ-LAN"
        set action accept
        set schedule "always"
        set service "PING" "HTTPS"
        set nat disable
        set logtraffic all
    next
end
```

- **Parámetros:** `edit 0`: ID nuevo; `srcintf/dstintf`: LAN/VPN; `srcaddr/dstaddr`: redes protegidas; `service`: PING, HTTPS; `nat disable`: conservar IP.
- **Verificación:** `show firewall policy`
- **Caso de uso:** Colocar con prioridad correcta respecto a reglas generales.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Pendiente de validación en laboratorio; revisar equipo, versión, VDOM y orden de políticas.

## Paso 13 — Crear política IPsec a LAN en sucursal

- **Objetivo:** Permitir que sede inicie sesiones nuevas hacia LAN de sucursal con objetos correctos.
- **Ejecutar en:** FortiGate sucursal

```text
config firewall policy
    edit 0
        set name "S2S-HQ-TO-BR"
        set srcintf "S2S-BR-HQ"
        set dstintf "port2"
        set srcaddr "S2S-HQ-LAN"
        set dstaddr "S2S-BR-LAN"
        set action accept
        set schedule "always"
        set service "PING" "HTTPS"
        set nat disable
        set logtraffic all
    next
end
```

- **Parámetros:** `srcintf/dstintf`: VPN a LAN; `srcaddr/dstaddr`: redes sede/sucursal; `nat disable`: sin SNAT; `service`: limitar a servicios de prueba.
- **Verificación:** `show firewall policy`
- **Caso de uso:** El retorno de sesiones existentes es stateful; esta política permite sesiones iniciadas desde sede.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Pendiente de validación en laboratorio. Capturar solo tráfico autorizado y detener los diagnósticos al terminar.

## Paso 14 — Validar túnel S2S y diagnosticar problemas comunes

- **Objetivo:** Validar SA IKE/ESP, selectores, rutas y visibilidad de tráfico en ambos equipos.
- **Ejecutar en:** ambos FortiGate

```text
get vpn ipsec tunnel summary
diagnose vpn tunnel list
get router info routing-table all
diagnose sniffer packet any 'host 10.10.10.10 and host 10.20.20.10' 4 10 a
```

- **Parámetros:** `get vpn ipsec tunnel summary`: estado resumido; `diagnose vpn tunnel list`: fase 2 y contadores; `get router info routing-table all`: rutas; `diagnose sniffer packet`: captura; `any`: interfaces; filtro: hosts de prueba; `4`: detalle; `10`: diez paquetes; `a`: tiempo absoluto.
- **Verificación:** `get vpn ipsec tunnel summary`
- **Caso de uso:** Generar PING/HTTPS autorizado entre hosts de prueba; revisar firewall local y rutas de retorno. Si falla: WAN peer/UDP 500/4500, PSK, propuestas, selectores y prioridad de reglas; la captura puede incluir datos sensibles.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/913287/basic-site-to-site-vpn-with-pre-shared-key

> Pendiente de validación en laboratorio. Capturar solo tráfico autorizado y detener los diagnósticos al terminar.
