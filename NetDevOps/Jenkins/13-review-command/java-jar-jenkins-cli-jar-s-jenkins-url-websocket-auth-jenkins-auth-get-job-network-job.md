---
tags: [cli, jenkins]
validation: not-lab-verified
---

# java -jar jenkins-cli.jar -s "$JENKINS_URL" -webSocket -auth @jenkins-auth get-job network-job

[English](java-jar-jenkins-cli-jar-s-jenkins-url-websocket-auth-jenkins-auth-get-job-network-job.md) · [Español](java-jar-jenkins-cli-jar-s-jenkins-url-websocket-auth-jenkins-auth-get-job-network-job.es.md) · [Index](../README.md)

**Platform:** Jenkins CLI / Jenkins LTS; verify the exact syntax and release before production use.

## Command

```bash
java -jar jenkins-cli.jar -s "$JENKINS_URL" -webSocket -auth @jenkins-auth get-job network-job
```

- **Purpose:** Print the XML configuration of a permitted Jenkins job.
- **Arguments:** Replace placeholders, addresses, job names and paths with values from the target environment.
- **Use case:** Use during controlled troubleshooting, inventory or pre/post-change validation.
- **Example:** Run the command against the lab target and compare the output with the expected interface, state or resource.
- **Official reference:** https://www.jenkins.io/doc/book/managing/cli/

> Not lab-verified; confirm permissions and version-specific behavior.
