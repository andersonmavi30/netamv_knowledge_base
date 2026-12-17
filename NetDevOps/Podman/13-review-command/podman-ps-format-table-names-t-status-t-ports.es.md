---
tags: [cli, podman]
validacion: pendiente-de-laboratorio
---

# podman ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

[English](podman-ps-format-table-names-t-status-t-ports.md) · [Español](podman-ps-format-table-names-t-status-t-ports.es.md) · [Índice](../README.es.md)

**Plataforma:** Podman; verifica la sintaxis y la versión antes de usarlo en producción.

## Comando

```bash
podman ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

- **Sirve para:** Display running containers and published ports..
- **Parámetros:** Reemplaza marcadores, direcciones, nombres de jobs y rutas con valores del entorno objetivo.
- **Ejemplo de uso:** Ejecuta el comando en el laboratorio y compara la salida con la interfaz, estado o recurso esperado.
- **Referencia oficial:** https://docs.podman.io/en/latest/markdown/podman-ps.1.html

> Pendiente de validación en laboratorio; confirma permisos y comportamiento según la versión.
