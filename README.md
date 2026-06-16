# WPMgr — Docker Compose Deployment

**Open-source, self-hostable WordPress fleet management.** Enroll, monitor, update, back up, and secure a fleet of WordPress sites from one dashboard — all running on infrastructure you control.

## Architecture

```
                    nginx (:6006)
  ┌──────────────────┐  ┌──────────────────┐  ┌───────────┐
  │ SPA (React SPA)  │  │  /api/*          │  │ /auth/*   │
  │ port 6006        │  │  /agent/*        │  │ /enroll   │
  └──────────────────┘  └──────┬───────────┘  └───────────┘
                               │
                    api (:8080)
  ┌──────────┐ ┌─────────┐ ┌───────┐ ┌───────────┐
  │ River    │ │agentcmd │ │ CRUD  │ │ SSE/WS    │
  │ Workers  │ │ (SSRF)  │ │ API   │ │ Events    │
  └────┬─────┘ └────┬────┘ └───┬───┘ └───────────┘
       │            │          │
  ┌────▼────┐ ┌─────▼──────┐   │
  │ Postgres│ │Managed Web │   │
  │  (:5432)│ │   Sites    │   │
  └─────────┘ └────────────┘   │
                               │
                  ┌────────────▼────────────┐
                  │    SeaweedFS (:8333)      │
                  │  S3-compatible storage    │
                  └──────────────────────────┘
```

## Services

| Service | Image | Internal Port | Host Port | Purpose |
|---------|-------|-------------|-----------|---------|
| **postgres** | `postgres:16.4-alpine` | 5432 | — | Database |
| **redis** | `redis:7.4-alpine` | 6379 | — | Queues, cache |
| **seaweedfs** | `seaweedfs:3.80` | 8333 | 8333 | S3 object storage |
| **dex** | `dexidp/dex:v2.41.1` | 5556 | 5556 | OIDC provider |
| **clickhouse** | `clickhouse:25.1` | 9000 | — | Metrics (opt-in) |
| **api** | builds locally | 8080 | 8081 | Go control-plane |
| **web** | builds locally | 80 | 6006 | Nginx + SPA proxy |
| **media-encoder** | builds locally | — | — | Image optimization |

## Quick Start

```bash
cp .env.example .env
# Edit .env — set secrets, public IP, ports

docker compose -f infra/docker-compose.yml --env-file .env up -d

# With media encoder:
docker compose -f infra/docker-compose.yml --env-file .env --profile media up -d
```

### Production (pre-built images)

```bash
export WPMGR_VERSION=v0.49.0
docker compose \
  -f infra/docker-compose.yml \
  -f infra/docker-compose.prod.yml \
  --env-file .env \
  --profile media \
  up -d
```

## First-Run Setup

1. Open `http://<your-ip>:6006`
2. Register admin (password ≥ 12 chars)
3. **Sites → Add Site** to enroll a WordPress instance
4. Install the WPMgr Agent plugin on your WordPress site
5. Agent appears in dashboard within 60 seconds

## Environment Variables

### Essential

| Variable | Default | Description |
|----------|---------|-------------|
| `WPMGR_SESSION_SECRET` | _(required)_ | 64-byte hex for session cookies |
| `WPMGR_AGENT_SIGNING_PRIVATE_KEY` | _(required)_ | Ed25519 private key (base64) |
| `WPMGR_AGENT_SIGNING_PUBLIC_KEY` | _(required)_ | Ed25519 public key (base64) |
| `WPMGR_PUBLIC_BASE_URL` | `http://localhost:6006` | Public dashboard URL |
| `WPMGR_S3_ENDPOINT` | `http://seaweedfs:8333` | S3 endpoint (use **public IP** for agent uploads) |
| `WPMGR_S3_BUCKET` | `wpmgr-backups` | S3 bucket |
| `WPMGR_S3_ACCESS_KEY` | `wpmgr` | S3 access key |
| `WPMGR_S3_SECRET_KEY` | `wpmgr-dev-secret` | S3 secret key |

### Ports

| Variable | Default | Description |
|----------|---------|-------------|
| `WPMGR_API_PORT` | `8081` | API direct |
| `WPMGR_WEB_PORT` | `6006` | Dashboard |
| `WPMGR_S3_PORT` | `8333` | S3 gateway |
| `WPMGR_DEX_PORT` | `5556` | OIDC |

## Profiles

| Profile | Adds | Use Case |
|---------|------|----------|
| _(none)_ | Base stack | Core deployment |
| `media` | `media-encoder` | Image optimization |
| `observability` | `otel-lgtm`, `grafana` | Monitoring |

## Customization

### Ports

```bash
WPMGR_WEB_PORT=6006  WPMGR_API_PORT=8081  WPMGR_S3_PORT=8333
```

### SSL

Add a reverse proxy in front:

```
# Caddyfile
wpmgr.example.com { reverse_proxy localhost:6006 }
```

### S3 for agent uploads

The S3 endpoint **must** be publicly reachable:

```bash
WPMGR_S3_ENDPOINT=http://YOUR_PUBLIC_IP:8333
```

## Storage

| Volume | Mount | Content |
|--------|-------|---------|
| `postgres-data` | `/var/lib/postgresql/data` | All app data |
| `redis-data` | `/data` | Queues, cache |
| `seaweedfs-data` | `/data` | Backups, media |
| `dex-data` | `/data` | OIDC state |
| `clickhouse-data` | `/var/lib/clickhouse` | Metrics |

**⚠️ `docker compose down -v` deletes all data.** Back up regularly:

```bash
docker exec wpmgr-postgres-1 pg_dump -U wpmgr wpmgr > backup-$(date +%Y%m%d).sql
```

## Networking

| Port | Public | Purpose |
|------|--------|---------|
| 6006 | Yes | Dashboard + API |
| 8333 | Yes | S3 (agent uploads) |
| 5556 | No | Dex OIDC |
| 8081 | No | API direct |

## Prerequisites

- Docker Engine 24+ with Compose plugin
- Public IP or domain
- Ports 6006, 8333 reachable from managed WordPress sites
- 4 GB RAM, 2 CPU, 20 GB disk minimum

## Troubleshooting

### API can't resolve `postgres`

```bash
docker network connect wpmgr_default wpmgr-api-1
docker restart wpmgr-api-1
```

### Agent commands return 502

Check WordPress REST API is working (`/wp-json/` → 200), WPMgr plugin is active, WAF allows POST from CP IP to `/wp-json/wpmgr/v1/command/*`.

### Port conflicts

```bash
fuser -k PORT/tcp
# or change port in .env and restart
```
