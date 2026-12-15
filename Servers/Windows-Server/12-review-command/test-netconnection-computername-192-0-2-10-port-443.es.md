---
tags: [cli, windows-server]
validacion: pendiente-de-laboratorio
---

# Test-NetConnection -ComputerName 192.0.2.10 -Port 443

[English](test-netconnection-computername-192-0-2-10-port-443.md) · [Español](test-netconnection-computername-192-0-2-10-port-443.es.md) · [Índice](../README.es.md)

**Plataforma:** Windows Server PowerShell; verifica la sintaxis y la versión antes de usarlo en producción.

## Comando

```powershell
Test-NetConnection -ComputerName 192.0.2.10 -Port 443
```

- **Sirve para:** Probar TCP reachability to a destination port.
- **Parámetros:** Reemplaza marcadores, direcciones y rutas con valores del entorno objetivo.
- **Ejemplo de uso:** Úsalo durante diagnóstico controlado, inventario o validación antes/después de cambios.
- **Referencia oficial:** https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection

> Pendiente de validación en laboratorio; confirma permisos y comportamiento según la versión.
