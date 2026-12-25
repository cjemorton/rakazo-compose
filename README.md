# rakazo-compose

Docker Compose definition for the self-hosted Rakazo stack, deployed via Coolify
on `v41668` and published at https://rakazo.mrnet.work.

Trimmed from upstream `elie222/rakazo` `infra/compose/docker-compose.images.yml`:

- Core services only: `postgres`, `data-init`, `migrate`, `api`, `worker`, `web`, `supervisor`
- Optional profiles removed (`tailscale-ingress`, `tailscale`, `updater`)
- Single published port: web on `127.0.0.1:5173`
- App image pinned to `v0.42.0`

Secrets live in Coolify's environment variables, never in this repository.
