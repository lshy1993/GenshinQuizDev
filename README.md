# GenshinQuizDev / MoeLink

This repository coordinates the GenshinQuiz and MoeLink applications and their Docker deployment. The applications live in separate repositories under `repos/`.

本仓库用于统一管理 GenshinQuiz、MoeLink 及其 Docker 部署配置。各应用代码位于 `repos/` 下的独立 Git 仓库。

## Repositories

| Directory | Project |
|---|---|
| `repos/frontend` | GenshinQuiz React/Vite frontend |
| `repos/backend` | GenshinQuiz Go API |
| `repos/MoeLink` | MoeLink Vue/Vite frontend |
| `repos/node-api` | MoeLink Node.js API and maj-server |
| `repos/moelink-gateway` | Reverse proxy, monitoring, dashboard, and release guardian |
| `repos/AlphaSoul_Js` | AlphaSoul Mahjong tool |

`vue-home` and `liantui-hp` are not part of the current Compose project.

## Deployment

The default [docker-compose.yml](./docker-compose.yml) builds and serves both frontends as static assets with Nginx. It starts the database, APIs, gateway, and maj-server as well.

### First-time setup

1. Clone this repository and enter its directory.
2. Run `./setup.sh` to clone/update the application repositories and initialize submodules. The script uses SSH for GitHub access and updates each repository's `main` branch (falling back to `master` if `main` does not exist).
3. If `.env` does not exist, the script copies [.env.example](./.env.example) to `.env`. Edit the generated file before starting services:
   - Replace `JWT_SECRET`, `POSTGRES_PASSWORD`, and `GATEWAY_ADMIN_TOKEN` with private values.
   - `JWT_SECRET` is only used by `auth-service` for OAuth state tokens. Login tokens are signed with an ES256 key that `auth-service` generates into the `auth_keys` volume; other services verify them through `AUTH_JWKS_URL`. In production also set `SESSION_COOKIE_DOMAIN=.moelink.site`.
   - Set `BOOTSTRAP_ADMIN_EMAIL` to your email. If no admin exists yet, `auth-service` will create the account with `BOOTSTRAP_ADMIN_PASSWORD` (or promote an existing verified account) on first start. If the account exists but is unverified, the password must match or set `BOOTSTRAP_ADMIN_RESET_PASSWORD=true`. Remove the password from `.env` after the first successful login.
   - Set `GATEWAY_ADMIN_EMAILS` and `MIAO_OWNER_EMAILS` to your email. Other administrators are granted `users.user_role=1` from the web admin UI; `GATEWAY_ADMIN_EMAILS` is only a break-glass path when node-api is unavailable. `MIAO_OWNER_EMAILS` stays independent so ordinary admins cannot edit your 小屋.

   To add an admin later without changing startup env, run inside the auth-service container:

   ```bash
   docker compose exec auth-service go run ./cmd/seed-admin -email you@example.com
   ```

   If the account does not exist yet, add `-password '...' -nickname '...'`. Existing accounts are only promoted and their password is not changed; add `-reset-password` only if you explicitly want to overwrite it.
   - On Synology or another host where port 5432 is occupied, set `POSTGRES_HOST_PORT=5433` (or another free port). This changes only the host mapping; containers continue to use `postgres:5432`.
4. Optionally set `VITE_BUILD_VERSION` in `.env` before building MoeLink (for example the Git short SHA). If left empty, MoeLink uses its build timestamp. The value is shown as a light watermark in the home page footer.

5. Start the project:

   ```bash
   docker compose up -d --build
   ```

On Synology Container Manager, create a Project from this directory and its `docker-compose.yml`. Include the complete `repos/` and `config/` directories and the edited `.env`.

When `.env.example` gains new keys, merge them into an existing `.env` without overwriting current values:

```bash
./merge-env.sh .env.example .env local   # local dev: keeps SESSION_COOKIE_DOMAIN empty
./merge-env.sh .env.example .env         # production: uses example defaults for new keys
```

The script backs up the old file as `.env.bak.<timestamp>` and only appends missing keys. `./setup.sh --env --force` also merges existing values, but it regenerates from the example and may apply production defaults such as `SESSION_COOKIE_DOMAIN=.moelink.site`.

To generate only `.env` without updating repositories or starting services, run `./setup.sh --env`. It fills `change-me` placeholders (JWT, database password, admin tokens, session secret) with random values and never overwrites an existing `.env`. `./setup.sh --env --force` regenerates it from `.env.example`: the old file is backed up as `.env.bak.<timestamp>`, and existing values (and any extra variables) are preserved. Fill in the optional keys (OAuth, Sentry, Resend, Azure) afterwards.

Alternatively, `./setup.sh --up` updates repositories and starts Compose after the repositories are clean. On Synology, where Docker requires elevated permissions, use `./setup.sh --up --sudo`. If the script creates `.env` during that run, it stops so that you can edit the secrets before retrying.

### Google and GitHub sign-in

`auth-service` (Go) handles OAuth for both applications. Configure Google and GitHub OAuth credentials in the root `.env`:

- `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET`
- `GITHUB_OAUTH_CLIENT_ID` / `GITHUB_OAUTH_CLIENT_SECRET`
- `OAUTH_CALLBACK_BASE_URL=https://api.moelink.site`
- `OAUTH_COOKIE_DOMAIN=.moelink.site` so the state cookie is shared across the frontend and API subdomains

Register these exact callback URLs with the providers:

```text
https://api.moelink.site/auth/google/callback
https://api.moelink.site/auth/github/callback
```

`OAUTH_ALLOWED_REDIRECT_ORIGINS` is an exact allowlist for the final frontend redirect. The OAuth flow only accepts a verified provider email; it links that email to an existing unified account or creates a new one. Provider access tokens are not stored. Use separate provider applications and credentials for local testing; set `OAUTH_CALLBACK_BASE_URL=http://localhost:8000` and leave `OAUTH_COOKIE_DOMAIN` empty for local Compose development. Restart/recreate the Go API after changing `.env`.

### Public API entry

Point `api.moelink.site` at the gateway (host port `8000`), not directly at node-api (`8020`) or the Go services (`8080` / `8081`). The gateway forwards `/auth/*` to `auth-service`, `/stock/*` to the stock worker, `/go-api/*` to the quiz API, and its `/` catch-all forwards every other path to node-api. Existing URLs such as `https://api.moelink.site/user/session` therefore keep working, while OAuth becomes available. In Cloudflare Tunnel, change the `api.moelink.site` service target from `http://localhost:8020` to `http://localhost:8000`; no path rules are required.

### Services and ports

| Service | Host port | Notes |
|---|---:|---|
| GenshinQuiz frontend | 3000 | Static site |
| GenshinQuiz API | 8080 | Go, quiz routes only |
| Auth service | 8081 | Go, `/auth/*`; bound to loopback by default |
| MoeLink frontend | 5173 | Static site |
| MoeLink gateway/dashboard | 8000 | Dashboard: `/_gateway/ui` |
| MoeLink Node API | 8020 | |
| Stock worker | 8182 (loopback) | Real stock data API (`/stock/*`) and crawl scheduler |
| maj-server | 8181 | |
| PostgreSQL | 5432 by default | Bound to loopback; configure with `POSTGRES_HOST_PORT` |

The database is not exposed to the LAN by default. Container-to-container connections use port 5432 regardless of the host port mapping.

The `majstatus` database is created by `config/init.sql`. Its statistics tables (`maj_selfbattle`, `yaku_list`, `max_win`) and the four seeded rows are created by `config/majstatus.sql`. PostgreSQL init scripts only run on a fresh data directory; on an existing deployment apply it once:

```bash
docker compose exec -T postgres psql -U postgres -d majstatus < config/majstatus.sql
```

### Node.js runtime

`node-api`, `stock-worker`, `maj-server` and `moelink-gateway` use `node:26-alpine` (Node 26 LTS). The Node services keep `node_modules` in named volumes (`node_modules_cache`, `maj_node_modules_cache`, `stock_worker_node_modules_cache`). Native modules such as `bcrypt` and the Sentry profiler are built or selected per Node ABI, so after changing the Node major version, recreate those volumes once:

```bash
docker compose down
docker volume rm genshin-quiz-dev_node_modules_cache genshin-quiz-dev_maj_node_modules_cache genshin-quiz-dev_stock_worker_node_modules_cache
docker compose up -d --build
```

Adjust the volume name prefix if your Compose project directory is not `genshin-quiz-dev`.

### Error monitoring (Sentry)

Every long-running service can report to Sentry. Empty DSNs disable reporting.

- `genshinquiz-backend`, `auth-service` and `cos-service` use `GO_SENTRY_DSN`.
- `node-api`, `stock-worker`, `maj-server` and `moelink-gateway` share `NODE_SENTRY_DSN`; each event is tagged with `service` from `SENTRY_SERVICE` so the four processes can be told apart.
- The React and Vue frontends read `VITE_SENTRY_DSN` at **build time**, so rebuild the frontend images after changing it. Reusing the Node DSN works, but a separate Sentry project per frontend gives cleaner releases.

`node-api` exposes `GET /debug-sentry` for a one-off test event. Frontend source maps are not uploaded automatically; add a Sentry auth token to the build if you need readable stack traces.

## Local frontend development

`docker-compose.local.yml` is a complete, standalone Compose file (it does not extend `docker-compose.yml`). It starts every service and runs both Vite frontends with source mounts and hot reload:

```bash
docker compose -f docker-compose.local.yml up -d
```

Use `docker-compose.yml` for the static production-style deployment. Both files read the same root `.env`; keep service definitions in sync when changing either file. `vue-home` is not currently defined as a Compose service.

## Useful commands

```bash
docker compose ps
docker compose logs -f moe-link node-api
docker compose down
```

`docker compose down -v` also deletes named volumes, including PostgreSQL data; use it only when you intend to erase persistent data.

See [DEVELOPMENT.md](./DEVELOPMENT.md) for development workflows and [ARCHITECTURE.md](./ARCHITECTURE.md) for the system overview.
