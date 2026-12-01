---
tags: [cli, checkpoint, gaia, mgmt-cli, nat, vpn, site-to-site]
validation: not-lab-verified
---
# 🔐 Check Point — 15 procedimientos CLI: objetos, NAT, políticas y VPN sitio a sitio

[🇬🇧 English](09-management-cli-vpn-lab.md) · [🇨🇴 Español](09-management-cli-vpn-lab.es.md) · [↩ Índice](README.es.md)

**Alcance:** laboratorio Check Point Quantum Security Management con dos Security Gateways **ya administrados** (objetos `CP-HQ-GW` y `CP-BR-GW`), Gaia R81.20/R82. LAN sede `10.10.10.0/24`, LAN sucursal `10.20.20.0/24`; las IP WAN `198.51.100.10` y `203.0.113.20` son de **documentación RFC 5737, no públicas enrutables**. Reemplazarlas. **Los objetos gateway deben existir previamente**, con VPN blade habilitado, IP reales de peers, interfaces/topología válidas y parámetros IKE/IPsec compatibles. Los dominios VPN y políticas se gestionan centralmente; Gaia tiene sus propias rutas.

**Contexto:** ejecutar `mgmt_cli` desde **Expert del Management Server** (no Gaia Clish); `-s id.txt` usa la sesión de `login`. Los comandos de rutas se ejecutan **en el Security Gateway correspondiente, en Gaia Clish**, no en Management Server. `publish` guarda la base de gestión; `install-policy` instala una política aprobada. No se incluyen claves reales ni PSK en Git.

**Seguridad:** respaldo, revisión, topología real, permisos y comprobación de `mgmt_cli --help` / API de la versión antes de producción. **No validado en laboratorio**. Se presuponen paquete de políticas `Standard` y capa `Network` existentes; adaptar los nombres.

## 1. Abrir sesión de gestión

**Objetivo:** Iniciar sesión autenticada desde Expert del Management Server.

```bash
mgmt_cli login -r true > id.txt
```

- **Parámetros / flags:** `login`: nueva sesión API; `-r true`: autorización local como root (solo cuando esté permitida); `>`: guardar JSON sensible de sesión en archivo.
- **Caso de uso:** Usar un archivo temporal protegido; nunca subirlo a Git.
- **Verificación:** `mgmt_cli show sessions -s id.txt`
- **Referencia oficial:** https://sc1.checkpoint.com/documents/latest/APIs/

> Pendiente de validación en laboratorio. Verificar contexto y permisos.

## 2. Crear objeto de red de sede

**Objetivo:** Crear red protegida de sede en la base de gestión.

```bash
mgmt_cli add network name "S2S-HQ-LAN" subnet 10.10.10.0 subnet-mask 255.255.255.0 -s id.txt
```

- **Parámetros / flags:** `add network`: nuevo objeto; `name`: identificador; `subnet/subnet-mask`: red; `-s`: sesión previa.
- **Caso de uso:** Usar LAN sede en el dominio VPN y reglas.
- **Verificación:** `mgmt_cli show network name S2S-HQ-LAN -s id.txt`
- **Referencia oficial:** https://sc1.checkpoint.com/documents/latest/APIs/

> Pendiente de validación en laboratorio. Verificar contexto y permisos.

## 3. Crear objeto de red de sucursal

**Objetivo:** Crear objeto de red protegida de sucursal.

```bash
mgmt_cli add network name "S2S-BR-LAN" subnet 10.20.20.0 subnet-mask 255.255.255.0 -s id.txt
```

- **Parámetros / flags:** `add network`: nueva red; `subnet`: red remota; `subnet-mask`: máscara; `-s`: sesión.
- **Caso de uso:** Usar red sucursal como dominio remoto y destino.
- **Verificación:** `mgmt_cli show network name S2S-BR-LAN -s id.txt`
- **Referencia oficial:** https://sc1.checkpoint.com/documents/latest/APIs/

> Pendiente de validación en laboratorio. Verificar contexto y permisos.

## 4. Crear un grupo de redes

**Objetivo:** Agrupar objetos de red existentes para reutilizarlos en políticas.

```bash
mgmt_cli add group name "S2S-PROTECTED-NETS" members.1 "S2S-HQ-LAN" members.2 "S2S-BR-LAN" -s id.txt
```

- **Parámetros / flags:** `add group`: crear grupo; `members.1/.2`: primer y segundo miembro; `-s`: sesión.
- **Caso de uso / precaución:** Usar grupo para consultas, no como dominio VPN individual de cada peer (debe ser propio de cada sitio).
- **Verificación:** `mgmt_cli show group name S2S-PROTECTED-NETS -s id.txt`
- **Referencia oficial:** https://sc1.checkpoint.com/documents/latest/APIs/

> Pendiente de validación en laboratorio; revisar API y objetos/reglas existentes.

## 5. Crear objeto IP para traducción SNAT

**Objetivo:** Crear objeto host con IP de traducción para Hide NAT (equivalente a pool NAT de una sola IP).

```bash
mgmt_cli add host name "S2S-SNAT-IP" ip-address 198.51.100.50 -s id.txt
```

- **Parámetros / flags:** `add host`: crear host; `name`: nombre; `ip-address`: IP externa SNAT; `-s`: sesión.
- **Caso de uso / precaución:** Usar solo con IP realmente asignada/enrutada por el ISP; la IP de documentación no sirve en producción.
- **Verificación:** `mgmt_cli show host name S2S-SNAT-IP -s id.txt`
- **Referencia oficial:** https://sc1.checkpoint.com/documents/latest/APIs/

> Pendiente de validación en laboratorio; revisar API y objetos/reglas existentes.

## 6. Crear regla manual Hide NAT

**Objetivo:** Preparar Hide NAT de origen para tráfico autorizado hacia Internet usando la IP creada.

```bash
mgmt_cli add nat-rule package "Standard" position top original-source "S2S-HQ-LAN" original-destination "Any" original-service "Any" translated-source "S2S-SNAT-IP" translated-destination "Original" translated-service "Original" method hide -s id.txt
```

- **Parámetros / flags:** `add nat-rule`: regla NAT; `package`: paquete; `position top`: prioridad; `original-*`: coincidencia; `translated-*`: resultado; `method hide`: Hide/PAT; `-s`: sesión.
- **Caso de uso / precaución:** **Importante:** restringir NAT a salida real a Internet: así puede coincidir con VPN. Añadir exención no-NAT anterior o limitar destino antes de habilitar. No desplegar sin adaptar.
- **Verificación:** `mgmt_cli show nat-rulebase package Standard -s id.txt`
- **Referencia oficial:** https://sc1.checkpoint.com/documents/latest/APIs/

> Pendiente de validación en laboratorio; revisar API y objetos/reglas existentes.

## 7. Consultar ambos gateways VPN existentes

**Objetivo:** Confirmar existencia de ambos gateways, topología, blade VPN y direcciones WAN de peer.

```bash
mgmt_cli show simple-gateway name "CP-HQ-GW" details-level full -s id.txt
mgmt_cli show simple-gateway name "CP-BR-GW" details-level full -s id.txt
```

- **Parámetros / flags:** `show simple-gateway`: consultar objeto; `name`: nombre exacto; `details-level full`: datos ampliados; `-s`: sesión.
- **Caso de uso / precaución:** Si son clúster, usar la API de clúster y no simple-gateway. Verificar topología y selección de enlace aparte.
- **Verificación:** `mgmt_cli show gateways-and-servers -s id.txt`
- **Referencia oficial:** https://sc1.checkpoint.com/documents/latest/APIs/

> Pendiente de validación en laboratorio; compatibilidad según topología y API instalada.

## 8. Establecer dominio VPN de sede

**Objetivo:** Asignar la LAN de sede como dominio VPN manual del objeto de gateway.

```bash
mgmt_cli set simple-gateway name "CP-HQ-GW" vpn true vpn-settings.vpn-domain-type manual vpn-settings.vpn-domain "S2S-HQ-LAN" -s id.txt
```

- **Parámetros / flags:** `set simple-gateway`: editar gateway; `vpn true`: blade VPN; `vpn-settings.vpn-domain-type manual`: dominio manual; `vpn-settings.vpn-domain`: objeto de red; `-s`: sesión.
- **Caso de uso / precaución:** No reemplazar dominios existentes sin revisar las demás comunidades VPN y la topología.
- **Verificación:** `mgmt_cli show simple-gateway name CP-HQ-GW details-level full -s id.txt`
- **Referencia oficial:** https://sc1.checkpoint.com/documents/latest/APIs/

> Pendiente de validación en laboratorio; compatibilidad según topología y API instalada.

## 9. Establecer dominio VPN de sucursal

**Objetivo:** Asignar la red de sucursal como dominio VPN remoto propio.

```bash
mgmt_cli set simple-gateway name "CP-BR-GW" vpn true vpn-settings.vpn-domain-type manual vpn-settings.vpn-domain "S2S-BR-LAN" -s id.txt
```

- **Parámetros / flags:** `name`: gateway sucursal; `vpn true`: VPN habilitada; `vpn-domain-type manual`: dominio explícito; `vpn-domain`: red remota; `-s`: sesión.
- **Caso de uso / precaución:** Cada gateway protege su propio dominio, no el grupo conjunto de sede y sucursal.
- **Verificación:** `mgmt_cli show simple-gateway name CP-BR-GW details-level full -s id.txt`
- **Referencia oficial:** https://sc1.checkpoint.com/documents/latest/APIs/

> Pendiente de validación en laboratorio; compatibilidad según topología y API instalada.

## 10. Crear comunidad VPN mesh sitio a sitio

**Objetivo:** Crear comunidad VPN con los dos gateways Check Point administrados.

```bash
mgmt_cli add vpn-community-meshed name "S2S-HQ-BR" gateways '["CP-HQ-GW","CP-BR-GW"]' -s id.txt
```

- **Parámetros / flags:** `add vpn-community-meshed`: comunidad mesh; `gateways`: lista de nombres estilo JSON; `-s`: sesión.
- **Caso de uso / precaución:** Verificar suites IKEv2/ESP, certificados/PSK, confianza, túneles permanentes, topología y exclusión NAT en la versión instalada; los defaults no sustituyen un diseño.
- **Verificación:** `mgmt_cli show vpn-community-meshed name S2S-HQ-BR -s id.txt`
- **Referencia oficial:** https://sc1.checkpoint.com/documents/latest/APIs/

> Pendiente de validación en laboratorio; revisar reglas, acceso implícito y ajustes VPN.

## 11. Crear política de sede hacia sucursal

**Objetivo:** Permitir conexiones HTTPS iniciadas desde sede hacia sucursal a través de la comunidad VPN.

```bash
mgmt_cli add access-rule layer "Network" position top name "S2S-HQ-TO-BR" source "S2S-HQ-LAN" destination "S2S-BR-LAN" service "https" action "Accept" vpn "S2S-HQ-BR" track.type "Log" -s id.txt
```

- **Parámetros / flags:** `layer`: capa; `position top`: prioridad; `source/destination`: redes; `service`: servicio permitido; `action Accept`: permitir; `vpn`: comunidad VPN; `track.type Log`: registro; `-s`: sesión.
- **Caso de uso / precaución:** Revisar capa, nombre del servicio HTTPS, reglas implícitas y políticas existentes para no saltar restricciones.
- **Verificación:** `mgmt_cli show access-rulebase name Network details-level standard -s id.txt`
- **Referencia oficial:** https://sc1.checkpoint.com/documents/latest/APIs/

> Pendiente de validación en laboratorio; revisar reglas, acceso implícito y ajustes VPN.

## 12. Crear política de sucursal hacia sede

**Objetivo:** Permitir HTTPS iniciado desde sucursal; el retorno de sesiones existentes es stateful.

```bash
mgmt_cli add access-rule layer "Network" position top name "S2S-BR-TO-HQ" source "S2S-BR-LAN" destination "S2S-HQ-LAN" service "https" action "Accept" vpn "S2S-HQ-BR" track.type "Log" -s id.txt
```

- **Parámetros / flags:** `source/destination`: invertidos; `vpn`: comunidad; `service https`: servicio específico; `action Accept`: permitir; `track.type Log`: log; `-s`: sesión.
- **Caso de uso / precaución:** Usar solo si sucursal puede iniciar conexiones nuevas; no duplicar reglas solo para el retorno.
- **Verificación:** `mgmt_cli show access-rulebase name Network -s id.txt`
- **Referencia oficial:** https://sc1.checkpoint.com/documents/latest/APIs/

> Pendiente de validación en laboratorio; revisar reglas, acceso implícito y ajustes VPN.

## 13. Agregar ruta estática Gaia opcional hacia el peer WAN

**Objetivo:** Mostrar ruta underlay opcional hacia WAN pública del peer, **no una ruta hacia la LAN protegida remota**.

```bash
set static-route 203.0.113.20/32 nexthop gateway address 198.51.100.1 on
show route static
save config
```

- **Parámetros / flags:** `set static-route`: Gaia Clish; `203.0.113.20/32`: WAN peer de ejemplo; `nexthop gateway address`: router ISP accesible; `on`: activar; `show route static`: consultar; `save config`: persistir.
- **Caso de uso / precaución:** Ejecutar en Gaia Clish de sede solo si su ruta underlay/default no alcanza al peer. VPN por dominios normalmente no requiere ruta hacia LAN remota; VPN por VTI necesita otro diseño.
- **Verificación:** `show route static`
- **Referencia oficial:** https://sc1.checkpoint.com/documents/R81.20/WebAdminGuides/EN/CP_R81.20_Gaia_AdminGuide/Content/Topics-GAG/IPv4-Static-Routes-Gaia-Clish.htm

> Pendiente de validación en laboratorio; revisar versión e impacto.

## 14. Publicar cambios aprobados de gestión

**Objetivo:** Guardar cambios de objetos, NAT, comunidad VPN y reglas en la base de Security Management.

```bash
mgmt_cli publish -s id.txt
```

- **Parámetros / flags:** `publish`: publicar sesión API; `-s id.txt`: sesión con cambios; no instala políticas.
- **Caso de uso / precaución:** Revisar todo lo pendiente, sobre todo orden NAT y dominios VPN; publicar afecta la base compartida.
- **Verificación:** `mgmt_cli show vpn-community-meshed name S2S-HQ-BR -s id.txt`
- **Referencia oficial:** https://sc1.checkpoint.com/documents/latest/APIs/

> Pendiente de validación en laboratorio; revisar versión e impacto.

## 15. Instalar política en gateways aprobados

**Objetivo:** Instalar paquete aprobado de acceso/NAT/VPN en ambos gateways después de publicar.

```bash
mgmt_cli install-policy policy-package "Standard" targets.1 "CP-HQ-GW" targets.2 "CP-BR-GW" access true threat-prevention false -s id.txt
```

- **Parámetros / flags:** `install-policy`: instalar; `policy-package`: paquete existente; `targets.1/.2`: gateways; `access true`: política de acceso; `threat-prevention false`: sin TP; `-s`: sesión.
- **Caso de uso / precaución:** Verificar instalación, SA IKE y tráfico en ambos equipos; revisar exenciones NAT y logs. Finalizar con `mgmt_cli logout -s id.txt` y borrar de forma segura id.txt. Nunca usar IP públicas ficticias en producción.
- **Verificación:** `mgmt_cli show tasks -s id.txt`
- **Referencia oficial:** https://sc1.checkpoint.com/documents/latest/APIs/

> Pendiente de validación en laboratorio; revisar versión e impacto.

