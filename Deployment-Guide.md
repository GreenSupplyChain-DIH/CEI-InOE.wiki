# Deployment Guide

This guide covers the Docker Compose deployment workflow for CEI-InOE.

---

## Deployment Workflow

### Docker Compose

For local development, testing, or single-host deployments, use Docker Compose directly:

```bash
# Copy and configure environment
cp .env.example .env
# Edit .env with your credentials

# Start all services
docker-compose -f docker-compose.new.yaml up -d

# View logs
docker-compose -f docker-compose.new.yaml logs -f

# Stop services
docker-compose -f docker-compose.new.yaml down
```

**Services Started:**
| Service | Port | Description |
|---------|------|-------------|
| PostgreSQL | 5432 | Database |
| API | 8000 | REST API |
| Grafana | 3000 | Dashboards |
| Ingestor | — | Background ETL service |

---

## Environment Configuration

Deployments require environment variables. Key variables:

### Database
| Variable | Description | Example |
|----------|-------------|---------|
| `DB_DSN` | PostgreSQL connection string | `postgresql://user:pass@host:5432/db` |
| `DATABASE_URL` | Alternative DB URL (API uses this) | Same as `DB_DSN` |

### API
| Variable | Description | Default |
|----------|-------------|---------|
| `API_KEY` | API authentication key | `cei-inoe-dev-key-2026` |
| `CORS_ORIGINS` | Allowed CORS origins (comma-separated) | `http://localhost:3000` |

### Connectors
| Variable | Description | Required |
|----------|-------------|----------|
| `AIRBELD_EMAIL` | Airbeld account email | If using Airbeld |
| `AIRBELD_PASSWORD` | Airbeld account password | If using Airbeld |
| `FUSIONSOLAR_USER` | FusionSolar username | If using FusionSolar |
| `FUSIONSOLAR_SYSTEM_CODE` | FusionSolar system code | If using FusionSolar |
| `TAGO_ENABLED` | Enable Tago.io connector | Default: `true` |

### Worker Configuration
| Variable | Description | Default |
|----------|-------------|---------|
| `NUM_WORKERS` | Ingestor worker thread count | `2` |
| `LOG_LEVEL` | Logging level | `INFO` |

See `.env.example` for the complete list of variables.

---

## Post-Deployment Tasks

### 1. Verify Services

Check all containers are running:
```bash
docker compose -f docker-compose.new.yaml ps
```

### 2. Check Logs

View service logs:
```bash
# All services
docker compose -f docker-compose.new.yaml logs -f

# Specific service
docker compose -f docker-compose.new.yaml logs -f api
docker compose -f docker-compose.new.yaml logs -f ingestor
docker compose -f docker-compose.new.yaml logs -f postgres
```

### 3. Test API Access

```bash
# Public health endpoint
curl http://localhost:8000/health

# Authenticated endpoint
curl -H "X-API-Key: YOUR_API_KEY" http://localhost:8000/api/v1/datasources
```

### 4. Access Grafana

Open `http://localhost:3000` in your browser.

Default credentials are configured in `docker-compose.new.yaml`.

### 5. Upload Files (Optional)

If using the file connector, place CSV/XLSX files in the watched directory:

```bash
# Local development
cp your-data.csv ./data/incoming/

# Containerized deployment
docker cp your-data.csv cei-inoe-ingestor-1:/app/data/incoming/
```

The ingestor will automatically detect and process new files, including Delaval dairy exports when their format is recognized.

---

## Updating Deployments

### Docker Compose

```bash
# Pull latest changes
git pull origin main

# Rebuild and restart
docker-compose -f docker-compose.new.yaml up -d --build

# Run migrations
docker-compose -f docker-compose.new.yaml up migrations
```

## Troubleshooting

### Services Won't Start

1. Check Docker logs: `docker compose logs`
2. Verify `.env` file exists and has correct values
3. Ensure ports 5432, 8000, 3000 are not in use
4. Check Docker is running: `systemctl status docker`

### Database Connection Errors

1. Verify `DB_DSN` and `DATABASE_URL` are set correctly
2. Check PostgreSQL is running: `docker compose ps postgres`
3. Verify database credentials match between services
4. Check migrations completed: `docker compose logs migrations`

### Ingestor Not Processing Files

1. Check file permissions in `/data/incoming`
2. Verify file format matches mapping YAML
3. Check ingestor logs: `docker compose logs ingestor`
4. Ensure `WATCH_DIR` is set correctly

### API Returns 401 Unauthorized

1. Verify `X-API-Key` header is set in request
2. Check `API_KEY` in `.env` matches request header
3. Ensure API container has latest `.env`: restart service

### Connector Authentication Failures

1. Verify credentials in `.env`
2. Check connector logs for specific error messages
3. Test credentials manually with API provider
4. Verify connector is enabled in datasources.yaml

---

## Security Considerations

### Production Deployments

For production deployments, consider:

1. **Change default passwords**: Update all default credentials
2. **Use strong API keys**: Generate cryptographically secure keys
3. **Restrict database access**: Bind PostgreSQL to localhost only
4. **Enable HTTPS**: Use a reverse proxy (Nginx/Caddy)
5. **Firewall rules**: Use UFW or iptables to restrict access
6. **Secure remote access**: Use Tailscale or VPN for management
7. **Regular backups**: Backup PostgreSQL data regularly
8. **Keep updated**: Apply security updates to host OS and containers

## Next Steps

- [[API-Reference]] — Explore available API endpoints
- [[Ingestor-Architecture]] — Learn how data ingestion works
- [[Schema-Change-Guide]] — Add custom tables or columns
