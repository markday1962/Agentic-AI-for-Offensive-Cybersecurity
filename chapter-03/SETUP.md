# n8n local setup

Last updated: 26 December 2026. Project folder: `chapter-03`. n8n: http://localhost:5678

## What is running

| Service | Image / version | Purpose |
|---|---|---|
| `n8n` | local build (`chapter-03-n8n`), n8n 3.8.0 | Editor and Assistant |
| `postgres` | `postgres:16` | Database |
| `sandbox-certs` | sandbox API image 1.20.0 | Creates TLS certificates, then exits (normal) |
| `sandbox-api` | 1.20.0 | Sandbox API, internal port 8080 |
| `sandbox-runner-1` | 1.20.0 (privileged) | Runs the code |
| `searxng` | `latest` | Web search, internal port 8080 |

The two port 8080s do not clash, as each container has its own address. Neither is exposed to the Mac.

## 1. AI model (DeepSeek)

- API key from https://platform.deepseek.com/api_keys
- Base URL: `https://api.deepseek.com/v1`
- Model: `deepseek-v4-flash` (or `deepseek-v4-pro`)

## 2. Code sandbox

1. Add `sandbox-certs`, `sandbox-api`, `sandbox-runner-1` and the `sandbox-tls` volume to `docker-compose.yml`. Source: https://neon.com/guides/n8n-assistant-neon-ai-gateway
2. Set these in `.env`, generating each key with `openssl rand -hex 32`:

```
N8N_SANDBOX_VERSION=1.20.0
SANDBOX_API_KEYS=<key 1>
SANDBOX_API_RUNNER_REGISTRATION_TOKEN=<key 2>
SANDBOX_API_RUNNER_API_KEY=<key 3>
```

3. Give the `n8n` service `N8N_INSTANCE_AI_SANDBOX_ENABLED=true`.
4. Run `docker compose up -d`.
5. In n8n, choose **n8n Sandbox**, URL `http://sandbox-api:8080`, API key = `SANDBOX_API_KEYS` value.

**Do not** also set `N8N_INSTANCE_AI_SANDBOX_PROVIDER`, `N8N_SANDBOX_SERVICE_URL` or `N8N_SANDBOX_SERVICE_API_KEY`. They lock the fields, and saving fails ("environment-managed fields", HTTP 422).

## 3. Web search (SearXNG)

1. Create `searxng-settings.yml`:

```yaml
use_default_settings: true
search:
  formats:
    - html
    - json
```

2. Add `SEARXNG_SECRET=<random key>` to `.env`.
3. Add to `docker-compose.yml` under `services:`:

```yaml
  searxng:
    image: ghcr.io/searxng/searxng:latest
    restart: unless-stopped
    environment:
      SEARXNG_SECRET: ${SEARXNG_SECRET}
    volumes:
      - ./searxng-settings.yml:/etc/searxng/settings.yml:ro
```

4. Run `docker compose up -d searxng`.
5. In n8n, choose **SearXNG**, instance URL `http://searxng:8080`.

## Checks

```bash
docker compose ps
docker compose exec n8n wget -qO- http://sandbox-api:8080/healthz
docker compose exec n8n wget -qO- 'http://searxng:8080/search?q=n8n&format=json' | head -c 300
```

In the Assistant, ask it to run code that hashes `sandbox test` (no newline). The result should match:

```bash
printf 'sandbox test' | shasum -a 256
```

## Troubleshooting

- `curl http://localhost:8080` failing on the Mac is expected.
- "Connection refused" just after starting SearXNG: wait a few seconds and retry.
- Logs: `docker compose logs --tail=50 <service>`
- More detail: set `N8N_LOG_LEVEL: debug` on `n8n`, then remove it afterwards.

## To tidy up later

- Never commit `.env` or its backups (`*.bak`) to Git. `docker-compose.yml.bak` may contain an old key too.
- Upgrade Postgres to 17 or newer. Back up first, as a major upgrade needs a data migration.
- Pin SearXNG to a specific version instead of `latest`.
- The privileged sandbox runner is for local development and testing, not production.
