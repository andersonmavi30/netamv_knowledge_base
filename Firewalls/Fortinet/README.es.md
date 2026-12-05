# Fortinet — FortiOS

[🇬🇧 English](README.md) · [🇨🇴 Español](README.es.md) · [↩ Firewalls](../README.es.md)

Información de FortiGate, diagnóstico, interfaces y filtros CLI.

## 📋 Referencia CLI — ir a cada sección de esta misma página

- [Consultas y estado](#1-estado-y-consultas)
- [Diagnóstico](#2-diagnóstico)
- [Configuración de interfaces](#3-configuración-de-interfaces)
- [Filtros de salida](#4-filtros-de-salida)
- [Configuración general](#5-configuración-general)
- [Comandos operativos](#6-comandos-operativos)
- [Comandos de campo](#7-comandos-de-campo)
- [Captura y debug](#8-captura-y-diagnóstico-de-paquetes)
- [Verificaciones extendidas](#9-verificaciones-operativas-extendidas)
- [Consultas específicas](#10-consultas-específicas)
- [Recetas paso a paso](#11-recetas-de-configuración-paso-a-paso)
- [VPN IPsec completa entre dos FortiGate](#12-vpn-ipsec-sitio-a-sitio-completa-dos-fortigate)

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

## 5. Configuración general

### ⚙️ Configuración general


**Plataforma:** Fortinet / FortiOS · **Versiones de referencia:** FortiOS 7.x. Confirma el comando en tu versión instalada.

#### `config system global`

```text
config system global
    set hostname FGT-LAB
end
```

**Validar con:**

```text
get system status | grep -i hostname
```


- **Sirve para:** Cambia el nombre del firewall.
- **Parámetros:** set hostname: nuevo nombre; end: aplicar y salir.
- **Ejemplo de uso:** Nombrar un FortiGate de laboratorio.

- **Verificación:** `get system status | grep -i hostname` — Comprueba el hostname configurado.

#### `config system dns`

```text
config system dns
    set primary 1.1.1.1
    set secondary 9.9.9.9
end
```

**Validar con:**

```text
show system dns | grep -i primary
```


- **Sirve para:** Configura los servidores DNS del dispositivo.
- **Parámetros:** primary: DNS preferido; secondary: DNS alterno.
- **Ejemplo de uso:** Resolver FQDN desde el firewall.
- **Precaución:** Cambiar DNS puede afectar actualizaciones y objetos FQDN.

- **Verificación:** `show system dns | grep -i primary` — Verifica el DNS primario.

#### `config firewall address`

```text
config firewall address
    edit "LAB-NET"
        set subnet 192.0.2.0 255.255.255.0
    next
end
```

**Validar con:**

```text
show firewall address | grep -f LAB-NET
```


- **Sirve para:** Crea un objeto de dirección IPv4 de una subred.
- **Parámetros:** edit: nombre; set subnet: red y máscara; next: guardar.
- **Ejemplo de uso:** Usar LAB-NET en una política de prueba.

- **Verificación:** `show firewall address | grep -f LAB-NET` — Revisa el objeto creado.

#### `config firewall addrgrp`

```text
config firewall addrgrp
    edit "LAB-SOURCES"
        set member "LAB-NET"
    next
end
```

**Validar con:**

```text
show firewall addrgrp | grep -f LAB-SOURCES
```


- **Sirve para:** Crea un grupo con un objeto de direcciones existente.
- **Parámetros:** set member: objetos existentes; reemplaza los miembros actuales.
- **Ejemplo de uso:** Agrupar orígenes del laboratorio.
- **Precaución:** Verifica que exista LAB-NET; set member puede sobrescribir miembros.

- **Verificación:** `show firewall addrgrp | grep -f LAB-SOURCES` — Revisa los miembros del grupo.

#### `config router static`

```text
config router static
    edit 0
        set dst 198.51.100.0 255.255.255.0
        set gateway 192.0.2.254
        set device "port3"
    next
end
```

**Validar con:**

```text
get router info routing-table all | grep 198.51.100
```


- **Sirve para:** Agrega una ruta estática IPv4.
- **Parámetros:** edit 0: nueva entrada; dst: destino/máscara; gateway: siguiente salto; device: interfaz de salida.
- **Ejemplo de uso:** Llegar a una red de laboratorio por port3.
- **Precaución:** Supone que port3 llega a 192.0.2.254; una ruta incorrecta afecta el tráfico.

- **Verificación:** `get router info routing-table all | grep 198.51.100` — Busca la ruta instalada; comprueba la conectividad por separado.

#### `config firewall service custom`

```text
config firewall service custom
    edit "LAB-HTTPS-8443"
        set tcp-portrange 8443
    next
end
```

**Validar con:**

```text
show firewall service custom | grep -f LAB-HTTPS-8443
```


- **Sirve para:** Define un servicio TCP personalizado para políticas.
- **Parámetros:** tcp-portrange: puerto o rango de destino TCP.
- **Ejemplo de uso:** Usar el puerto 8443 en una política de laboratorio.

- **Verificación:** `show firewall service custom | grep -f LAB-HTTPS-8443` — Consulta los ajustes del servicio TCP personalizado.


> Referencia breve, no validada en laboratorio. Valida con la ayuda de la CLI y documentación del modelo/release.

**Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.2/administration-guide/777334/basic-configuration · https://docs.fortinet.com/document/fortigate/7.6.6/cli-reference/200835411/config-router-static

#### `config system global`

```text
config system global
    set vdom-mode multi-vdom
end
```

- **Sirve para:** Activar multi-VDOM globalmente; el cambio puede afectar acceso y redes existentes.
- **Parámetros:** `set vdom-mode multi-vdom`: habilita VDOM independientes; `end`: guarda y sale.
- **Ejemplo de uso:** Solo durante mantenimiento autorizado tras respaldar configuración.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/317358

> Pendiente de validación en laboratorio; confirmar contexto y respaldos.

#### `config vdom`

```text
config vdom
    edit LAB
    next
end
```

- **Sirve para:** Entrar o crear el VDOM ilustrativo LAB para su configuración; la creación modifica el sistema.
- **Parámetros:** `config vdom`: tabla de VDOM; `edit LAB`: selecciona o crea; `next/end`: cierra/guarda.
- **Ejemplo de uso:** Preparar un VDOM de laboratorio; comprobar nombres antes de editar.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/317358

> Pendiente de validación en laboratorio; confirmar contexto y respaldos.

#### `config global`

```text
config global
```

- **Sirve para:** Entrar al contexto global de FortiOS desde una sesión multi-VDOM.
- **Parámetros:** `config global`: cambia contexto CLI; es distinto de `config system global`.
- **Ejemplo de uso:** Consultar ajustes globales cuando la sesión está dentro de un VDOM.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/317358

> Pendiente de validación en laboratorio; confirmar contexto y respaldos.

#### `config system sdwan`

```text
config system sdwan
```

- **Sirve para:** Entrar al contexto de SD-WAN en FortiOS 7.x; no altera miembros hasta realizar cambios.
- **Parámetros:** `config system sdwan`: sustituye al comando antiguo `config system virtual-wan-link`.
- **Ejemplo de uso:** Consultar o preparar una configuración autorizada de miembros SD-WAN.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-reference/76620/config-system-sdwan

> Pendiente de validación en laboratorio. Atención: ver impacto antes de ejecutarlo.

#### `show system vdom-link`

```text
show system vdom-link
```

- **Sirve para:** Consultar enlaces inter-VDOM configurados sin modificarlos.
- **Parámetros:** `system vdom-link`: muestra definición de los enlaces; requiere contexto global y configuración compatible.
- **Ejemplo de uso:** Identificar el enlace que conecta dos VDOM antes de revisar rutas y políticas.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.10/cli-reference/232114316/config-system-vdom-link

> Pendiente de validación en laboratorio.

---

## 6. Comandos operativos

### 📋 Comandos adicionales de operación


**Familia de versiones:** 7.x. La disponibilidad depende de modelo, licencia y versión.

#### `get firewall policy`

```text
get firewall policy | grep -i name
```

- **Sirve para:** Lista resumen de políticas (campos varían).
- **Parámetros:** Sin flags.
- **Caso real:** Identificar reglas activas.
- **Filtro/validación:** `get firewall policy | grep -i name`

#### `diagnose sys session stat`

```text
diagnose sys session stat | grep -i session
```

- **Sirve para:** Consulta sesiones y recursos.
- **Parámetros:** stat: estadísticas de sesión.
- **Caso real:** Detectar consumo elevado de sesiones.
- **Filtro/validación:** `diagnose sys session stat | grep -i session`

#### `get router info routing-table details 198.51.100.0`

```text
get router info routing-table details 198.51.100.0
```

- **Sirve para:** Consulta rutas del destino; valida sintaxis.
- **Parámetros:** details: muestra detalle.
- **Caso real:** Investigar ruta faltante.
- **Filtro/validación:** `get router info routing-table all | grep 198.51.100`

#### `diagnose vpn ike gateway list`

```text
diagnose vpn ike gateway list | grep -i name=
```

- **Sirve para:** Consulta gateways IKE y su estado.
- **Parámetros:** list: lista de gateways.
- **Caso real:** Revisar estado fase 1.
- **Filtro/validación:** `diagnose vpn ike gateway list | grep -i name=`


#### `execute backup full-config tftp lab-backup.conf 192.0.2.20`

```text
execute backup full-config tftp lab-backup.conf 192.0.2.20
```

- **Sirve para:** Exporta configuración completa a TFTP confiable.
- **Parámetros:** archivo e IP del servidor: destino.
- **Caso real:** Respaldo antes de cambios de laboratorio.
- **Filtro/validación:** `execute backup full-config ?`

#### `diagnose debug reset`

```text
diagnose debug reset
```

- **Sirve para:** Reinicia filtros y estado de depuración.
- **Parámetros:** reset: limpia debug.
- **Caso real:** Preparar una sesión debug corta.
- **Filtro/validación:** `diagnose debug status`


> No probado en laboratorio; verificar con la ayuda CLI y documentación de la versión antes de ejecutarlo. Los respaldos completos y las salidas de diagnóstico pueden contener datos sensibles.

#### `execute update-now`

```text
execute update-now
```

- **Sirve para:** Solicitar una actualización inmediata de firmas FortiGuard.
- **Parámetros:** `update-now`: inicia actualización; requiere conectividad y puede modificar firmas.
- **Ejemplo de uso:** Actualizar firmas IPS/AV durante mantenimiento autorizado.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

> Pendiente de validación en laboratorio. Usar solo durante diagnóstico autorizado.

#### `diagnose log test`

```text
diagnose log test
```

- **Sirve para:** Generar logs de prueba para comprobar el sistema de registro FortiOS.
- **Parámetros:** `log test`: crea eventos de prueba; no es solo una prueba de conectividad.
- **Ejemplo de uso:** Comprobar si FortiAnalyzer recibe eventos de prueba.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

> Pendiente de validación en laboratorio; no publiques configuraciones, logs ni secretos.

#### `execute log fortianalyzer test-connectivity`

```text
execute log fortianalyzer test-connectivity
```

- **Sirve para:** Probar la conexión del FortiGate con los servidores FortiAnalyzer configurados.
- **Parámetros:** `log fortianalyzer test-connectivity`: prueba activa de comunicación; requiere FAZ configurado.
- **Ejemplo de uso:** Confirmar conectividad antes de investigar logs no enviados.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

> Pendiente de validación en laboratorio; no publiques configuraciones, logs ni secretos.

#### `execute factoryreset`

```text
execute factoryreset
```

- **Sirve para:** Restablecer el FortiGate a valores de fábrica y reiniciar, borrando la mayor parte de la configuración.
- **Parámetros:** `factoryreset`: reseteo destructivo y reinicio; exigir backup y acceso de recuperación.
- **Ejemplo de uso:** Usar solo en baja de equipo autorizada o laboratorio aislado.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.7/administration-guide/702257/configuration-backups-and-reset

> Pendiente de validación en laboratorio. Atención: ver impacto antes de ejecutarlo.

#### `execute factoryreset2`

```text
execute factoryreset2
```

- **Sirve para:** Reiniciar gran parte de la configuración conservando ciertos elementos de sistema/red; distinto de reset completo.
- **Parámetros:** `factoryreset2`: conserva ajustes del sistema, interfaces, VDOM, rutas estáticas y switches virtuales según versión; sigue siendo destructivo.
- **Ejemplo de uso:** Usar solo con plan de recuperación y acceso local/consola.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.7/administration-guide/702257/configuration-backups-and-reset

> Pendiente de validación en laboratorio. Atención: ver impacto antes de ejecutarlo.

#### `diagnose sys kill 11 1234`

```text
diagnose sys kill 11 1234
```

- **Sirve para:** Enviar la señal 11 a un PID, interrumpiéndolo o provocando un fallo.
- **Parámetros:** `kill 11`: envía SIGSEGV; `1234`: PID ficticio; nunca copiar sin verificar.
- **Ejemplo de uso:** Solo bajo indicación de Fortinet TAC tras identificar el proceso.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

> PELIGRO: no ejecutar sin aprobación explícita del TAC.

---

## 7. Comandos de campo

### 🧰 Comandos operativos — Fortinet FortiOS


**Versión orientativa:** FortiOS 7.x. Verificar comandos en equipo real.

#### `get system ha status`

```text
get system ha status | grep -i mode
```

- **Sirve para:** Consulta clúster HA.
- **Parámetros:** Sin flags
- **Filtro / consulta:** `get system ha status | grep -i mode`




#### `show firewall address`

```text
show firewall address | grep -f LAB-NET
```

- **Sirve para:** Consulta objetos address.
- **Parámetros:** Sin flags
- **Filtro / consulta:** `show firewall address | grep -f LAB-NET`

#### `diagnose sys sdwan member 1`

```text
diagnose sys sdwan member 1
```

- **Sirve para:** Muestra detalles del miembro SD-WAN con secuencia 1, sin listar todos los miembros.
- **Parámetros:** member 1: selecciona el ID de secuencia 1 de SD-WAN; depende de la configuración.
- **Ejemplo de uso:** Investigar el enlace WAN específico durante un incidente con el ISP.
- **Filtro / consulta:** El ID del miembro ya limita la consulta; no requiere pipe.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.7/cli-reference/235530229/diagnose-sys

#### `diagnose hardware sysinfo conserve`

```text
diagnose hardware sysinfo conserve
```

- **Sirve para:** Consulta el estado del modo de conservación de memoria.
- **Parámetros:** diagnose hardware sysinfo: diagnóstico del sistema; conserve: detalles de protección de memoria.
- **Ejemplo de uso:** Comprobar si la presión de memoria explica alertas o problemas de conexiones nuevas.
- **Referencia:** https://docs.fortinet.com/document/fortigate/7.2.13/cli-reference/473204947/diagnose-hardware

> Ejemplos pendientes de validación práctica. Confirma versión y sintaxis con la ayuda de CLI.

---

## 8. Captura y diagnóstico de paquetes

### 🧪 Captura y depuración — Fortinet FortiOS


**Versión orientativa:** FortiOS 7.x.

> ⚠️ Captura y debug pueden generar carga o datos sensibles. Utilízalos solo en entornos autorizados, con filtros y límites; detén al finalizar.

#### diagnose sniffer packet any 'host 192.0.2.10 and tcp port 443' 4 20 a

```text
diagnose sniffer packet any 'host 192.0.2.10 and tcp port 443' 4 20 a
```

- **Sirve para:** Captura hasta 20 paquetes TCP/443 del host, mostrando interfaces.
- **Parámetros:** any: todas las interfaces; BPF: host/puerto; 4: cabecera e interfaz; 20: máximo; a: hora absoluta.
- **Caso real:** Identificar interfaces de entrada/salida en una conexión HTTPS fallida.

#### diagnose sniffer packet any 'arp or icmp' 4 20 a

```text
diagnose sniffer packet any 'arp or icmp' 4 20 a
```

- **Sirve para:** Revisa ARP e ICMP con captura limitada.
- **Parámetros:** arp or icmp: alternativas BPF; 20: máximo.
- **Caso real:** Ver si ARP y ping llegan al firewall.

#### diagnose debug disable

```text
diagnose debug disable
diagnose debug reset
```

- **Sirve para:** Detiene el debug y limpia filtros anteriores.
- **Parámetros:** disable: detiene depuración; reset: limpia opciones.
- **Caso real:** Dejar el firewall sin debug después del diagnóstico.

**Referencia del fabricante:** https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/680228/performing-a-sniffer-trace-cli-and-packet-capture

**Aviso:** no todos los equipos soportan sniffer/EPC en hardware de forwarding. Debug de protocolos no equivale a PCAP.

#### `diagnose sniffer packet any 'src host 192.0.2.10 and dst host 198.51.100.20' 4 20 a`

```text
diagnose sniffer packet any 'src host 192.0.2.10 and dst host 198.51.100.20' 4 20 a
```

- **Sirve para:** Capturar hasta 20 paquetes entre origen y destino definidos.
- **Parámetros:** `any`: todas interfaces; `src/dst host`: filtro de dirección; `4`: cabecera/interfaz; `20`: límite; `a`: timestamp absoluto.
- **Ejemplo de uso:** Verificar entrada y salida de un flujo de prueba.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/administration-guide/680228/performing-a-sniffer-trace-or-packet-capture

> Pendiente de validación en laboratorio. Usar solo durante diagnóstico autorizado.

#### `diagnose sniffer packet port1 'src host 192.0.2.10 and icmp' 4 20 a`

```text
diagnose sniffer packet port1 'src host 192.0.2.10 and icmp' 4 20 a
```

- **Sirve para:** Capturar una traza ICMP limitada desde un origen en port1.
- **Parámetros:** `port1`: interfaz ejemplo; `src host`: origen; `icmp`: protocolo; `4 20 a`: detalle, cantidad y timestamp.
- **Ejemplo de uso:** Comprobar si ICMP llega al puerto interno esperado.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.8/administration-guide/680228/performing-a-sniffer-trace-or-packet-capture

> Pendiente de validación en laboratorio. Usar solo durante diagnóstico autorizado.

#### `diagnose debug flow trace stop`

```text
diagnose debug flow trace stop
```

- **Sirve para:** Detener una sesión activa de trazas de flujo.
- **Parámetros:** `flow trace stop`: detiene el trace; usar `diagnose debug reset` para limpieza completa.
- **Ejemplo de uso:** Cerrar las trazas cuando ya se obtuvo evidencia.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Pendiente de validación en laboratorio. Usar solo durante diagnóstico autorizado.

#### `diagnose debug flow filter clear`

```text
diagnose debug flow filter clear
```

- **Sirve para:** Limpiar filtros previos del debug de flujo.
- **Parámetros:** `flow filter clear`: elimina filtros IPv4 de trazas.
- **Ejemplo de uso:** Preparar una sesión de diagnóstico limpia.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Pendiente de validación en laboratorio; recuerda detener y resetear el debug.

#### `diagnose debug flow filter addr 192.0.2.10`

```text
diagnose debug flow filter addr 192.0.2.10
```

- **Sirve para:** Filtrar el tráfico relacionado con una IP específica.
- **Parámetros:** `addr`: coincide con IP del host; `192.0.2.10`: ejemplo.
- **Ejemplo de uso:** Reducir los logs a un host de prueba.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Pendiente de validación en laboratorio; recuerda detener y resetear el debug.

#### `diagnose debug flow filter saddr 192.0.2.10`

```text
diagnose debug flow filter saddr 192.0.2.10
```

- **Sirve para:** Filtrar paquetes cuyo origen es una dirección IPv4 concreta.
- **Parámetros:** `saddr`: filtro por IPv4 origen.
- **Ejemplo de uso:** Rastrear tráfico generado por una estación.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Pendiente de validación en laboratorio; recuerda detener y resetear el debug.

#### `diagnose debug flow filter daddr 198.51.100.20`

```text
diagnose debug flow filter daddr 198.51.100.20
```

- **Sirve para:** Filtrar paquetes hacia una dirección IPv4 destino.
- **Parámetros:** `daddr`: filtro por IPv4 destino.
- **Ejemplo de uso:** Comprobar políticas hacia un servidor.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Pendiente de validación en laboratorio; recuerda detener y resetear el debug.

#### `diagnose debug flow trace start 20`

```text
diagnose debug flow trace start 20
```

- **Sirve para:** Iniciar hasta 20 registros de traza del flujo filtrado.
- **Parámetros:** `trace start 20`: inicia una traza limitada; configurar filtros primero.
- **Ejemplo de uso:** Revisar decisiones de política y routing de una sesión.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Pendiente de validación en laboratorio; detener con `diagnose debug disable`, `diagnose debug flow trace stop` y `diagnose debug reset`.

#### `diagnose debug flow show function-name enable`

```text
diagnose debug flow show function-name enable
```

- **Sirve para:** Incluir nombres de funciones internas en mensajes del debug.
- **Parámetros:** `show function-name enable`: agrega nombres de función a la salida.
- **Ejemplo de uso:** Identificar la etapa en que se descarta un paquete.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Pendiente de validación en laboratorio; detener con `diagnose debug disable`, `diagnose debug flow trace stop` y `diagnose debug reset`.

#### `diagnose debug flow show iprope enable`

```text
diagnose debug flow show iprope enable
```

- **Sirve para:** Incluir detalles del procesamiento de políticas cuando la versión lo permita.
- **Parámetros:** `show iprope enable`: detalles del motor de políticas; depende de versión.
- **Ejemplo de uso:** Revisar coincidencias de políticas en una traza.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Pendiente de validación en laboratorio; detener con `diagnose debug disable`, `diagnose debug flow trace stop` y `diagnose debug reset`.

#### `diagnose debug enable`

```text
diagnose debug enable
```

- **Sirve para:** Habilitar la impresión de diagnóstico previamente configurado con filtros.
- **Parámetros:** `debug enable`: comienza a mostrar mensajes; detener luego con disable y reset.
- **Ejemplo de uso:** Iniciar diagnóstico de políticas tras limitar la cantidad de trazas.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> Pendiente de validación en laboratorio; detener con `diagnose debug disable`, `diagnose debug flow trace stop` y `diagnose debug reset`.

#### `diagnose debug flow filter proto 6`

```text
diagnose debug flow filter proto 6
```

- **Sirve para:** Limitar el debug flow IPv4 al tráfico TCP (protocolo IP número 6).
- **Parámetros:** `flow filter`: filtros de flujo IPv4; `proto 6`: protocolo TCP. Configurar filtro de host y límite de trazas antes de activar debug.
- **Ejemplo de uso:** Diagnosticar bloqueos de conexiones TCP sin incluir UDP ni ICMP en la salida.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> No probado en laboratorio. Antes de iniciar, limitar IP/protocolo/trazas; al finalizar: `diagnose debug disable`, `diagnose debug flow trace stop` y `diagnose debug reset`.

#### `diagnose debug flow filter dport 443`

```text
diagnose debug flow filter dport 443
```

- **Sirve para:** Filtrar el debug flow IPv4 por puerto de destino 443; combinar con `proto 6` para HTTPS por TCP.
- **Parámetros:** `dport 443`: puerto destino 443; por sí solo no limita a TCP. Complementar con filtros de origen y destino.
- **Ejemplo de uso:** Seguir una conexión HTTPS/TCP fallida hacia un servidor del laboratorio sin recopilar otros puertos.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> No probado en laboratorio. Antes de iniciar, limitar IP/protocolo/trazas; al finalizar: `diagnose debug disable`, `diagnose debug flow trace stop` y `diagnose debug reset`.

#### `diagnose debug flow filter sport 12345`

```text
diagnose debug flow filter sport 12345
```

- **Sirve para:** Limitar la traza de flujo a paquetes con el puerto de origen de ejemplo 12345.
- **Parámetros:** `sport 12345`: puerto origen de transporte; sustituir por el puerto real del cliente; combinar con filtros IP/protocolo.
- **Ejemplo de uso:** Seguir una sesión con puerto efímero conocido mientras se revisa la selección de políticas.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> No probado en laboratorio. Antes de iniciar, limitar IP/protocolo/trazas; al finalizar: `diagnose debug disable`, `diagnose debug flow trace stop` y `diagnose debug reset`.

#### `diagnose debug flow filter vd -1`

```text
diagnose debug flow filter vd -1
```

- **Sirve para:** Configurar el filtro de VDOM del debug flow IPv4 para incluir todos los VDOM, cuando sea compatible.
- **Parámetros:** `vd -1`: incluye todos los dominios virtuales; `-1` amplía el alcance. Combinar con filtros IP/puerto y límite de trazas.
- **Ejemplo de uso:** Comparar decisiones de tráfico entre VDOM durante un diagnóstico controlado de enrutamiento inter-VDOM.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> No probado en laboratorio. Usar únicamente durante diagnóstico autorizado, limitar la captura y detener al terminar con `diagnose debug disable`, `diagnose debug flow trace stop`, `diagnose debug reset`.

#### `diagnose debug flow filter6 addr 2001:db8::10`

```text
diagnose debug flow filter6 addr 2001:db8::10
```

- **Sirve para:** Restringir el debug flow IPv6 a una dirección de host IPv6 del rango de documentación.
- **Parámetros:** `filter6`: filtros de flujo IPv6; `addr`: dirección IPv6 del host; `2001:db8::10`: reemplazar por destino autorizado.
- **Ejemplo de uso:** Diagnosticar discrepancias en políticas o rutas IPv6 sin recopilar todos los flujos IPv6.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/54688/debugging-the-packet-flow

> No probado en laboratorio. Usar únicamente durante diagnóstico autorizado, limitar la captura y detener al terminar con `diagnose debug disable`, `diagnose debug flow trace stop`, `diagnose debug reset`.

#### `diagnose debug application ike -1`

```text
diagnose debug application ike -1
```

- **Sirve para:** Configurar diagnóstico detallado del proceso IKE para investigar negociaciones de VPN IPsec.
- **Parámetros:** `application ike`: proceso IKE; `-1`: nivel detallado. Requiere `diagnose debug enable` para mostrar salida; usar filtros IKE cuando existan.
- **Ejemplo de uso:** Analizar fallas de negociación Fase 1/Fase 2 de una VPN durante una ventana de mantenimiento.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.0.0/secgw-for-mobile-networks-deployment/945456

> No probado en laboratorio. Usar únicamente durante diagnóstico autorizado, limitar la captura y detener al terminar con `diagnose debug disable`, `diagnose debug reset`.

#### `diagnose debug application dnsproxy -1`

```text
diagnose debug application dnsproxy -1
```

- **Sirve para:** Configurar debug detallado del proceso DNS proxy para investigar fallas de resolución o filtrado DNS en FortiGate.
- **Parámetros:** `application dnsproxy`: servicio DNS proxy; `-1`: nivel detallado; además se requiere `diagnose debug enable` para mostrar registros.
- **Ejemplo de uso:** Analizar fallas de DNS Filter o del proxy DNS durante una prueba breve de un cliente autorizado.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/150448/troubleshooting-for-dns-filter

> No probado en laboratorio. Activar solo durante un diagnóstico autorizado con `diagnose debug enable`; detener luego con `diagnose debug disable` y `diagnose debug reset`. Revisar y proteger la salida por posibles datos sensibles.

#### `diagnose debug application fnbamd -1`

```text
diagnose debug application fnbamd -1
```

- **Sirve para:** Configurar debug detallado del demonio de autenticación remota del FortiGate.
- **Parámetros:** `application fnbamd`: proceso de autenticación remota; `-1`: nivel detallado; salida tras `diagnose debug enable`.
- **Ejemplo de uso:** Investigar una falla RADIUS/LDAP en pruebas autorizadas de VPN o portal cautivo; los logs pueden contener identificadores sensibles.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/latest/administration-guide/502390/debug-commands

> No probado en laboratorio. Activar solo durante un diagnóstico autorizado con `diagnose debug enable`; detener luego con `diagnose debug disable` y `diagnose debug reset`. Revisar y proteger la salida por posibles datos sensibles.

#### `diagnose debug application update -1`

```text
diagnose debug application update -1
```

- **Sirve para:** Configurar registros detallados del proceso de actualización FortiGuard durante problemas de conectividad.
- **Parámetros:** `application update`: servicio de actualizaciones FortiGuard; `-1`: nivel detallado; requiere `diagnose debug enable` para emitir salida.
- **Ejemplo de uso:** Investigar por qué un FortiGate de laboratorio no descarga actualizaciones AV/IPS/FortiGuard, limitando la salida y protegiendo logs.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966/cli-troubleshooting-cheat-sheet

> No probado en laboratorio. Activar solo durante un diagnóstico autorizado con `diagnose debug enable`; detener luego con `diagnose debug disable` y `diagnose debug reset`. Revisar y proteger la salida por posibles datos sensibles.

#### `diagnose debug application miglogd 0x1000`

```text
diagnose debug application miglogd 0x1000
```

- **Sirve para:** Configurar un nivel de diagnóstico específico del demonio de logs para inspeccionar filtros de búsqueda, cuando sea compatible.
- **Parámetros:** `application miglogd`: proceso de logging; `0x1000`: máscara documentada para filtros de búsqueda; requiere habilitar la salida debug.
- **Ejemplo de uso:** Investigar filtros de búsqueda durante el diagnóstico de registros/FortiAnalyzer sin activar debug general sin restricciones.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.1/administration-guide/668197

> No probado en laboratorio. Activar solo durante un diagnóstico autorizado con `diagnose debug enable`; detener luego con `diagnose debug disable` y `diagnose debug reset`. Revisar y proteger la salida por posibles datos sensibles.

---

## 9. Verificaciones operativas extendidas

### 🧭 Verificaciones operativas — ampliación · Fortinet FortiOS


**Compatibilidad:** FortiOS 7.x. Los comandos no se han ejecutado en equipos; confirma la sintaxis con `?` y la documentación de tu versión.

#### Estado SLA SD-WAN

```text
diagnose sys sdwan health-check | grep -i state
```

- **Sirve para:** Revisa latencia, pérdida y jitter de cada chequeo SD-WAN.
- **Parámetros / flags:** health-check: sondas SD-WAN; nombre opcional según versión.
- **Caso real:** Investigar si un ISP incumple el SLA.
- **Filtro / comprobación:** `diagnose sys sdwan health-check | grep -i state`

#### Rutas por políticas en forwarding

```text
diagnose firewall proute list | grep 198.51.100
```

- **Sirve para:** Muestra rutas por política y decisiones SD-WAN en el plano de datos.
- **Parámetros / flags:** proute: routing por políticas; list: entradas y contadores.
- **Caso real:** Verificar interfaz de salida seleccionada para un destino.
- **Filtro / comprobación:** `diagnose firewall proute list | grep 198.51.100`

#### Procesos y consumo de CPU

```text
diagnose sys top 1 10
```

- **Sirve para:** Observa los procesos de mayor consumo durante una prueba corta.
- **Parámetros / flags:** 1: refresco en segundos; 10: cantidad de procesos; q: salir.
- **Caso real:** Diagnosticar picos de CPU sin capturar tráfico.
- **Filtro / comprobación:** `Interactive: press q to quit (no pipe).`

#### Estado de vecinos OSPF

```text
get router info ospf neighbor | grep 192.0.2
```

- **Sirve para:** Lista vecinos OSPF y estado de adyacencia.
- **Parámetros / flags:** ospf neighbor: vista de vecinos; requiere OSPF configurado.
- **Caso real:** Detectar vecino que no alcanza Full.
- **Filtro / comprobación:** `get router info ospf neighbor | grep 192.0.2`

#### Estado de link-monitor

```text
diagnose sys link-monitor status | grep -i status
```

- **Sirve para:** Consulta estado de sondas link-monitor y failover.
- **Parámetros / flags:** status: estado de monitores configurados.
- **Caso real:** Identificar sonda WAN fallida antes de tocar rutas.
- **Filtro / comprobación:** `diagnose sys link-monitor status | grep -i status`

> ⚠️ Comandos de diagnóstico sobre funciones opcionales no devuelven información cuando esas funciones no están configuradas. Detén los monitores interactivos al terminar.

**Referencia**: [Fortinet FortiOS](https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/818746/sd-wan-related-diagnose-commands)

#### Estadísticas de sesiones

```text
diagnose sys session stat
```

- **Propósito:** Inspeccionar utilización de la tabla de sesiones y contadores de creación y expiración.
- **Parámetros / flags:** stat: contadores agregados, sin listar cada flujo.
- **Uso operativo:** Diagnosticar crecimiento repentino de sesiones.
- **Referencia:** https://docs.fortinet.com/

#### Resumen de túneles IPsec

```text
get vpn ipsec tunnel summary
```

- **Propósito:** Consultar túneles IPsec establecidos y sus contadores.
- **Parámetros / flags:** summary: estado resumido; requiere IPsec configurado.
- **Uso operativo:** Verificar la VPN antes de habilitar depuración IKE.

#### Estado de rendimiento del sistema

```text
get system performance status
```

- **Propósito:** Consultar CPU, memoria, sesiones y tiempo de actividad.
- **Parámetros / flags:** performance status: métricas generales; los campos dependen de la versión.
- **Uso operativo:** Revisar saturación de recursos antes de activar depuración.
- **Validación:** Pendiente de prueba en laboratorio; verificar versión y permisos.

#### Estado del clúster HA

```text
get system ha status
```

- **Propósito:** Revisar modo HA, miembros del clúster y estado de conmutación.
- **Parámetros / flags:** ha status: resumen de alta disponibilidad; requiere HA configurado.
- **Uso operativo:** Confirmar la unidad primaria y la sincronización al analizar failover.
- **Validación:** Pendiente de laboratorio; confirmar versión y contexto CLI.

#### `diagnose sys top-summary`

```text
diagnose sys top-summary
```

- **Sirve para:** Mostrar resumen de consumo de recursos por procesos cuando esté disponible.
- **Parámetros:** `top-summary`: resumen de procesos y recursos; disponibilidad depende de versión.
- **Ejemplo de uso:** Detectar consumo alto de CPU antes de diagnósticos intensivos.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

> Pendiente de validación en laboratorio; confirma versión.

#### `diagnose autoupdate versions`

```text
diagnose autoupdate versions
```

- **Sirve para:** Mostrar versiones instaladas de firmas y componentes FortiGuard.
- **Parámetros:** `autoupdate versions`: lista versiones de paquetes; solo consulta.
- **Ejemplo de uso:** Confirmar paquetes IPS/AV instalados tras actualizar.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

> Pendiente de validación en laboratorio; confirma versión.

#### `diagnose sys vd list`

```text
diagnose sys vd list
```

- **Sirve para:** Mostrar identificadores de VDOM y estadísticas operativas relacionadas.
- **Parámetros:** `sys vd list`: muestra metadatos y estado de VDOM.
- **Ejemplo de uso:** Confirmar mapeo de VDOM antes de diagnóstico.
- **Referencia oficial:** https://docs.fortinet.com/document/fortigate/7.4.0/cli-troubleshooting-cheat-sheet/420966

> Pendiente de validación en laboratorio; confirma disponibilidad por versión.

---

## 10. Consultas específicas

### Búsquedas de operación — Fortinet FortiOS


> Los ejemplos son orientativos: valida el modelo, release y ayuda de CLI antes de usarlos.

#### Decisiones SD-WAN

```text
diagnose sys sdwan service | grep -i member
```

- **Sirve para:** Decisiones SD-WAN.
- **Opciones y filtros:** service: estado y selección
- **Caso práctico:** Consultar solo los datos relevantes de este equipo para investigar una falla sin recorrer toda la salida.

#### Sesiones por IP origen

```text
diagnose sys session list | grep 192.0.2.10
```

- **Sirve para:** Sesiones por IP origen.
- **Opciones y filtros:** list: sesiones activas
- **Caso práctico:** Consultar solo los datos relevantes de este equipo para investigar una falla sin recorrer toda la salida.

#### Resumen de vecinos BGP

```text
get router info bgp summary | grep 192.0.2
```

- **Sirve para:** Resumen de vecinos BGP.
- **Opciones y filtros:** summary: vecinos resumidos
- **Caso práctico:** Consultar solo los datos relevantes de este equipo para investigar una falla sin recorrer toda la salida.

#### Contadores físicos de NIC

```text
diagnose hardware deviceinfo nic port1 | grep -i error
```

- **Sirve para:** Contadores físicos de NIC.
- **Opciones y filtros:** nic port1: interfaz
- **Caso práctico:** Consultar solo los datos relevantes de este equipo para investigar una falla sin recorrer toda la salida.

#### ARP de un host

Consulta el comando `get system arp | grep 192.0.2.10` en la [guía de consultas](01-show.es.md).

---

## 11. Recetas de configuración paso a paso

### 🧪 Recetas de configuración FortiOS — paso a paso


**Alcance del laboratorio:** FortiOS 7.x, un VDOM. Los ejemplos usan IP privadas o reservadas para documentación; reemplaza nombres, interfaces, gateways y secretos por los de tu entorno. La configuración tiene efectos inmediatos. Respalda y verifica sintaxis antes de producción.

#### 1. Crear el objeto IPv4 local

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

#### 2. Crear el objeto IPv4 remoto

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

#### 3. Crear un grupo con objetos existentes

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


#### 4. Crear una política de LAN a WAN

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

#### 5. Crear un IP pool NAT tipo overload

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

#### 6. Aplicar el IP pool NAT en una política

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

#### 7. Agregar una ruta estática con edit 0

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

#### 8. Configurar fase 1 de VPN IPsec route-based (IKEv2)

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

#### 9. Configurar fase 2 IPsec con selectores de subred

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

#### 10. Agregar ruta estática por la interfaz virtual IPsec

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

#### 11. Permitir tráfico LAN a VPN sin NAT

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

#### 12. Permitir sesiones VPN a LAN sin NAT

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

#### 13. Validar objetos, ruta, políticas y túnel IPsec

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

#### 🔐 Configuración completa de VPN sitio a sitio (ambos extremos)

Para un **procedimiento numerado completo en dos FortiGate**, consulta la [guía IPsec site-to-site en español](13-ipsec-site-to-site.es.md) o [inglés](13-ipsec-site-to-site.md). Esta página reúne recetas de configuración breves; la guía independiente incluye ambos extremos y verificaciones.

---

## 12. VPN IPsec sitio a sitio completa: dos FortiGate

### 🔐 VPN IPsec sitio a sitio — dos FortiGate, guía CLI completa


**Topología:** sede principal WAN `port1` = 198.51.100.10; LAN `port2` = 10.10.10.0/24. Sucursal WAN `port1` = 203.0.113.20; LAN `port2` = 10.20.20.0/24. IPsec route-based IKEv2, autenticación PSK, VDOM único, NAT por política (SNAT central deshabilitado). Las IP WAN son **reservadas para documentación y no enrutan en Internet**. Reemplazar por IP reales alcanzables. Cada equipo requiere WAN/LAN y ruta predeterminada operativas, accesibilidad UDP 500/4500 y ESP, y redes sin solapamiento. No ejecutar en producción sin adaptar.

**Orden:** requisitos → objetos de ambos sitios → IKE/ESP/ruta/políticas sede → IKE/ESP/ruta/políticas sucursal → verificaciones. Usar la misma PSK fuerte, privada y almacenada con seguridad, nunca el texto del ejemplo.

#### Paso 1 — Revisar requisitos previos en ambos FortiGate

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

#### Paso 2 — Crear objetos de red local y remota en sede principal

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

#### Paso 3 — Crear objetos locales y remotos en sucursal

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


#### Paso 4 — Configurar fase 1 IKEv2 en sede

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

#### Paso 5 — Configurar fase 2 IPsec en sede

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

#### Paso 6 — Instalar ruta estática hacia sucursal en sede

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

#### Paso 7 — Crear política LAN a IPsec en sede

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

#### Paso 8 — Crear política IPsec a LAN en sede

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

#### Paso 9 — Configurar fase 1 IKEv2 en sucursal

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

#### Paso 10 — Configurar fase 2 IPsec en sucursal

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

#### Paso 11 — Instalar ruta sucursal hacia LAN de sede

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

#### Paso 12 — Crear política LAN a IPsec en sucursal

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

#### Paso 13 — Crear política IPsec a LAN en sucursal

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

#### Paso 14 — Validar túnel S2S y diagnosticar problemas comunes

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

---

## Comandos adicionales

[10 comandos adicionales](11-additional-commands/README.es.md)
