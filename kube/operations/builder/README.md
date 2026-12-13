# Sentieri image builder

The `build-sentieri-images` Argo WorkflowTemplate checks out the GitHub commit supplied by Argo Events, builds both images in parallel with rootless BuildKit, and pushes them to Zot:

- `zot.ksat.pupillo.org/apps/sentieri-webapp:latest`
- `zot.ksat.pupillo.org/apps/aggiorna-sentieri:latest`

Git access uses the existing SOPS-encrypted `sentieri-ssh` Secret.

On cluster bootstrap, Flux creates the `sentieri-images-bootstrap` Workflow. It
builds the current `main` branch once and remains in the `Succeeded` state so
Flux does not continuously recreate it. Later pushes to `main` create temporary
workflows through Argo Events; those workflows are deleted after 24 hours.

Deleting the completed bootstrap Workflow causes Flux to recreate it and run the
bootstrap build again.
