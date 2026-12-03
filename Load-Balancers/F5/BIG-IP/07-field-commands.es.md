---
tags: [cli, f5, big-ip, tmos, field-commands]
vendor: F5
os: BIG-IP TMOS
validation: not-lab-verified
---

# Verificaciones adicionales

[🇬🇧 English](07-field-commands.md) · [🇨🇴 Español](07-field-commands.es.md) · [↩ Índice](README.es.md)

**Plataforma:** F5 BIG-IP / TMOS · **Contexto:** Bash (tmsh prefix). Versiones y módulos varían; confirmar con `tmsh show sys version`.

## `tmsh list sys ntp`

```text
tmsh list sys ntp
```

- **Sirve para:** Consulta servidores NTP.
- **Parámetros:** sys ntp: configuración NTP.
- **Ejemplo de uso:** Verificar precisión de hora.

## `tmsh list sys dns`

```text
tmsh list sys dns
```

- **Sirve para:** Consulta resolvers DNS.
- **Parámetros:** sys dns: DNS de administración.
- **Ejemplo de uso:** Diagnosticar problemas FQDN de monitores.

## `tmsh show sys version detail | grep -i hotfix`

```text
tmsh show sys version detail | grep -i hotfix
```

- **Sirve para:** Busca hotfix para mantenimiento.
- **Parámetros:** detail: versión extendida; grep -i: filtro.
- **Ejemplo de uso:** Comprobar versión tras parche.

## `tmsh list ltm monitor http | grep -i lab`

```text
tmsh list ltm monitor http | grep -i lab
```

- **Sirve para:** Busca monitores HTTP.
- **Parámetros:** list: configuración; grep -i: nombre.
- **Ejemplo de uso:** Auditar nombres de monitores.

## `tmsh show ltm persistence persist-records | grep 192.0.2.10`

```text
tmsh show ltm persistence persist-records | grep 192.0.2.10
```

- **Sirve para:** Busca registros de persistencia LTM correspondientes a una IP cliente.
- **Parámetros:** show ltm persistence persist-records: afinidades de persistencia; | grep: muestra coincidencias de IP.
- **Ejemplo de uso:** Investigar por qué un cliente sigue llegando al mismo backend después de cambios de balanceo.
- **Referencia oficial:** https://clouddocs.f5.com/training/community/adc/html/class7/modules/module02.html

## `tmsh list ltm virtual-address | grep 198.51.100.10`

```text
tmsh list ltm virtual-address | grep 198.51.100.10
```

- **Sirve para:** Localiza la configuración de virtual-address asociada a una IP VIP.
- **Parámetros:** list ltm virtual-address: direcciones virtuales; | grep: filtra la VIP solicitada.
- **Ejemplo de uso:** Verificar si existe la dirección VIP antes de revisar su virtual server.
- **Referencia:** https://clouddocs.f5.com/cli/tmsh-reference/v15/modules/ltm/ltm_virtual-address.html

> Referencia sin validación de laboratorio. Algunos comandos requieren módulos LTM, HA o privilegios Bash; no todas las versiones son iguales.

**Documentación oficial:** [1](https://clouddocs.f5.com/cli/tmsh-reference/v16/general/tmsh.html)

## Salud de miembros de pools

```text
tmsh show ltm pool
```

- **Propósito:** Mostrar estadísticas y estado de pools y miembros LTM.
- **Parámetros / flags:** show: estado operativo; ltm pool: pools; requiere módulo LTM.
- **Uso operativo:** Encontrar miembros fuera de servicio antes de modificar balanceo.
- **Referencia:** https://clouddocs.f5.com/cli/tmsh-reference/v16/

## Estadísticas de servidores virtuales

```text
tmsh show ltm virtual
```

- **Propósito:** Consultar servidores virtuales LTM y estadísticas de tráfico.
- **Parámetros / flags:** show: estado operativo; ltm virtual: servidores virtuales; requiere LTM.
- **Uso operativo:** Identificar servidores virtuales con tráfico o disponibilidad inesperados.

## Estadísticas de memoria del sistema

```text
tmsh show sys memory
```

- **Propósito:** Consultar consumo de memoria de BIG-IP mediante tmsh.
- **Parámetros / flags:** show: estado operativo; sys memory: estadísticas; salida según versión TMOS.
- **Uso operativo:** Comprobar saturación de memoria antes de analizar el tráfico.
- **Validación:** Pendiente de prueba en laboratorio; verificar versión y permisos.

## Rendimiento de CPU de BIG-IP

```text
tmsh show sys cpu
```

- **Propósito:** Mostrar utilización de CPU reportada por BIG-IP TMOS.
- **Parámetros / flags:** show: contadores operativos; sys cpu: uso del procesador; según versión.
- **Uso operativo:** Revisar presión de CPU cuando aumenta la latencia de aplicaciones.
- **Validación:** Pendiente de laboratorio; confirmar versión y contexto CLI.

## Sniffer de tráfico con tcpdump

```bash
tcpdump -nni 0.0:nnn -s0 host 192.0.2.10 and port 443
```

- **Propósito:** Capturar tráfico de un host y puerto en todas las interfaces TMM.
- **Flags:** `-nn` evita resolver nombres y servicios; `-i 0.0:nnn` escucha todas las VLAN TMM con detalles de flujo; `-s0` captura el paquete completo.
- **Uso:** Confirmar si una conexión HTTPS entra al BIG-IP y sale hacia el servidor. Se ejecuta en Bash y se detiene con `Ctrl+C`.

## Crear un health check HTTP

```bash
tmsh create ltm monitor http monitor_http_app defaults-from http interval 5 timeout 16 send "GET /health HTTP/1.1\r\nHost: app.example.com\r\nConnection: close\r\n\r\n" recv "200 OK"
```

- **Propósito:** Validar el endpoint `/health`.
- **Parámetros:** `interval 5` sondea cada 5 segundos; `timeout 16` marca fallo tras 16 segundos; `send` y `recv` definen la solicitud y respuesta esperada.

## Crear un health check HTTPS

```bash
tmsh create ltm monitor https monitor_https_app defaults-from https interval 5 timeout 16 send "GET /health HTTP/1.1\r\nHost: app.example.com\r\nConnection: close\r\n\r\n" recv "200 OK"
```

- **Propósito:** Validar por TLS la disponibilidad de la aplicación.
- **Parámetros:** `defaults-from https` hereda el monitor HTTPS base; `interval`, `timeout`, `send` y `recv` controlan la comprobación.

## Crear un nodo LTM

```bash
tmsh create ltm node node_app_01 address 10.10.20.11
```

- **Propósito:** Registrar un servidor backend reutilizable.
- **Parámetros:** `node_app_01` es el nombre del objeto y `address` define su IP.

## Crear un pool con health check

```bash
tmsh create ltm pool pool_https_app load-balancing-mode round-robin monitor monitor_https_app
```

- **Propósito:** Crear el conjunto de backends y asociar el monitor HTTPS.
- **Parámetros:** `round-robin` distribuye conexiones por turnos; `monitor` asigna el health check.

## Agregar un miembro al pool

```bash
tmsh modify ltm pool pool_https_app members add { node_app_01:443 }
```

- **Propósito:** Incorporar el nodo y su puerto HTTPS al pool.
- **Parámetros:** `members add` conserva los miembros actuales y añade `node_app_01:443`.

## Crear un virtual server

```bash
tmsh create ltm virtual vs_https_app destination 198.51.100.20:443 ip-protocol tcp pool pool_https_app profiles add { tcp clientssl http } source-address-translation { type automap }
```

- **Propósito:** Publicar la aplicación HTTPS mediante una VIP.
- **Parámetros:** `destination` define VIP y puerto; `pool` selecciona los backends; `profiles add` aplica TCP, Client SSL y HTTP; `automap` usa una Self IP para SNAT.

## Crear un SNAT pool (IP pool)

```bash
tmsh create ltm snatpool snatpool_app members add { 10.10.30.10 10.10.30.11 }
```

- **Propósito:** Crear un conjunto de IP de origen para conexiones hacia los backends.
- **Parámetros:** `ltm snatpool` crea el objeto y `members add` agrega las IP de traducción.
- **Nota:** En BIG-IP, `ltm snatpool` es el equivalente operativo del “IP pool” para SNAT.

## Asignar el SNAT pool al virtual server

```bash
tmsh modify ltm virtual vs_https_app source-address-translation { type snat pool snatpool_app }
```

- **Propósito:** Reemplazar Automap por las direcciones controladas del SNAT pool.
- **Parámetros:** `type snat` activa SNAT explícito y `pool snatpool_app` selecciona el conjunto de IP.

## Crear una ruta estática

```bash
tmsh create net route route_backend_10_20 network 10.20.0.0/16 gw 10.10.10.1
```

- **Propósito:** Enviar una red remota por un gateway específico.
- **Parámetros:** `network` define el prefijo de destino y `gw` el siguiente salto.

## Crear la ruta por defecto

```bash
tmsh create net route default_route network default gw 192.0.2.1
```

- **Propósito:** Definir el siguiente salto para destinos sin una ruta más específica.
- **Parámetros:** `network default` representa `0.0.0.0/0` y `gw` define el gateway.

## Guardar la configuración

```bash
tmsh save sys config
```

- **Propósito:** Persistir en disco los cambios de la configuración activa.
- **Parámetros:** `save` guarda los cambios y `sys config` identifica la configuración de BIG-IP.
- **Uso:** Evitar perder virtual servers, pools, monitores o rutas después de un reinicio.
