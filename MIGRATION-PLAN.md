# Docker Compose GitOps Migration Plan

Reusable plan for moving manually managed Compose applications to GitHub and Doco-CD on one VPS. Repeat this procedure per server; keep one Doco-CD controller and one controller repository per VPS.

## Repository model

- Use one repository per deployable application.
- Prefix repositories with `app-`; reserve `tofu-` for OpenTofu repositories.
- Add GitHub Topics such as `app` and an optional service category.
- Keep application source, Compose files, deployment config, and non-secret examples in the app repository.
- Keep runtime data, certificates, database files, and real secret files on the VPS.
- Prefer named Docker volumes for writable application state. Treat repository-relative writable bind mounts as migration hazards because Doco-CD may deploy each revision from a different managed clone or artifact directory.
- Current conversion policy: Authentik uses `data`, `certs`, and `custom_templates` volumes; nginx-proxy uses shared `conf`, `vhost`, `html`, `certs`, `htpasswd`, and `acme` volumes; Plik, PrivateBin, and music-together use a `data` volume.
- Use forks when the deployment starts from an upstream repository. Keep `origin` pointed at the organization fork and `upstream` pointed at the original project.
- Do not use submodules initially. Doco-CD can deploy each app repository independently; this keeps ownership, rollback, and upstream synchronization clear.

## Secret files

Use `secrets.env` as the VPS-only file name. It is not a Doco-CD-only convention: it is an ordinary dotenv file used by the Doco-CD container and, when needed, by Compose.

- Store `/opt/doco-cd/secrets.env` only on the VPS; set mode `600`.
- Put `GIT_ACCESS_TOKEN`, `WEBHOOK_SECRET`, and app variables there.
- Load the file with the controller's service-level `env_file` so every variable is injected without maintaining a duplicate list in `compose.yml`.
- Set `PASS_ENV=true` on Doco-CD so app Compose interpolation receives those variables.
- `PASS_ENV` is global: every deployment can see every variable in the controller environment. Use app-prefixed names such as `UMAMI_APP_SECRET` and `MONITORING_UMAMI_DB_PASSWORD`; prefixes prevent collisions, not visibility.
- Commit `secrets.env.example` with variable names and safe defaults only.
- Do not commit real `.env`, `secrets.env`, certificates, database files, or backups.
- If an app uses a service-level Compose `env_file`, handle it explicitly. Doco-CD's `PASS_ENV` supplies interpolation variables; it does not create a missing file inside the cloned repository. Either remove that `env_file` in favor of explicit environment entries, or copy the required secret file into the managed clone during cutover and document that exception.
- Keep nonsecret values in tracked Compose files or `.doco-cd.yml` `environment`; do not put values such as `VIRTUAL_HOST` or `LETSENCRYPT_HOST` in `secrets.env`.

## Repository preparation

1. Decide whether the app is production and record its current Compose project name.
2. Identify every named volume, bind mount, external network, host port, image, and service-level `env_file`. Mark each bind mount as read-only configuration, intentional absolute host storage, or writable repository-relative state.
3. Add `.gitignore` before the first commit.
4. Add `.doco-cd.yml` with the existing project name, working directory, and Compose files.
5. Add `secrets.env.example` without real values.
6. Run `docker compose config` with temporary placeholder variables; never use production secrets for validation.
7. Commit and push. Confirm `git ls-files` contains no real secret or runtime file.

## Doco-CD controller

The controller repository contains Doco-CD's Compose file, webhook gateway, poll configuration, examples, and operational documentation. The VPS-only `secrets.env` is ignored.

- Mount the Docker socket directly initially, or use a socket proxy with only the endpoints required for Compose deployment.
- Manage the controller manually from a stable VPS checkout. Keep `SELF_UPDATE_ENABLED=false`, exclude its repository from `poll-config.yml`, and disable any GitHub webhook for that repository.
- Use a pinned Doco-CD image version; review and upgrade it deliberately. Other application repositories remain automatically deployed.
- The controller's service-level `env_file` loads `/opt/doco-cd/secrets.env` directly, so manual controller commands do not need a CLI `--env-file` option. `PASS_ENV` supplies those variables to application deployments. The app-specific variables therefore do not need duplicate entries in this repository's `compose.yml`.
- `GIT_AUTH_DOMAINS` scopes the global GitHub App credentials and Git access token to `github.com`, matching the repositories in `poll-config.yml`. Update the allowlist if deployments need authenticated access to other Git hosts; do not add hosts that should not receive these credentials.
- Doco-CD 0.137.0 uses `API_KEYS` instead of `API_SECRET`. To keep REST API access during the upgrade, replace `API_SECRET` in the VPS secret file with a single-line YAML/JSON list such as `API_KEYS='[{"key":"<existing-api-secret>","role":"full"}]'`, substituting the existing key securely. Use a valid JSON string if the key contains special characters. An empty `API_KEYS` disables the REST API. Remove `API_SECRET` and `API_SECRET_FILE` from the container environment even if empty; they prevent startup. Recreate the container with `docker compose up -d` after changing environment variables.
- Keep the controller data in the explicit named volume `doco-cd_data`. The GitHub App key is an intentional absolute host bind mount at `/opt/doco-cd/doco-cd.private-key.pem`, outside the Git clone.
- This single-VPS setup mounts `/var/run/docker.sock` directly into Doco-CD for simplicity. This grants Doco-CD full Docker control; use a socket proxy or separate host if stronger isolation becomes necessary.
- Configure `POLL_CONFIG_FILE` with every app repository and `interval: 300` or longer as fallback.
- Start with `interval: 0` for an app until its first cutover is complete.
- Use GitHub webhooks as the primary trigger and keep polling enabled as a fallback. The `webhook-gateway` owns the reverse-proxy host and forwards only GitHub `push` events with a changed, non-deleted `refs/heads/main` revision to Doco-CD. Other event types and branches are acknowledged without a deployment. Configure repository webhooks for push events only; the gateway also protects against unwanted create events.
- Webhook URL: `https://<controller-host>/v1/webhook`; use HTTPS and a shared `WEBHOOK_SECRET`. The gateway preserves the original body and signature; Doco-CD still verifies the signature. Keep the secret set, and do not expose Doco-CD directly through another route. The gateway rejects non-canonical URL paths and payloads over 10 MiB.
- Poll references select the polled branch; they do not restrict webhook branches. Deployment configs can override the source reference, so do not set a non-main `reference` in app `.doco-cd.yml` files. Manual API operations and Docker-network access are not filtered by this webhook policy.
- Configure only one webhook delivery source per app. The gateway does not deduplicate separate deliveries of the same push; Doco-CD performs change detection, but concurrent jobs and retries may still occur. Investigate duplicate job IDs in Doco-CD logs and GitHub App and repository webhook delivery history.
- Create a read-only GitHub token scoped to the repositories deployed by this VPS.
- Never expose Docker or SSH credentials to GitHub. GitHub only sends the signed webhook request.

### Manual controller updates

For the initial transition, disable the controller repository's webhook and stop `doco-cd` before publishing these changes, so the existing controller cannot deploy them itself. Check for an in-progress deployment first. Stopping the controller does not stop the applications it manages.

Confirm the running container's Compose project is `doco-cd` with `docker inspect --format '{{ index .Config.Labels "com.docker.compose.project" }}' doco-cd`. From a stable VPS checkout, not a Doco-CD artifact directory, pull the reviewed changes and run:

```sh
git pull --ff-only
docker compose --project-name doco-cd config --quiet
docker compose --project-name doco-cd pull
docker compose --project-name doco-cd up -d
docker compose --project-name doco-cd ps
docker logs --tail 100 doco-cd
```

Verify the controller and gateway are running, the poll-config and gateway script bind mounts point to the stable checkout, and another app still polls. Check the proxy routes the controller host to `webhook-gateway`, not directly to `doco-cd`. Send a signed test push to a non-main branch and confirm no Doco-CD job is created, then verify a main push deploys and polling still works. For future updates, review the image and configuration changes, then repeat these commands. Do not remove the data volume or use `docker compose down -v`.

## Per-app cutover

Perform one app at a time during a maintenance window.

1. Record the current state:
   - `docker compose ps`
   - `docker volume ls`
   - `docker image ls`
   - rendered Compose config with secrets redacted
   - application health and a data-level smoke test
2. Back up databases and bind-mounted data before changing anything.
3. Confirm the repository contains the exact Compose files currently in use.
4. Add the app repository to the controller poll file with `interval: 0`.
5. Enable its webhook only after the controller endpoint is reachable.
6. Trigger an initial clone/deployment. Do not delete the old app directory or volumes.
7. Stop the old Compose project with `docker compose down`; never use `down -v`.
8. Locate the Doco-CD managed clone. Copy only required read-only/configuration files into it. Do not copy persistent data into the clone when the Compose file uses named volumes.
9. Create or identify the named volumes and migrate old bind-mounted data into them before starting the new project:
   - `docker volume create <project>_<volume>`
   - `docker run --rm -v <project>_<volume>:/target -v /old/path:/source:ro alpine sh -c 'cp -a /source/. /target/'`
   - preserve ownership, permissions, symlinks, and database consistency
10. Re-run the deployment. Keep the exact Compose project `name` so existing named volumes and networks are reused.
11. Verify container names, mounts, volumes, networks, ports, health checks, logs, and application data.
11. Test restart behavior and one restore/read operation where practical.
12. Keep the old directory and backup untouched until the observation period ends.
13. Set the app poll interval to `300` and verify a test commit through webhook and fallback poll.

## Volume and data rules

- Named volumes are reused only when the Compose project and volume names remain unchanged.
- External volumes and networks must already exist on the VPS; Doco-CD should not recreate them under a new name.
- Relative bind mounts resolve below Doco-CD's managed clone, not the old checkout, and may point at a new revision-specific directory after an update.
- Prefer named volumes for writable state; migrate old bind-mounted data into the named volume before the first production deployment.
- Keep read-only repository configuration as bind mounts when it should change with Git commits.
- The nginx proxy is an explicit exception: its root `html/` and `vhost.d/` directories are Git-versioned bind mounts by request. Because they are writable and live in Doco-CD's managed clone, runtime-generated changes may not survive a new clone/revision; keep authoritative config changes committed and back up these directories before changing the deployment source.
- Keep intentional absolute host paths, such as Nextcloud's data directory or Docker sockets, as bind mounts and document their host-side prerequisites.
- Do not convert read-only repository configuration binds such as `prometheus.yml`, `promtail.yml`, Grafana provisioning, `plikd.cfg`, `conf.php`, or `nginx.tmpl`; those should follow Git revisions.
- Never remove volumes during migration. Image pruning can be disabled during initial cutover.
- For databases, prefer a database-native dump/restore in addition to filesystem backup.
- For host paths such as Nextcloud `NEXTCLOUD_DATADIR`, verify the path is intentionally absolute and exists on the VPS; do not copy it into the Git clone.
- For the Doco-CD controller, preserve `doco-cd_data`; keep `/opt/doco-cd/doco-cd.private-key.pem` readable by the container user and never put it in Git.

## Rollback

1. Disable the app webhook and set its poll interval to `0`.
2. Stop the Doco-CD-managed project without removing volumes.
3. Start the previous Compose project from its preserved directory and original secret file.
4. Verify health and data.
5. Revert the repository commit only after the service is stable.
6. Do not delete the Doco-CD clone or volumes until rollback is no longer needed.

## Nextcloud AIO exception

Nextcloud AIO is not an ordinary Compose application: its mastercontainer manages child containers. Version the exact `manual-install/compose.yaml` and local production override in the organization fork, and set Doco-CD `working_dir: manual-install`. Keep `manual-install/.env` ignored. Test this migration separately after the simpler apps; verify the AIO mastercontainer volume and all child containers before enabling automatic updates.

## Multi-server reuse

For each additional VPS:

1. Create a separate Doco-CD controller deployment and host-only `secrets.env`.
2. Use an explicit server/region suffix in controller hostnames and inventory.
3. Register only that server's app repositories in its poll file.
4. Use distinct Compose project names if two servers could ever share a Docker context.
5. Configure GitHub webhook delivery to the correct server-specific URL.
6. Keep per-server backups, cutover records, rollback windows, and token scopes separate.
7. Reuse this document as the checklist; do not centralize runtime secrets or data in GitHub.
