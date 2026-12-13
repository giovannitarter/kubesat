# Sentieri image builder

Argo Events receives signed GitHub push webhooks and starts an Argo Workflow that builds the two application images and pushes them to Zot.

The GitHub webhook remains configured as:

```text
https://hooklet.ksat.pupillo.org/webhook
```

Configure it for `push` events with content type `application/json` and the decrypted value of `GITHUB_WEBHOOK_SECRET` from `github-webhook.secret.yaml`. The webhook is managed manually; the EventSource intentionally has no GitHub API token.

Only pushes to `giovannitarter/sat_sentieri` on `main` are accepted by the Sensor. The workflow checks out the exact commit from the webhook before building:

- `zot.ksat.pupillo.org/apps/sentieri-webapp:latest`
- `zot.ksat.pupillo.org/apps/aggiorna-sentieri:latest`
