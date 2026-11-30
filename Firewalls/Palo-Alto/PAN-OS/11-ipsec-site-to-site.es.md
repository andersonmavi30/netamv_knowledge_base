---
tags: [cli, palo-alto-networks, pan-os, ipsec, vpn, site-to-site]
validation: not-lab-verified
---
# 🔐 VPN IPsec sitio a sitio PAN-OS — Configuración CLI completa

[🇬🇧 English](11-ipsec-site-to-site.md) · [🇨🇴 Español](11-ipsec-site-to-site.es.md) · [↩ PAN-OS](README.es.md)

**Referencia:** NGFW PAN-OS independiente con virtual router clásico (`default`), vsys local, IKEv2 y VPN route-based. WAN de sede `ethernet1/1` = `198.51.100.10`, LAN `ethernet1/2` = `10.10.10.0/24`; WAN sucursal = `203.0.113.20`, LAN sucursal = `10.20.20.0/24`. Las direcciones WAN son reservadas RFC 5737, **no enrutables en Internet**. Sustituir por IP reales, interfaces Layer3 existentes y comprobar alcance entre peers, virtual routers y zonas. No tocar producción sin respaldo y aprobación.

**Ejecución:** entrar una vez a `configure` en sede y ejecutar `set` de los pasos 1–13 en orden. Revisar candidatos con `show ... | match ...`, y hacer `commit` solo tras aprobación. Se explica **la sede principal** y al final se incluyen **los pasos y comandos recíprocos para la sucursal**. La sintaxis puede requerir ajustes según PAN-OS. Los filtros son `| match` y `| except`, **no `grep` de Linux ni `include` de Cisco**.

## 1. Crear objeto de la sede principal

- **Sirve para:** Crear el objeto de red de la sede principal en el vsys correspondiente.
- **Comando (modo configuración):**

```text
set address S2S-HQ-LAN ip-netmask 10.10.10.0/24
```

- **Parámetros / flags:** `set address`: objeto; `S2S-HQ-LAN`: identificador; `ip-netmask`: red/prefijo.
- **Caso de uso:** Usarlo como origen de la política sede a sucursal.
- **Validación candidata:** `show address S2S-HQ-LAN` (en configuración; opcional `show | match S2S-` como filtro).
- **Referencia oficial:** https://docs.paloaltonetworks.com/network-security/ipsec-vpn/administration/site-to-site-vpn-quick-configs/site-to-site-vpn-with-static-routing

> Pendiente de validación en laboratorio. No ejecutar commit en este paso.

## 2. Crear objeto de la sucursal

- **Sirve para:** Crear el objeto de red de la sucursal para las políticas VPN.
- **Comando (modo configuración):**

```text
set address S2S-BR-LAN ip-netmask 10.20.20.0/24
```

- **Parámetros / flags:** `set address`: crear objeto; `S2S-BR-LAN`: nombre; `ip-netmask`: subred remota.
- **Caso de uso:** Referenciar la red de sucursal como destino de las sesiones salientes.
- **Validación candidata:** `show address S2S-BR-LAN` (en configuración; opcional `show | match S2S-` como filtro).
- **Referencia oficial:** https://docs.paloaltonetworks.com/network-security/ipsec-vpn/administration/site-to-site-vpn-quick-configs/site-to-site-vpn-with-static-routing

> Pendiente de validación en laboratorio. No ejecutar commit en este paso.


## 3. Crear y asociar zona LAN trust

- **Sirve para:** Asociar la interfaz LAN Layer3 existente a una zona trust.

```text
set zone S2S-TRUST network layer3 ethernet1/2
```

- **Parámetros / flags:** `zone S2S-TRUST`: zona; `network layer3`: membresía Layer3; `ethernet1/2`: puerto LAN.
- **Caso de uso:** Controlar tráfico proveniente de la red local protegida.
- **Validación candidata:** `show zone S2S-TRUST`; filtro `show | match S2S-` (`match` de PAN-OS, no `grep`).
- **Precaución:** Revisar si las interfaces pertenecen ya a otra zona; cambiarlas afecta tráfico.
- **Referencia oficial:** https://docs.paloaltonetworks.com/ngfw/getting-started/segment-your-network-using-interfaces-and-zones/configure-interfaces-and-zones-on-the-ngfw

> Pendiente de validación en laboratorio.

## 4. Crear zona VPN y asociar interfaz de túnel

- **Sirve para:** Crear zona de seguridad VPN dedicada y asociar el túnel lógico.

```text
set zone S2S-VPN network layer3 tunnel.1
```

- **Parámetros / flags:** `zone S2S-VPN`: zona VPN; `network layer3`: interfaz Layer3; `tunnel.1`: túnel lógico.
- **Caso de uso:** Aplicar reglas diferenciadas de LAN a VPN y viceversa.
- **Validación candidata:** `show zone S2S-VPN`; filtro `show | match S2S-` (`match` de PAN-OS, no `grep`).
- **Precaución:** Revisar si las interfaces pertenecen ya a otra zona; cambiarlas afecta tráfico.
- **Referencia oficial:** https://docs.paloaltonetworks.com/ngfw/getting-started/segment-your-network-using-interfaces-and-zones/configure-interfaces-and-zones-on-the-ngfw

> Pendiente de validación en laboratorio.

## 5. Crear la interfaz de túnel lógica

- **Sirve para:** Definir la interfaz lógica de una VPN IPsec route-based.

```text
set network interface tunnel units tunnel.1
```

- **Parámetros / flags:** `network interface tunnel`: jerarquía; `units tunnel.1`: identificador.
- **Caso de uso:** Utilizar túnel como salida de ruta estática; no se exige IP de túnel para este ejemplo.
- **Validación candidata:** `show network interface tunnel` (filtrar con `| match tunnel.1` si está disponible en el contexto).
- **Precaución:** El laboratorio usa `virtual-router` clásico; Advanced Routing Engine tiene otras rutas CLI.
- **Referencia oficial:** https://docs.paloaltonetworks.com/network-security/ipsec-vpn/administration/site-to-site-vpn-quick-configs/site-to-site-vpn-with-static-routing

> Pendiente de validación en laboratorio.

## 6. Agregar túnel al virtual router

- **Sirve para:** Asociar tunnel.1 al virtual router clásico existente.

```text
set network virtual-router default interface tunnel.1
```

- **Parámetros / flags:** `virtual-router default`: VR de ejemplo; `interface tunnel.1`: incluir túnel en enrutamiento.
- **Caso de uso:** Permitir instalar la ruta hacia sucursal por tunnel.1.
- **Validación candidata:** `show network virtual-router default` (filtrar con `| match tunnel.1` si está disponible en el contexto).
- **Precaución:** El laboratorio usa `virtual-router` clásico; Advanced Routing Engine tiene otras rutas CLI.
- **Referencia oficial:** https://docs.paloaltonetworks.com/network-security/ipsec-vpn/administration/site-to-site-vpn-quick-configs/site-to-site-vpn-with-static-routing

> Pendiente de validación en laboratorio.

## 7. Definir perfil criptográfico fase 1 IKEv2

- **Sirve para:** Crear una propuesta IKE de fase 1 con cifrado, integridad y DH.

```text
set network ike crypto-profiles ike-crypto-profiles S2S-IKE encryption aes-256-cbc
set network ike crypto-profiles ike-crypto-profiles S2S-IKE hash sha256
set network ike crypto-profiles ike-crypto-profiles S2S-IKE dh-group group14
set network ike crypto-profiles ike-crypto-profiles S2S-IKE lifetime hours 8
```

- **Parámetros / flags:** `encryption`: AES-256-CBC; `hash`: SHA-256; `dh-group`: grupo14; `lifetime hours 8`: duración SA.
- **Caso de uso:** Negociar parámetros compatibles entre los dos extremos VPN.
- **Validación candidata:** `show network ike crypto-profiles ike-crypto-profiles S2S-IKE`; `show | match S2S-` es un filtro textual y no valida negociación.
- **Precaución:** Ambos peers deben coincidir en IKE y ESP; revisar la sintaxis con `?` según PAN-OS.
- **Referencia oficial:** https://docs.paloaltonetworks.com/network-security/ipsec-vpn/administration/set-up-site-to-site-vpn

> Pendiente de validación en laboratorio.

## 8. Definir perfil criptográfico IPsec fase 2

- **Sirve para:** Definir cifrado ESP, integridad, PFS y duración de SA.

```text
set network ike crypto-profiles ipsec-crypto-profiles S2S-ESP esp encryption aes-256-cbc
set network ike crypto-profiles ipsec-crypto-profiles S2S-ESP esp authentication sha256
set network ike crypto-profiles ipsec-crypto-profiles S2S-ESP dh-group group14
set network ike crypto-profiles ipsec-crypto-profiles S2S-ESP lifetime hours 1
```

- **Parámetros / flags:** `esp encryption`: AES-256-CBC; `esp authentication`: SHA-256; `dh-group`: PFS grupo14; `lifetime`: horas.
- **Caso de uso:** Igualar parámetros fase 2 en sucursal para evitar fallas de negociación.
- **Validación candidata:** `show network ike crypto-profiles ipsec-crypto-profiles S2S-ESP`; `show | match S2S-` es un filtro textual y no valida negociación.
- **Precaución:** Ambos peers deben coincidir en IKE y ESP; revisar la sintaxis con `?` según PAN-OS.
- **Referencia oficial:** https://docs.paloaltonetworks.com/network-security/ipsec-vpn/administration/set-up-site-to-site-vpn

> Pendiente de validación en laboratorio.

## 9. Configurar gateway IKEv2 hacia sucursal

- **Sirve para:** Definir autenticación IKEv2, WAN local, peer remoto y perfil de cifrado.

```text
set network ike gateway S2S-BRANCH authentication pre-shared-key key REPLACE_WITH_PRIVATE_STRONG_PSK
set network ike gateway S2S-BRANCH local-address interface ethernet1/1
set network ike gateway S2S-BRANCH local-address ip 198.51.100.10
set network ike gateway S2S-BRANCH peer-address ip 203.0.113.20
set network ike gateway S2S-BRANCH protocol ikev2 ike-crypto-profile S2S-IKE
```

- **Parámetros / flags:** `authentication pre-shared-key key`: secreto; `local-address`: interfaz/IP propia; `peer-address`: WAN remota; `protocol ikev2`: perfil IKEv2.
- **Caso de uso:** Establecer SA IKE con sucursal usando PSK y perfil coincidentes.
- **Validación candidata:** `show network ike gateway S2S-BRANCH`; filtro `show | match S2S-` para localizar la configuración.
- **Precaución:** La PSK es un marcador ficticio. Nunca guardar PSK reales en Git ni pegar comandos sin validar; ambas IP deben ser alcanzables.
- **Referencia oficial:** https://docs.paloaltonetworks.com/network-security/ipsec-vpn/administration/set-up-site-to-site-vpn

> Pendiente de validación en laboratorio.

## 10. Crear túnel IPsec basado en rutas

- **Sirve para:** Vincular tunnel.1 al gateway IKE y perfil ESP.

```text
set network tunnel ipsec S2S-IPSEC tunnel-interface tunnel.1
set network tunnel ipsec S2S-IPSEC auto-key ike-gateway S2S-BRANCH
set network tunnel ipsec S2S-IPSEC auto-key ipsec-crypto-profile S2S-ESP
```

- **Parámetros / flags:** `tunnel-interface`: interfaz lógica; `auto-key ike-gateway`: peer IKE; `ipsec-crypto-profile`: conjunto ESP.
- **Caso de uso:** Transportar tráfico dirigido al túnel por rutas y políticas.
- **Validación candidata:** `show network tunnel ipsec S2S-IPSEC`; filtro `show | match S2S-` para localizar la configuración.
- **Precaución:** La PSK es un marcador ficticio. Nunca guardar PSK reales en Git ni pegar comandos sin validar; ambas IP deben ser alcanzables.
- **Referencia oficial:** https://docs.paloaltonetworks.com/network-security/ipsec-vpn/administration/set-up-site-to-site-vpn

> Pendiente de validación en laboratorio.

## 11. Instalar ruta estática a la red sucursal

- **Sirve para:** Enviar tráfico hacia LAN sucursal por tunnel.1 en VR clásico default.

```text
set network virtual-router default routing-table ip static-route S2S-TO-BR destination 10.20.20.0/24
set network virtual-router default routing-table ip static-route S2S-TO-BR interface tunnel.1
set network virtual-router default routing-table ip static-route S2S-TO-BR metric 10
```

- **Parámetros / flags:** `static-route S2S-TO-BR`: nombre de ruta; `destination`: prefijo remoto; `interface`: túnel; `metric`: preferencia.
- **Caso de uso:** Seleccionar ruta hacia 10.20.20.0/24; confirmar que VR contiene LAN y túnel.
- **Validación candidata:** `show network virtual-router default routing-table ip static-route` (opcional `show | match S2S-`); en modo operativo revisar rutas con `show routing route | match 10.20.20` donde se admita.
- **Precaución:** Revisar zonas, motor de rutas, orden de políticas y App-ID antes del commit; se supone **sin SNAT** entre redes no solapadas. Revisar NAT existentes por separado.
- **Referencia oficial:** https://docs.paloaltonetworks.com/network-security/ipsec-vpn/administration/site-to-site-vpn-quick-configs/site-to-site-vpn-with-static-routing

> Pendiente de validación en laboratorio.

## 12. Permitir política de salida sede a sucursal

- **Sirve para:** Permitir aplicaciones específicas iniciadas desde sede hacia zona VPN.

```text
set rulebase security rules S2S-HQ-TO-BR from S2S-TRUST
set rulebase security rules S2S-HQ-TO-BR to S2S-VPN
set rulebase security rules S2S-HQ-TO-BR source S2S-HQ-LAN
set rulebase security rules S2S-HQ-TO-BR destination S2S-BR-LAN
set rulebase security rules S2S-HQ-TO-BR application [ ping ssl web-browsing ]
set rulebase security rules S2S-HQ-TO-BR service application-default
set rulebase security rules S2S-HQ-TO-BR action allow
set rulebase security rules S2S-HQ-TO-BR log-end yes
```

- **Parámetros / flags:** `from/to`: zonas; `source/destination`: objetos; `application`: App-ID; `service application-default`: puertos de aplicación; `action allow`: permitir; `log-end`: log al terminar.
- **Caso de uso:** Limitar tráfico hacia sucursal a aplicaciones de prueba en lugar de permitir todo.
- **Validación candidata:** `show rulebase security rules S2S-HQ-TO-BR` (opcional `show | match S2S-`); en modo operativo revisar rutas con `show routing route | match 10.20.20` donde se admita.
- **Precaución:** Revisar zonas, motor de rutas, orden de políticas y App-ID antes del commit; se supone **sin SNAT** entre redes no solapadas. Revisar NAT existentes por separado.
- **Referencia oficial:** https://docs.paloaltonetworks.com/network-security/ipsec-vpn/administration/site-to-site-vpn-quick-configs/site-to-site-vpn-with-static-routing

> Pendiente de validación en laboratorio.

## 13. Permitir política de entrada desde sucursal

- **Sirve para:** Permitir sesiones nuevas iniciadas desde sucursal hacia sede.

```text
set rulebase security rules S2S-BR-TO-HQ from S2S-VPN
set rulebase security rules S2S-BR-TO-HQ to S2S-TRUST
set rulebase security rules S2S-BR-TO-HQ source S2S-BR-LAN
set rulebase security rules S2S-BR-TO-HQ destination S2S-HQ-LAN
set rulebase security rules S2S-BR-TO-HQ application [ ping ssl web-browsing ]
set rulebase security rules S2S-BR-TO-HQ service application-default
set rulebase security rules S2S-BR-TO-HQ action allow
set rulebase security rules S2S-BR-TO-HQ log-end yes
```

- **Parámetros / flags:** `from`: zona VPN; `to`: zona sede; `source/destination`: sucursal/sede; `application`/`service`: restringir; `action`: permitir.
- **Caso de uso:** Necesaria para sesiones iniciadas desde sucursal; el retorno es stateful.
- **Verificación / filtro:** `show rulebase security rules S2S-BR-TO-HQ` (en el modo correspondiente; usar `| match` para restringir la salida).
- **Precaución:** Seguir control de cambios; un commit puede aplicar ajustes pendientes no relacionados. No ejecutar sin revisar en producción.
- **Referencia oficial:** https://docs.paloaltonetworks.com/ngfw/pan-os-cli-quick-start/use-the-cli/cli-jump-start

> Pendiente de validación en laboratorio.

## 14. Revisar candidato y ejecutar commit explícito

- **Sirve para:** Revisar cambios reunidos y aplicar el candidato aprobado.

```text
show | match S2S-
commit
```

- **Parámetros / flags:** `show | match S2S-`: filtro de texto, no es diff completo; `commit`: aplica todos los cambios pendientes; revisar diff completo.
- **Caso de uso:** Aprobar cambios tras revisión y evitar aplicar ediciones pendientes de otros administradores.
- **Verificación / filtro:** `show config diff` (en el modo correspondiente; usar `| match` para restringir la salida).
- **Precaución:** Seguir control de cambios; un commit puede aplicar ajustes pendientes no relacionados. No ejecutar sin revisar en producción.
- **Referencia oficial:** https://docs.paloaltonetworks.com/ngfw/pan-os-cli-quick-start/use-the-cli/cli-jump-start

> Pendiente de validación en laboratorio.

## 15. Verificar SA IKE/IPsec, ruta y políticas

- **Sirve para:** Comprobar fase 1 IKE, fase 2 ESP, contadores y rutas después del commit aprobado.

```text
show vpn ike-sa
show vpn ipsec-sa
show vpn flow
show routing route
```

- **Parámetros / flags:** `show vpn ike-sa`: asociaciones IKE; `show vpn ipsec-sa`: asociaciones ESP; `show vpn flow`: túnel y contadores; `show routing route`: rutas operativas (VR clásico).
- **Filtros / caso práctico:** `show vpn ike-sa | match S2S`; `show vpn ipsec-sa | match S2S`; `show routing route | match 10.20.20`. Un filtro textual no demuestra tráfico por el túnel.
- **Caso de uso:** Generar ICMP/HTTPS autorizado entre hosts; comprobar retorno, reglas, propuestas IKE/ESP, PSK y WAN UDP/500, UDP/4500/ESP si no aparecen SA.
- **Referencia oficial:** https://docs.paloaltonetworks.com/ngfw/pan-os-cli-quick-start/cli-cheat-sheet-networking

> Pendiente de validación en laboratorio. La sintaxis depende de PAN-OS y motor de rutas.

## FortiGate no: Palo Alto de sucursal — configuración recíproca

Los 15 pasos anteriores configuran la **sede principal**. **En el Palo Alto de sucursal**, crear los mismos dos objetos (`S2S-HQ-LAN`, `S2S-BR-LAN`), usar WAN existente `ethernet1/1` y LAN `ethernet1/2`, asociar `S2S-TRUST` a la **LAN local de sucursal**, `S2S-VPN` a `tunnel.1` y ambas interfaces al VR `default`. Replicar perfiles IKE/ESP de los pasos 7 y 8. Aplicar **peer, túnel, ruta y políticas inversas**:

```text
configure
set network ike gateway S2S-HQ authentication pre-shared-key key REPLACE_WITH_PRIVATE_STRONG_PSK
set network ike gateway S2S-HQ local-address interface ethernet1/1
set network ike gateway S2S-HQ local-address ip 203.0.113.20
set network ike gateway S2S-HQ peer-address ip 198.51.100.10
set network ike gateway S2S-HQ protocol ikev2 ike-crypto-profile S2S-IKE
set network tunnel ipsec S2S-IPSEC-BR tunnel-interface tunnel.1
set network tunnel ipsec S2S-IPSEC-BR auto-key ike-gateway S2S-HQ
set network tunnel ipsec S2S-IPSEC-BR auto-key ipsec-crypto-profile S2S-ESP
set network virtual-router default routing-table ip static-route S2S-TO-HQ destination 10.10.10.0/24
set network virtual-router default routing-table ip static-route S2S-TO-HQ interface tunnel.1
set rulebase security rules S2S-BR-TO-HQ from S2S-TRUST
set rulebase security rules S2S-BR-TO-HQ to S2S-VPN
set rulebase security rules S2S-BR-TO-HQ source S2S-BR-LAN
set rulebase security rules S2S-BR-TO-HQ destination S2S-HQ-LAN
set rulebase security rules S2S-BR-TO-HQ application [ ping ssl web-browsing ]
set rulebase security rules S2S-BR-TO-HQ service application-default
set rulebase security rules S2S-BR-TO-HQ action allow
set rulebase security rules S2S-HQ-TO-BR from S2S-VPN
set rulebase security rules S2S-HQ-TO-BR to S2S-TRUST
set rulebase security rules S2S-HQ-TO-BR source S2S-HQ-LAN
set rulebase security rules S2S-HQ-TO-BR destination S2S-BR-LAN
set rulebase security rules S2S-HQ-TO-BR application [ ping ssl web-browsing ]
set rulebase security rules S2S-HQ-TO-BR service application-default
set rulebase security rules S2S-HQ-TO-BR action allow
show | match S2S-
```

**Verificaciones sucursal:** revisar candidato con `show config diff`, aprobar y ejecutar `commit` por separado. Después consultar `show vpn ike-sa | match S2S`, `show vpn ipsec-sa | match S2S`, `show routing route | match 10.10.10`. **No utilizar las WAN de ejemplo ni la PSK ficticia en producción.** En peers multivendor deben coincidir selectores/proxy IDs y rutas. Revisar reglas Panorama, exenciones NAT y servicios. Si existe una regla de NAT origen que también coincide con el tráfico VPN, puede requerirse una regla de no-NAT con precedencia; el ejemplo presupone que ninguna hace match.
