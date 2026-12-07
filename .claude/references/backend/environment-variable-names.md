# Backend Environment Variable Names

This file lists configuration names only. It must not contain real credentials,
tokens, passwords, or environment-specific secret values.

## Required Secrets

| Variable | Used for |
|---|---|
| `JWT_SECRET` | JWT signing material shared by both backend services. |
| `DB_PASSWORD` | MySQL password used by both backend services. |

## Database And JPA

| Variable | Purpose | Typical non-secret default |
|---|---|---|
| `DB_URL` | JDBC connection URL. | Local MySQL database URL. |
| `DB_USERNAME` | MySQL username. | `root` for local development only. |
| `JPA_DDL_AUTO` | Hibernate schema behavior. | `validate` in every environment; the schema is created by Flyway migrations (`manage-revenue-ticket`). |

## JWT

| Variable | Purpose | Typical non-secret default |
|---|---|---|
| `JWT_EXPIRATION_MS` | Access-token lifetime in milliseconds. | `86400000` |

## Mail

| Variable | Purpose |
|---|---|
| `MAIL_USERNAME` | SMTP account name. |
| `MAIL_PASSWORD` | SMTP credential. |

## MinIO

| Variable | Purpose | Typical non-secret default |
|---|---|---|
| `MINIO_URL` | MinIO service URL. | Local MinIO URL. |
| `MINIO_ACCESS_KEY` | MinIO app access credential — in `ticket-system/.env`. `booking-service` overrides it to empty in `Infrastructure/app/docker-compose.yml` (6.1, B38 c), so only `manage-revenue-ticket` and `minio-init` (creates the app user) get the real value. | None. |
| `MINIO_SECRET_KEY` | MinIO app secret credential, ≥ 8 chars — in `ticket-system/.env`; overridden to empty for `booking-service`. | None. |
| `MINIO_BUCKET` | Avatar/object bucket name — in `ticket-system/.env`. | `user-avatars` |
| `MINIO_ROOT_USER` | MinIO admin user — **only in `ticket-system/.env.minio`**, read by `Infrastructure/minio/` only, never by the app (4.1a). | None (required by the MinIO compose). |
| `MINIO_ROOT_PASSWORD` | MinIO admin password, ≥ 8 chars — **only in `ticket-system/.env.minio`**. | None (required by the MinIO compose). |
| `MINIO_IMAGE` / `MINIO_MC_IMAGE` | Image override for `Infrastructure/minio/`; prod pins a digest (`pgsty/minio@sha256:…`). Not secret. | `pgsty/minio:RELEASE…` / `pgsty/mc:RELEASE…` tags in the compose file. |

## Production Compose (not secrets)

Read only for `${...}` interpolation in `Infrastructure/docker-compose.prod.yml` (passed with `--env-file`), not by the app.

| Variable | Purpose | Typical non-secret default |
|---|---|---|
| `GITHUB_REPOSITORY_OWNER` | GHCR owner in the app image name; must be lowercase. Required in prod (`app/docker-compose.prod.yml`). | Dev compose: `changeme`. |
| `IMAGE_TAG` | App image tag to deploy (CI sets the commit SHA from task 6.3/6.5). | `latest` |

`DB_PASSWORD` is also the MySQL root password in prod (`mysql/docker-compose.prod.yml`).

## Claude Boundary

Claude must not read dotenv files or receive these secret variables in its
subprocess environment — `.claude/hooks/claude_hook.py` blocks `.env` reads,
environment dumps, and direct references to these variable names in Bash
commands (see `dotenv_file_access`, `environment_dump`, and
`sensitive_environment_reference` in that hook). Start services that require
secrets from a separate developer terminal and share only redacted logs with
Claude for diagnosis.

For local dotenv files, restrict OS permissions to the owning user:

```bash
chmod 600 path/to/.env
```

File permissions reduce exposure to other OS users, but they do not replace the
Claude Code permission profile because Claude normally runs as the same user.
