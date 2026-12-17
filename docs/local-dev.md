# Local development

Run VolX on your machine. No cloud accounts, no API keys.

## Prerequisites

- **Docker** with `docker compose` v2 (Desktop on macOS / Windows; the
  `docker.io` distro on Linux).
- **Rust 1.89+** (`rustup default stable`), only for running services on the host.
- ~2 GB free RAM and **several GB** disk for the ClickHouse data
  volume (grows with ingested tick history; budget more if running
  the pipeline overnight).

## 1. Start the stack

```bash
cp .env.example .env             # one-time
docker compose -f docker/docker-compose.yml up -d --build
```

This starts ClickHouse, Redis, ingestion, the engine and the API. Check them:

```bash
docker compose -f docker/docker-compose.yml ps
# clickhouse and redis should show `(healthy)` within ~15 s
```

## 2. Smoke-test

```bash
# ClickHouse: HTTP probe
curl -s 'http://127.0.0.1:8123/?query=SELECT%201'
# -> 1

# ClickHouse: native client (in-container)
docker exec -i volx-clickhouse clickhouse-client --query "SELECT version()"

# Redis
docker exec -i volx-redis redis-cli ping
# -> PONG

# API: first index value appears after 1-2 minutes
curl -s http://127.0.0.1:8090/v1/index/bvol/latest
```

If either fails, check `docker compose logs -f` for the offending service.

## 3. Run ingestion on the host (optional)

```bash
docker compose -f docker/docker-compose.yml stop ingestion
cargo run --release -p volx-ingestion
```

It streams Deribit, OKX and Bybit ticks, writes them to ClickHouse and Redis,
and logs throughput every 5 s.

## 4. Wipe state

```bash
docker compose -f docker/docker-compose.yml down            # keep volumes
docker compose -f docker/docker-compose.yml down -v         # nuke volumes
```

## Notes on the compose file

- **Ports bound to `127.0.0.1` only.** A misconfigured macOS firewall
  cannot accidentally expose ClickHouse + Redis to the LAN.
- **No passwords in local dev.** ClickHouse runs as `default` with no
  password; Redis has no AUTH.
- **Named volumes** so a `docker compose down` (without `-v`) preserves
  data across restarts. Use `-v` to wipe.
- **Redis is capped at 256 MB** with `allkeys-lru` eviction; the
  latest-value cache + pubsub topics are bounded well below that.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| ClickHouse exits with `Too many open files` on first start | Docker Desktop file-handle limit. Restart Docker; the compose file sets `nofile=262144`. |
| Health check stuck on `(starting)` for > 1 min | Check `docker compose logs clickhouse`. First-boot schema init can be slow on cold cache. |
| `cargo run -p volx-ingestion` errors immediately | Network reach to Deribit (`api.deribit.com`). Try `curl https://www.deribit.com/api/v2/public/get_time`. |
