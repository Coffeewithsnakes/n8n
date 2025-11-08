# n8n Home Lab Setup

A Docker Compose setup for running n8n workflow automation in your home lab.

## Features

- **n8n** - Latest version with workflow automation
- **PostgreSQL** - Production-ready database
- **Persistent Storage** - Data survives container restarts
- **Basic Authentication** - Secure access control
- **Easy Configuration** - Environment-based setup

## Prerequisites

- Docker Engine 20.10+
- Docker Compose 2.0+
- At least 2GB RAM available
- Ports 5678 available (or customize in .env)

## Quick Start

### 1. Initial Setup

```bash
# Copy the environment template
cp .env.example .env

# Generate a secure encryption key
openssl rand -hex 32

# Edit .env and set your values
nano .env
```

**IMPORTANT:** Set these in your `.env` file:
- `POSTGRES_PASSWORD` - Strong database password
- `N8N_BASIC_AUTH_USER` - Your admin username
- `N8N_BASIC_AUTH_PASSWORD` - Your admin password
- `N8N_ENCRYPTION_KEY` - Use the key generated above (never change this!)

### 2. Start n8n

```bash
# Create directories for workflows and credentials
mkdir -p workflows credentials

# Start the services
docker compose up -d

# Check logs
docker compose logs -f n8n
```

### 3. Access n8n

Open your browser and navigate to:
- Local: `http://localhost:5678`
- Network: `http://<your-server-ip>:5678`

Login with the credentials you set in `.env`

## Configuration

### Environment Variables

Edit `.env` to customize your setup:

| Variable | Description | Default |
|----------|-------------|---------|
| `N8N_PORT` | Port for n8n web interface | 5678 |
| `N8N_HOST` | Hostname for n8n | localhost |
| `N8N_PROTOCOL` | http or https | http |
| `POSTGRES_PASSWORD` | Database password | n8n |
| `N8N_BASIC_AUTH_USER` | Admin username | admin |
| `N8N_BASIC_AUTH_PASSWORD` | Admin password | changeme |
| `TIMEZONE` | System timezone | America/New_York |
| `N8N_ENCRYPTION_KEY` | Encryption key (required) | - |

### Using a Domain/Reverse Proxy

If you're using Traefik, Nginx Proxy Manager, or similar:

1. Update `.env`:
```bash
N8N_HOST=n8n.yourdomain.com
N8N_PROTOCOL=https
WEBHOOK_URL=https://n8n.yourdomain.com/
```

2. Configure your reverse proxy to forward to port 5678

## Management

### Start/Stop Services

```bash
# Start
docker compose up -d

# Stop
docker compose down

# Restart
docker compose restart

# Stop and remove data (WARNING: destroys all workflows!)
docker compose down -v
```

### View Logs

```bash
# All services
docker compose logs -f

# n8n only
docker compose logs -f n8n

# PostgreSQL only
docker compose logs -f postgres
```

### Backup

```bash
# Backup workflows and credentials
tar -czf n8n-backup-$(date +%Y%m%d).tar.gz workflows/ credentials/

# Backup database
docker compose exec postgres pg_dump -U n8n n8n > n8n-db-backup-$(date +%Y%m%d).sql
```

### Update n8n

```bash
# Pull latest image
docker compose pull

# Restart with new image
docker compose up -d

# Clean old images
docker image prune -f
```

## Directory Structure

```
.
├── docker-compose.yml      # Docker Compose configuration
├── .env                    # Environment variables (create from .env.example)
├── .env.example           # Environment template
├── workflows/             # Exported workflows
├── credentials/           # Exported credentials
└── README.md             # This file
```

## Troubleshooting

### n8n won't start

Check logs:
```bash
docker compose logs n8n
```

Common issues:
- Port 5678 already in use: Change `N8N_PORT` in `.env`
- Database not ready: Wait 30 seconds and try again
- Missing encryption key: Set `N8N_ENCRYPTION_KEY` in `.env`

### Can't access from another device

1. Check firewall allows port 5678
2. Use server IP instead of localhost
3. Update `N8N_HOST` in `.env` if needed

### Reset admin password

Edit `.env` and change `N8N_BASIC_AUTH_PASSWORD`, then:
```bash
docker compose restart n8n
```

## Security Notes

- **Change default passwords** in `.env`
- **Never commit** `.env` to git
- **Backup encryption key** - you can't decrypt data without it
- **Use HTTPS** in production (reverse proxy)
- **Firewall** port 5678 if not using reverse proxy
- **Regular backups** of workflows and database

## Resources

- [n8n Documentation](https://docs.n8n.io/)
- [n8n Community](https://community.n8n.io/)
- [n8n Workflows](https://n8n.io/workflows/)
- [Docker Compose Docs](https://docs.docker.com/compose/)

## Support

For issues with:
- This setup: Create an issue in this repository
- n8n itself: Visit [n8n community forum](https://community.n8n.io/)
- Docker: Check [Docker documentation](https://docs.docker.com/)
