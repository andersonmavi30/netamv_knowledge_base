---
tags: [cli, jenkins]
validacion: pendiente-de-laboratorio
---

# java -jar jenkins-cli.jar -s "$JENKINS_URL" -webSocket -auth @jenkins-auth list-jobs

[English](java-jar-jenkins-cli-jar-s-jenkins-url-websocket-auth-jenkins-auth-list-jobs.md) · [Español](java-jar-jenkins-cli-jar-s-jenkins-url-websocket-auth-jenkins-auth-list-jobs.es.md) · [Índice](../README.es.md)

**Plataforma:** Jenkins CLI / Jenkins LTS; verifica la sintaxis y la versión antes de usarlo en producción.

## Comando

```bash
java -jar jenkins-cli.jar -s "$JENKINS_URL" -webSocket -auth @jenkins-auth list-jobs
```

- **Sirve para:** Listarar jobs visible to the authenticated Jenkins CLI user.
- **Parámetros:** Reemplaza marcadores, direcciones y rutas con valores del entorno objetivo.
- **Ejemplo de uso:** Úsalo durante diagnóstico controlado, inventario o validación antes/después de cambios.
- **Referencia oficial:** https://www.jenkins.io/doc/book/managing/cli/

> Pendiente de validación en laboratorio; confirma permisos y comportamiento según la versión.
