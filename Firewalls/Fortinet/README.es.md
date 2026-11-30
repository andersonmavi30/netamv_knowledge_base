# Fortinet — FortiOS

[🇬🇧 English](README.md) · [🇨🇴 Español](README.es.md) · [↩ Firewalls](../README.es.md)

Información de FortiGate, diagnóstico, interfaces y filtros CLI.

## 📋 Guías rápidas CLI

- [Consultas / estado](FortiOS/01-show.es.md) · [EN](FortiOS/01-show.md)
- [Diagnóstico](FortiOS/02-troubleshooting.es.md) · [EN](FortiOS/02-troubleshooting.md)
- [Configuración de interfaces](FortiOS/03-interfaces.es.md) · [EN](FortiOS/03-interfaces.md)
- [Filtros de salida](FortiOS/04-filters.es.md) · [EN](FortiOS/04-filters.md)
- [Configuración general](FortiOS/05-configuration.es.md) · [EN](FortiOS/05-configuration.md)

**Versiones:** FortiOS 7.x (orientativo; confirma la sintaxis en tu versión). Los ejemplos **no están marcados como validados en laboratorio**.

**Seguridad:** los comandos de configuración y depuración pueden afectar el tráfico. Primero prueba en laboratorio.

---

## 📚 Referencia CLI completa FortiOS — todos los comandos en una página

A continuación se incluyen directamente todas las categorías y ejemplos. No necesitas abrir otros archivos para consultar comandos; los archivos originales permanecen para enlaces y mantenimiento.

## 1. Estado y consultas

### 🔎 Consultas y estado


**Plataforma:** Fortinet / FortiOS · **Compatibilidad:** FortiOS 7.x (comprueba tu versión exacta).

#### `get system status`

```text
get system status | grep -i hostname
```

- **Sirve para:** Muestra hostname, firmware e identificadores del sistema.
- **Parámetros:** Sin parámetros.
- **Ejemplo de uso:** Identificar firmware antes de diagnosticar.

- **Filtro práctico:** `get system status | grep -i hostname` — Ubica rápidamente el hostname.

#### `get system performance status`

```text
get system performance status | grep -i cpu
```

- **Sirve para:** Consulta CPU, memoria, uptime y estadísticas de sesiones.
- **Parámetros:** Sin parámetros.
- **Ejemplo de uso:** Revisión rápida de salud.

- **Filtro práctico:** `get system performance status | grep -i cpu` — Filtra líneas relacionadas con CPU.

#### `get system interface`

```text
get system interface | grep -i port3
```

- **Sirve para:** Lista estado y direccionamiento de interfaces.
- **Parámetros:** Sin parámetros.
- **Ejemplo de uso:** Consultar la IP de una interfaz.

- **Filtro práctico:** `get system interface | grep -i port3` — Encuentra port3; para ver todas sus propiedades consulta la salida completa.

#### `get router info routing-table all`

```text
get router info routing-table all | grep 198.51.100
```

- **Sirve para:** Muestra la tabla de enrutamiento.
- **Parámetros:** all: muestra rutas de varios protocolos.
- **Ejemplo de uso:** Validar el siguiente salto hacia una red.

- **Filtro práctico:** `get router info routing-table all | grep 198.51.100` — Busca un prefijo; filtrar texto no equivale a consultar la ruta efectiva.

#### `get system arp`

```text
get system arp | grep 192.0.2.10
```

- **Sirve para:** Consultar la tabla ARP IPv4 y localizar la dirección MAC y la interfaz asociadas a una IP.
- **Parámetros:** `grep 192.0.2.10`: muestra solo las líneas que contienen esa IP; el filtrado es textual.
- **Ejemplo de uso:** Comprobar si el FortiGate aprendió la MAC de un gateway o servidor antes de investigar una falla de conectividad.
- **Precaución:** Si no aparece la IP, podría no existir una entrada ARP activa; comprueba la interfaz y el VDOM correspondiente.


> **Nota:** Referencia rápida, no verificada en laboratorio; confirma sintaxis y permisos en tu modelo y versión.

**Fuente del fabricante:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

#### `get router info routing-table database`

```text
get router info routing-table database
```

- **Sirve para:** Consultar la base IPv4 de rutas, incluidas rutas candidatas no instaladas.
- **Parámetros:** `database`: muestra base de rutas y no solo entradas activas.
- **Ejemplo de uso:** Verificar si una ruta fue aprendida pero no instalada.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/administration-guide/139692/routing-concepts

> Pendiente de validación en laboratorio; confirma disponibilidad por versión.

#### `get router info routing-table connected`

```text
get router info routing-table connected
```

- **Sirve para:** Listar rutas IPv4 directamente conectadas del FortiGate.
- **Parámetros:** `connected`: limita rutas conectadas; confirmar disponibilidad según versión.
- **Ejemplo de uso:** Revisar subredes conectadas al firewall.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/administration-guide/139692/routing-concepts

> Pendiente de validación en laboratorio; confirma disponibilidad por versión.

#### `get router info routing-table static`

```text
get router info routing-table static
```

- **Sirve para:** Listar rutas IPv4 estáticas instaladas.
- **Parámetros:** `static`: filtra las rutas IPv4 de origen estático.
- **Ejemplo de uso:** Validar una ruta estática entre VDOM internos.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/administration-guide/139692/routing-concepts

> Pendiente de validación en laboratorio; confirma disponibilidad por versión.

#### `show full-configuration`

```text
show full-configuration
```

- **Sirve para:** Mostrar toda la configuración, incluidos valores predeterminados, dentro del ámbito actual.
- **Parámetros:** `full-configuration`: incluye valores por defecto omitidos en `show`; puede contener datos sensibles.
- **Ejemplo de uso:** Comparar opciones durante una auditoría privada.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-reference

> Pendiente de validación en laboratorio; no publiques configuraciones, logs ni secretos.

#### `get system interface port1`

```text
get system interface port1
```

- **Sirve para:** Consultar dirección IPv4 y datos operativos de una interfaz específica sin listar todos los puertos.
- **Parámetros:** `get system interface`: información de interfaces; `port1`: nombre de la interfaz (reemplazar según el equipo); sin flags.
- **Ejemplo de uso:** Antes de un failover de ISP, revisar la IP y el estado de la WAN `port1`. Si la consulta exacta no se admite en tu versión, usar `get system interface` o `show system interface port1`.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/administration-guide/901037/connecting-to-the-cli

> Pendiente de validación en laboratorio; confirmar soporte en la versión FortiOS instalada.

---

## 2. Diagnóstico

### 🛠️ Diagnóstico


**Plataforma:** Fortinet / FortiOS · **Compatibilidad:** FortiOS 7.x (comprueba tu versión exacta).

#### `execute ping 192.0.2.10`

```text
execute ping 192.0.2.10
```

- **Sirve para:** Prueba conectividad ICMP hacia un host.
- **Parámetros:** Cambia la IP de documentación por la del laboratorio.
- **Ejemplo de uso:** Probar alcance antes de revisar políticas.

- **Filtro práctico:** `get router info routing-table all | grep 192.0.2` — Tras fallar el ping, busca el prefijo del laboratorio.

#### `execute traceroute 192.0.2.10`

```text
execute traceroute 192.0.2.10
```

- **Sirve para:** Consulta los saltos de red hacia un destino.
- **Parámetros:** La IP es el destino.
- **Ejemplo de uso:** Detectar una ruta inesperada.

- **Filtro práctico:** `get router info routing-table all | grep 192.0.2` — Comprueba la ruta después del traceroute.

#### `diagnose sniffer packet any 'host 192.0.2.10 and tcp port 443' 4 20 l`

```text
diagnose sniffer packet any 'host 192.0.2.10 and tcp port 443' 4 20 l
```

- **Sirve para:** Captura paquetes coincidentes; termina tras 20 paquetes.
- **Parámetros:** any: todas las interfaces; filtro: host y puerto TCP; 4: interfaz y cabecera; 20: máximo de paquetes; l: hora local.
- **Ejemplo de uso:** Confirmar interfaz de entrada y salida del TCP/443.
- **Precaución:** Las capturas pueden mostrar metadatos. Limita el alcance; Ctrl+C detiene antes.

- **Filtro práctico:** `diagnose sniffer packet any 'host 192.0.2.10 and tcp port 443' 4 20 l` — El filtro BPF ya está dentro del sniffer; no requiere pipe.

#### `diagnose vpn tunnel list`

```text
diagnose vpn tunnel list | grep -i name=
```

- **Sirve para:** Consulta información de diagnóstico de túneles IPsec.
- **Parámetros:** Sin parámetros.
- **Ejemplo de uso:** Comprobar SAs en el diagnóstico de VPN.

- **Filtro práctico:** `diagnose vpn tunnel list | grep -i name=` — Busca nombres de túneles; revisa la salida completa para conocer su estado.


> **Nota:** Referencia rápida, no verificada en laboratorio; confirma sintaxis y permisos en tu modelo y versión.

**Fuente del fabricante:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

#### `sudo root execute ping 1.1.1.1`

```text
sudo root execute ping 1.1.1.1
```

- **Sirve para:** Ejecutar ping desde el VDOM root, si los permisos lo permiten.
- **Parámetros:** `sudo root`: VDOM objetivo; `execute ping`: prueba de conectividad.
- **Ejemplo de uso:** Validar salida desde el VDOM apropiado.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/597696/vdom-overview

> Pendiente de validación en laboratorio; confirma versión y contexto.

#### `execute ping-options view-settings`

```text
execute ping-options view-settings
```

- **Sirve para:** Consultar opciones actuales de ping en FortiOS sin modificarlas.
- **Parámetros:** `ping-options`: opciones ICMP; `view-settings`: muestra valores actuales.
- **Ejemplo de uso:** Confirmar IP origen y repeticiones antes de probar.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-reference/93620/execute-ping-options

> Pendiente de validación en laboratorio; confirma versión y contexto.

#### `execute ping-options source 192.0.2.1`

```text
execute ping-options source 192.0.2.1
```

- **Sirve para:** Elegir IPv4 origen para los siguientes pings del FortiGate.
- **Parámetros:** `source 192.0.2.1`: dirección local de ejemplo; afecta pruebas posteriores.
- **Ejemplo de uso:** Probar conectividad desde una interfaz interna concreta.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-reference/93620/execute-ping-options

> Pendiente de validación en laboratorio; confirma versión y contexto.

#### `execute traceroute-options view-settings`

```text
execute traceroute-options view-settings
```

- **Sirve para:** Mostrar opciones actuales de traceroute en FortiOS.
- **Parámetros:** `traceroute-options`: opciones de trazado; `view-settings`: consulta.
- **Ejemplo de uso:** Revisar origen e interfaz de salida antes de trazar una ruta.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-reference

> Pendiente de validación en laboratorio; confirma versión y contexto.

#### `diagnose debug crashlog read`

```text
diagnose debug crashlog read
```

- **Sirve para:** Consultar registros de fallos de procesos o del sistema FortiOS.
- **Parámetros:** `crashlog read`: muestra historial de fallos; puede incluir datos de diagnóstico.
- **Ejemplo de uso:** Investigar reinicios de procesos o caídas inesperadas.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

> Pendiente de validación en laboratorio; confirma versión.

#### `execute traceroute-options source 192.0.2.1`

```text
execute traceroute-options source 192.0.2.1
```

- **Sirve para:** Seleccionar IPv4 local de origen para los próximos traceroutes.
- **Parámetros:** `source`: IPv4 local usada por traceroute.
- **Ejemplo de uso:** Probar la ruta desde una interfaz de VDOM.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-reference

> Pendiente de validación en laboratorio.

#### `diagnose sniffer packet any 'host 192.0.2.50' 4 20 a`

```text
diagnose sniffer packet any 'host 192.0.2.50' 4 20 a
```

- **Sirve para:** Inspeccionar tráfico limitado hacia o desde una IP ilustrativa de FortiAnalyzer.
- **Parámetros:** `any`: interfaces; `host`: IP FAZ; `4`: detalle; `20`: límite; `a`: marca temporal.
- **Ejemplo de uso:** Comprobar por dónde pasa el tráfico de logs.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/administration-guide/680228/performing-a-sniffer-trace-or-packet-capture

> Pendiente de validación en laboratorio.

---

## 3. Configuración de interfaces

### 🔌 Configuración de interfaces


**Plataforma:** Fortinet / FortiOS · **Compatibilidad:** FortiOS 7.x (comprueba tu versión exacta).

#### `show system interface`

```text
show system interface | grep -f port3
```

- **Sirve para:** Consulta configuración actual de interfaces.
- **Parámetros:** Sin parámetros.
- **Ejemplo de uso:** Revisar antes de modificar una interfaz.

- **Filtro práctico:** `show system interface | grep -f port3` — Consulta el bloque de configuración del puerto con contexto.

#### `config system interface`

```text
config system interface
    edit "port3"
        set alias "LAB-LAN"
        set ip 192.0.2.1 255.255.255.0
        set allowaccess ping
    next
end
```

- **Sirve para:** Configura IP, alias y acceso de administración en una interfaz de laboratorio.
- **Parámetros:** edit: selecciona port3; set ip: IPv4/máscara; set allowaccess: protocolos permitidos; next/end: guardar y salir.
- **Ejemplo de uso:** Permitir ping a una interfaz de laboratorio.
- **Precaución:** Los cambios aplican inmediatamente. set allowaccess reemplaza la lista previa; nunca pegar sin revisar en producción.

- **Filtro práctico:** `show system interface | grep -f port3` — Valida IP, alias y accesos de port3 después de configurar.


> **Nota:** Referencia rápida, no verificada en laboratorio; confirma sintaxis y permisos en tu modelo y versión.

**Fuente del fabricante:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

#### `diagnose hardware deviceinfo nic port1`

```text
diagnose hardware deviceinfo nic port1
```

- **Sirve para:** Consultar datos físicos de enlace, contadores y controlador de la NIC donde esté disponible.
- **Parámetros:** `diagnose hardware deviceinfo nic`: diagnóstico de tarjeta de red; `port1`: interfaz que se consulta; sin flags.
- **Caso de uso:** Investigar negociación o errores físicos en port1 cuando la WAN presenta intermitencia.
- **Precaución:** Los datos varían por modelo FortiGate, ASIC y versión FortiOS.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

> Pendiente de validación en laboratorio.

---

## 4. Filtros de salida

### 🔍 Filtros de salida


**Plataforma:** Fortinet / FortiOS · **Compatibilidad:** FortiOS 7.x (comprueba tu versión exacta).

#### `get system status | grep Version`

```text
get system status | grep Version
```

- **Sirve para:** Muestra líneas que contienen Version.
- **Parámetros:** |: tubería; grep: búsqueda de texto.
- **Ejemplo de uso:** Localizar versión de firmware.

- **Filtro práctico:** `get system status | grep -i hostname` — Ejemplo real: busca el hostname sin distinguir mayúsculas.

#### `get system status | grep -i hostname`

```text
get system status | grep -i hostname
```

- **Sirve para:** Busca sin distinguir mayúsculas/minúsculas.
- **Parámetros:** -i: ignora mayúsculas/minúsculas.
- **Ejemplo de uso:** Buscar el hostname sin importar mayúsculas.

- **Filtro práctico:** `get system status | grep -i version` — Busca la versión del firmware con -i.

#### `show system interface | grep -f port3`

```text
show system interface | grep -f port3
```

- **Sirve para:** Muestra el bloque de configuración coincidente con contexto (si es compatible).
- **Parámetros:** -f: salida con contexto de configuración.
- **Ejemplo de uso:** Ubicar los ajustes de port3.

- **Filtro práctico:** `show firewall address | grep -f LAB-NET` — Conserva el contexto del objeto coincidente.

#### `get system interface | grep -n port3`

```text
get system interface | grep -n port3
```

- **Sirve para:** Muestra coincidencias con número de línea.
- **Parámetros:** -n: numeración de líneas.
- **Ejemplo de uso:** Encontrar port3 en salidas extensas.

- **Filtro práctico:** `diagnose vpn tunnel list | grep -n name=` — Busca nombres de túneles con números de línea.


> **Nota:** Referencia rápida, no verificada en laboratorio; confirma sintaxis y permisos en tu modelo y versión.

**Fuente del fabricante:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

#### `get system global | grep vdom-mode`

```text
get system global | grep vdom-mode
```

- **Sirve para:** Verificar el modo configurado de dominios virtuales.
- **Parámetros:** `get system global`: parámetros globales; `grep vdom-mode`: muestra campo relacionado.
- **Ejemplo de uso:** Confirmar multi-VDOM tras un cambio controlado.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/317358

> Pendiente de validación en laboratorio; confirmar contexto y respaldos.

#### `get system performance status | grep Uptime`

```text
get system performance status | grep Uptime
```

- **Sirve para:** Extraer el tiempo encendido del FortiGate desde sus métricas.
- **Parámetros:** `performance status`: métricas del equipo; `grep Uptime`: filtra línea de uptime (sensible a mayúsculas).
- **Ejemplo de uso:** Relacionar una caída con un reinicio reciente.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

> Pendiente de validación en laboratorio; confirma versión.

#### `show | grep -f FW_SITE_A`

```text
show | grep -f FW_SITE_A
```

- **Sirve para:** Encontrar un objeto o ajuste dentro del contexto de configuración actual incluyendo líneas relacionadas.
- **Parámetros:** `show`: contexto actual; `grep -f FW_SITE_A`: filtro FortiOS con contexto; verificar salida.
- **Ejemplo de uso:** Encontrar referencias a un objeto de dirección o política.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-reference

> Pendiente de validación en laboratorio; no publiques configuraciones, logs ni secretos.

---

