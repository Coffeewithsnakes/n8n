# n8n Home Lab Setup

A Docker Compose setup for running n8n workflow automation in your home lab.

## Features

### Core Stack
- **n8n** - Latest version with workflow automation
- **PostgreSQL** - Production-ready database
- **Persistent Storage** - Data survives container restarts
- **Basic Authentication** - Secure access control
- **Easy Configuration** - Environment-based setup

### Observability & Interpretability Stack
- **Grafana** - Visual dashboards for metrics and logs
- **Prometheus** - Metrics collection and time-series database
- **Loki** - Log aggregation and querying
- **Promtail** - Log collection from containers
- **cAdvisor** - Container resource metrics
- **Node Exporter** - Host system metrics
- **PostgreSQL Exporter** - Database performance metrics

**Complete visibility into:**
- Workflow execution rates and success/failure
- Execution duration and performance
- System resource usage (CPU, memory, disk)
- Application and container logs
- Database performance

## Prerequisites

- Docker Engine 20.10+
- Docker Compose 2.0+
- At least 4GB RAM available (2GB for n8n stack, 2GB for observability stack)
- Ports available (or customize in .env):
  - 5678 (n8n)
  - 3000 (Grafana)
  - 9090 (Prometheus)
  - 3100 (Loki)
  - 8080 (cAdvisor)
  - 9100 (Node Exporter)
  - 9187 (PostgreSQL Exporter)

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

## Observability & Interpretability

The stack includes comprehensive monitoring and observability tools to help you understand your workflows and system performance.

### Access Points

| Service | URL | Default Login | Purpose |
|---------|-----|---------------|---------|
| **Grafana** | http://localhost:3000 | admin/admin (change in .env) | Dashboards and visualization |
| **Prometheus** | http://localhost:9090 | No auth | Metrics database and queries |
| **Loki** | http://localhost:3100 | No auth | Log aggregation (via Grafana) |
| **cAdvisor** | http://localhost:8080 | No auth | Container metrics viewer |

### Pre-configured Dashboards

#### n8n Overview Dashboard
Access via Grafana → Dashboards → n8n → n8n Overview

**Metrics displayed:**
- **Total Executions** - Total workflow runs in the last 24 hours
- **Success Rate** - Percentage of successful executions
- **Workflow Execution Rate** - Real-time execution rate by workflow
- **Execution Duration** - p50 and p95 percentiles
- **Executions by Workflow** - Pie chart showing distribution
- **CPU & Memory Usage** - Resource utilization gauges

### Using the Observability Tools

#### View Workflow Metrics in Grafana

1. Navigate to Grafana (http://localhost:3000)
2. Login with credentials from `.env`
3. Go to **Dashboards** → **n8n** → **n8n Overview**
4. Use the time range selector to view different periods
5. Click on any panel to drill down into specific metrics

#### Query Logs in Grafana

1. In Grafana, click **Explore** (compass icon)
2. Select **Loki** as the data source
3. Use LogQL queries:
   ```logql
   # All n8n logs
   {container="n8n"}

   # Error logs only
   {container="n8n"} |= "error"

   # Logs for a specific workflow
   {container="n8n"} |= "workflow_id_here"

   # PostgreSQL logs
   {service="postgres"}
   ```

#### Query Metrics in Prometheus

Access Prometheus directly (http://localhost:9090) for advanced queries:

```promql
# Workflow execution rate
rate(n8n_workflow_executions_total[5m])

# Success rate by workflow
sum by (workflow_id) (rate(n8n_workflow_executions_total{status="success"}[5m]))

# Average execution duration
histogram_quantile(0.5, rate(n8n_workflow_execution_duration_seconds_bucket[5m]))

# Container memory usage
container_memory_usage_bytes{name="n8n"}

# Database connections
pg_stat_database_numbackends{datname="n8n"}
```

#### View Container Performance

Access cAdvisor (http://localhost:8080) to see:
- Real-time CPU and memory usage
- Network I/O
- Disk I/O
- Container resource limits

### Available Metrics

#### n8n Metrics
- `n8n_workflow_executions_total` - Total workflow executions by status
- `n8n_workflow_execution_duration_seconds` - Execution duration histogram
- `n8n_cache_hits_total` - Cache performance
- `n8n_cache_misses_total` - Cache misses
- Plus all default Node.js metrics

#### System Metrics (Node Exporter)
- CPU usage, load average
- Memory and swap usage
- Disk I/O and space
- Network traffic
- System uptime

#### Container Metrics (cAdvisor)
- Per-container CPU and memory
- Network and disk I/O
- Container uptime and restarts

#### Database Metrics (PostgreSQL Exporter)
- Connection count
- Transaction rate
- Query performance
- Database size
- Lock statistics

### Creating Custom Dashboards

1. In Grafana, click **+** → **Dashboard**
2. Add panels with queries from Prometheus or Loki
3. Save and share your custom dashboards
4. Export as JSON to version control

### Alerts (Optional)

To set up alerts:

1. In Grafana, edit a panel
2. Click the **Alert** tab
3. Define alert conditions (e.g., success rate < 80%)
4. Configure notification channels (email, Slack, etc.)
5. Save the alert

Example alert conditions:
- Workflow success rate drops below 90%
- Execution duration exceeds 5 minutes
- Memory usage exceeds 80%
- Disk space below 20%

### Data Retention

- **Prometheus**: 30 days (configurable in monitoring/prometheus/prometheus.yml)
- **Loki**: 30 days (configurable in monitoring/loki/loki-config.yml)
- Adjust retention based on your storage capacity

## Configuration

### Environment Variables

Edit `.env` to customize your setup:

#### n8n Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `N8N_PORT` | Port for n8n web interface | 5678 |
| `N8N_HOST` | Hostname for n8n | localhost |
| `N8N_PROTOCOL` | http or https | http |
| `N8N_BASIC_AUTH_USER` | Admin username | admin |
| `N8N_BASIC_AUTH_PASSWORD` | Admin password | changeme |
| `N8N_ENCRYPTION_KEY` | Encryption key (required) | - |
| `TIMEZONE` | System timezone | America/New_York |

#### Database Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `POSTGRES_USER` | PostgreSQL username | n8n |
| `POSTGRES_PASSWORD` | PostgreSQL password | n8n |
| `POSTGRES_DB` | PostgreSQL database name | n8n |

#### Observability Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `GRAFANA_PORT` | Grafana web interface port | 3000 |
| `GRAFANA_ADMIN_USER` | Grafana admin username | admin |
| `GRAFANA_ADMIN_PASSWORD` | Grafana admin password | admin |
| `PROMETHEUS_PORT` | Prometheus port | 9090 |
| `LOKI_PORT` | Loki port | 3100 |
| `CADVISOR_PORT` | cAdvisor port | 8080 |
| `NODE_EXPORTER_PORT` | Node Exporter port | 9100 |
| `POSTGRES_EXPORTER_PORT` | PostgreSQL Exporter port | 9187 |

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
├── docker-compose.yml                      # Docker Compose configuration
├── .env                                    # Environment variables (create from .env.example)
├── .env.example                           # Environment template
├── .gitignore                             # Git ignore rules
├── README.md                              # This file
├── workflows/                             # Exported workflows
├── credentials/                           # Exported credentials
└── monitoring/                            # Observability stack configuration
    ├── prometheus/
    │   └── prometheus.yml                 # Prometheus scrape configuration
    ├── loki/
    │   └── loki-config.yml               # Loki configuration
    ├── promtail/
    │   └── promtail-config.yml           # Log collection configuration
    └── grafana/
        └── provisioning/
            ├── datasources/               # Auto-configured data sources
            │   └── datasources.yml
            └── dashboards/                # Auto-configured dashboards
                ├── dashboards.yml
                └── json/
                    └── n8n-overview.json  # n8n metrics dashboard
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

### Observability Stack Issues

#### Grafana shows "No Data"

1. Check if Prometheus and Loki are running:
   ```bash
   docker compose ps
   ```
2. Verify data sources in Grafana → Configuration → Data Sources
3. Check Prometheus targets: http://localhost:9090/targets (all should be "UP")
4. Generate some n8n activity (run workflows) to create metrics

#### Can't access Grafana/Prometheus

1. Check if ports are available:
   ```bash
   netstat -tulpn | grep -E '3000|9090'
   ```
2. Verify containers are running:
   ```bash
   docker compose logs grafana
   docker compose logs prometheus
   ```
3. Check firewall rules allow the ports

#### High resource usage

The observability stack adds overhead. To reduce:
1. Decrease retention periods in monitoring configs
2. Reduce scrape intervals in prometheus.yml
3. Or disable specific components:
   ```bash
   # Stop specific services
   docker compose stop cadvisor node-exporter
   ```

#### Metrics not showing workflow data

1. Ensure n8n has executed some workflows
2. Check n8n metrics endpoint: http://localhost:5678/metrics
3. Verify Prometheus is scraping n8n (check Prometheus targets)

## Security Notes

### n8n Security
- **Change default passwords** in `.env` (n8n and database)
- **Never commit** `.env` to git
- **Backup encryption key** - you can't decrypt data without it
- **Use HTTPS** in production (reverse proxy)
- **Regular backups** of workflows and database

### Observability Security
- **Change Grafana password** immediately (default is admin/admin)
- **Firewall monitoring ports** - only expose what's needed:
  - Port 3000 (Grafana) - for dashboard access
  - Ports 9090, 3100, 8080, 9100, 9187 - internal only, block from internet
- **Consider authentication** for Prometheus if exposing externally
- **Use reverse proxy** with authentication for production deployments
- **Review dashboard permissions** in Grafana for multi-user setups
- **Sensitive data in logs** - review what data appears in Loki logs

## Resources

### n8n Resources
- [n8n Documentation](https://docs.n8n.io/)
- [n8n Community](https://community.n8n.io/)
- [n8n Workflows](https://n8n.io/workflows/)
- [n8n Metrics Documentation](https://docs.n8n.io/hosting/configuration/prometheus-metrics/)

### Observability Resources
- [Grafana Documentation](https://grafana.com/docs/grafana/latest/)
- [Prometheus Documentation](https://prometheus.io/docs/)
- [Loki Documentation](https://grafana.com/docs/loki/latest/)
- [LogQL Query Language](https://grafana.com/docs/loki/latest/logql/)
- [PromQL Query Language](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [cAdvisor](https://github.com/google/cadvisor)

### Infrastructure Resources
- [Docker Compose Docs](https://docs.docker.com/compose/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

## Support

For issues with:
- **This setup**: Create an issue in this repository
- **n8n**: Visit [n8n community forum](https://community.n8n.io/)
- **Grafana/Prometheus/Loki**: Check respective documentation above
- **Docker**: Check [Docker documentation](https://docs.docker.com/)
