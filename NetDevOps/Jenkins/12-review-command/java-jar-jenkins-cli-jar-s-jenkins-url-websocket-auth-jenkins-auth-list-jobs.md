---
tags: [cli, jenkins]
validation: not-lab-verified
---

# java -jar jenkins-cli.jar -s "$JENKINS_URL" -webSocket -auth @jenkins-auth list-jobs

[English](java-jar-jenkins-cli-jar-s-jenkins-url-websocket-auth-jenkins-auth-list-jobs.md) · [Español](java-jar-jenkins-cli-jar-s-jenkins-url-websocket-auth-jenkins-auth-list-jobs.es.md) · [Index](../README.md)

**Platform:** Jenkins CLI / Jenkins LTS; verify the exact syntax and release before production use.

## Command

```bash
java -jar jenkins-cli.jar -s "$JENKINS_URL" -webSocket -auth @jenkins-auth list-jobs
```

- **Purpose:** List jobs visible to the authenticated Jenkins CLI user.
- **Arguments:** Replace placeholders, addresses and paths with values from the target environment.
- **Use case:** Use during controlled troubleshooting, inventory or pre/post-change validation.
- **Official reference:** https://www.jenkins.io/doc/book/managing/cli/

> Not lab-verified; confirm permissions and version-specific behavior.
