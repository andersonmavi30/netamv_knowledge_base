---
tags: [cli, fortinet, fortios, show]
vendor: Fortinet
os: "FortiOS"
validation: not-lab-verified
---

# 🔎 Consultas y estado

[🇬🇧 English](01-show.md) · [🇨🇴 Español](01-show.es.md) · [↩ Fortinet](../README.es.md)

**Plataforma:** Fortinet / FortiOS · **Compatibilidad:** FortiOS 7.x (comprueba tu versión exacta).

## `get system status`

```text
get system status | grep -i hostname
```

- **Sirve para:** Muestra hostname, firmware e identificadores del sistema.
- **Parámetros:** Sin parámetros.
- **Ejemplo de uso:** Identificar firmware antes de diagnosticar.

- **Filtro práctico:** `get system status | grep -i hostname` — Ubica rápidamente el hostname.

## `get system performance status`

```text
get system performance status | grep -i cpu
```

- **Sirve para:** Consulta CPU, memoria, uptime y estadísticas de sesiones.
- **Parámetros:** Sin parámetros.
- **Ejemplo de uso:** Revisión rápida de salud.

- **Filtro práctico:** `get system performance status | grep -i cpu` — Filtra líneas relacionadas con CPU.

## `get system interface`

```text
get system interface | grep -i port3
```

- **Sirve para:** Lista estado y direccionamiento de interfaces.
- **Parámetros:** Sin parámetros.
- **Ejemplo de uso:** Consultar la IP de una interfaz.

- **Filtro práctico:** `get system interface | grep -i port3` — Encuentra port3; para ver todas sus propiedades consulta la salida completa.

## `get router info routing-table all`

```text
get router info routing-table all | grep 198.51.100
```

- **Sirve para:** Muestra la tabla de enrutamiento.
- **Parámetros:** all: muestra rutas de varios protocolos.
- **Ejemplo de uso:** Validar el siguiente salto hacia una red.

- **Filtro práctico:** `get router info routing-table all | grep 198.51.100` — Busca un prefijo; filtrar texto no equivale a consultar la ruta efectiva.

## `get system arp`

```text
get system arp | grep 192.0.2.10
```

- **Sirve para:** Consultar la tabla ARP IPv4 y localizar la dirección MAC y la interfaz asociadas a una IP.
- **Parámetros:** `grep 192.0.2.10`: muestra solo las líneas que contienen esa IP; el filtrado es textual.
- **Ejemplo de uso:** Comprobar si el FortiGate aprendió la MAC de un gateway o servidor antes de investigar una falla de conectividad.
- **Precaución:** Si no aparece la IP, podría no existir una entrada ARP activa; comprueba la interfaz y el VDOM correspondiente.


> **Nota:** Referencia rápida, no verificada en laboratorio; confirma sintaxis y permisos en tu modelo y versión.

**Fuente del fabricante:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

## `get router info routing-table database`

```text
get router info routing-table database
```

- **Sirve para:** Consultar la base IPv4 de rutas, incluidas rutas candidatas no instaladas.
- **Parámetros:** `database`: muestra base de rutas y no solo entradas activas.
- **Ejemplo de uso:** Verificar si una ruta fue aprendida pero no instalada.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/administration-guide/139692/routing-concepts

> Pendiente de validación en laboratorio; confirma disponibilidad por versión.

## `get router info routing-table connected`

```text
get router info routing-table connected
```

- **Sirve para:** Listar rutas IPv4 directamente conectadas del FortiGate.
- **Parámetros:** `connected`: limita rutas conectadas; confirmar disponibilidad según versión.
- **Ejemplo de uso:** Revisar subredes conectadas al firewall.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/administration-guide/139692/routing-concepts

> Pendiente de validación en laboratorio; confirma disponibilidad por versión.

## `get router info routing-table static`

```text
get router info routing-table static
```

- **Sirve para:** Listar rutas IPv4 estáticas instaladas.
- **Parámetros:** `static`: filtra las rutas IPv4 de origen estático.
- **Ejemplo de uso:** Validar una ruta estática entre VDOM internos.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/administration-guide/139692/routing-concepts

> Pendiente de validación en laboratorio; confirma disponibilidad por versión.

## `show full-configuration`

```text
show full-configuration
```

- **Sirve para:** Mostrar toda la configuración, incluidos valores predeterminados, dentro del ámbito actual.
- **Parámetros:** `full-configuration`: incluye valores por defecto omitidos en `show`; puede contener datos sensibles.
- **Ejemplo de uso:** Comparar opciones durante una auditoría privada.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-reference

> Pendiente de validación en laboratorio; no publiques configuraciones, logs ni secretos.

## `get system interface port1`

```text
get system interface port1
```

- **Sirve para:** Consultar dirección IPv4 y datos operativos de una interfaz específica sin listar todos los puertos.
- **Parámetros:** `get system interface`: información de interfaces; `port1`: nombre de la interfaz (reemplazar según el equipo); sin flags.
- **Ejemplo de uso:** Antes de un failover de ISP, revisar la IP y el estado de la WAN `port1`. Si la consulta exacta no se admite en tu versión, usar `get system interface` o `show system interface port1`.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/administration-guide/901037/connecting-to-the-cli

> Pendiente de validación en laboratorio; confirmar soporte en la versión FortiOS instalada.
