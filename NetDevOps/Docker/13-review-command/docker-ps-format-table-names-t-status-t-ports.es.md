---
tags: [cli, docker]
validacion: pendiente-de-laboratorio
---

# docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

[English](docker-ps-format-table-names-t-status-t-ports.md) · [Español](docker-ps-format-table-names-t-status-t-ports.es.md) · [Índice](../README.es.md)

**Plataforma:** Docker Engine; verifica la sintaxis y la versión antes de usarlo en producción.

## Comando

```bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

- **Sirve para:** Display running containers in a compact operational table..
- **Parámetros:** Reemplaza marcadores, direcciones, nombres de jobs y rutas con valores del entorno objetivo.
- **Ejemplo de uso:** Ejecuta el comando en el laboratorio y compara la salida con la interfaz, estado o recurso esperado.
- **Referencia oficial:** https://docs.docker.com/reference/cli/docker/container/ls/

> Pendiente de validación en laboratorio; confirma permisos y comportamiento según la versión.
