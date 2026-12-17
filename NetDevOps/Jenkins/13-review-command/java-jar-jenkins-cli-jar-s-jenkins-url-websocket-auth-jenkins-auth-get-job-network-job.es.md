---
tags: [cli, jenkins]
validacion: pendiente-de-laboratorio
---

# java -jar jenkins-cli.jar -s "$JENKINS_URL" -webSocket -auth @jenkins-auth get-job network-job

[English](java-jar-jenkins-cli-jar-s-jenkins-url-websocket-auth-jenkins-auth-get-job-network-job.md) · [Español](java-jar-jenkins-cli-jar-s-jenkins-url-websocket-auth-jenkins-auth-get-job-network-job.es.md) · [Índice](../README.es.md)

**Plataforma:** Jenkins CLI / Jenkins LTS; verifica la sintaxis y la versión antes de usarlo en producción.

## Comando

```bash
java -jar jenkins-cli.jar -s "$JENKINS_URL" -webSocket -auth @jenkins-auth get-job network-job
```

- **Sirve para:** Print the XML configuration of a permitted Jenkins job..
- **Parámetros:** Reemplaza marcadores, direcciones, nombres de jobs y rutas con valores del entorno objetivo.
- **Ejemplo de uso:** Ejecuta el comando en el laboratorio y compara la salida con la interfaz, estado o recurso esperado.
- **Referencia oficial:** https://www.jenkins.io/doc/book/managing/cli/

> Pendiente de validación en laboratorio; confirma permisos y comportamiento según la versión.
