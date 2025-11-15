# Monitoring

Guide to monitoring SupaManager services, tracking health, and setting up alerts.

---

## Overview

Monitoring is essential for:
- Detecting service failures
- Tracking performance
- Identifying bottlenecks
- Planning capacity
- Troubleshooting issues

---

## Health Checks

### API Health Endpoint

```bash
# Check API health
curl http://localhost:8080/health

# Expected response
{"status":"ok"}
```

### Service Health

```bash
# Docker Compose
docker compose ps

# Kubernetes
kubectl get pods -n supamanager
```

---

## Docker Monitoring

### Container Stats

```bash
# Real-time stats
docker stats

# Specific container
docker stats supabase-manager-supa-manager-1

# One-time snapshot
docker stats --no-stream
```

### Logs

```bash
# View all logs
docker compose logs

# Follow logs in real-time
docker compose logs -f

# Specific service
docker compose logs -f supa-manager

# Last 100 lines
docker compose logs --tail=100 supa-manager

# With timestamps
docker compose logs -f -t supa-manager
```

---

## Database Monitoring

### Connection Monitoring

```bash
# Active connections
docker exec supabase-manager-database-1 psql -U postgres -c "SELECT count(*) FROM pg_stat_activity;"

# Connection details
docker exec supabase-manager-database-1 psql -U postgres -c "SELECT pid, usename, application_name, client_addr, state FROM pg_stat_activity;"
```

### Database Size

```bash
# Database size
docker exec supabase-manager-database-1 psql -U postgres -c "SELECT pg_size_pretty(pg_database_size('supabase'));"

# Table sizes
docker exec supabase-manager-database-1 psql -U postgres -d supabase -c "SELECT tablename, pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size FROM pg_tables WHERE schemaname = 'public' ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;"
```

### Performance

```bash
# Slow queries
docker exec supabase-manager-database-1 psql -U postgres -c "SELECT query, calls, total_time, mean_time FROM pg_stat_statements ORDER BY total_time DESC LIMIT 10;"

# Cache hit ratio
docker exec supabase-manager-database-1 psql -U postgres -c "SELECT sum(heap_blks_read) as heap_read, sum(heap_blks_hit) as heap_hit, sum(heap_blks_hit) / (sum(heap_blks_hit) + sum(heap_blks_read)) as ratio FROM pg_statio_user_tables;"
```

---

## Log Aggregation

### Using Loki + Grafana (Recommended)

**docker-compose.monitoring.yml:**

```yaml
version: '3.8'

services:
  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"
    volumes:
      - ./loki-config.yaml:/etc/loki/local-config.yaml
      - loki-data:/loki

  promtail:
    image: grafana/promtail:latest
    volumes:
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - ./promtail-config.yaml:/etc/promtail/config.yml
    command: -config.file=/etc/promtail/config.yml

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3001:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana-data:/var/lib/grafana

volumes:
  loki-data:
  grafana-data:
```

---

## Metrics Collection

### Using Prometheus

**docker-compose.monitoring.yml (continued):**

```yaml
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'

  node-exporter:
    image: prom/node-exporter:latest
    ports:
      - "9100:9100"

volumes:
  prometheus-data:
```

**prometheus.yml:**

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']

  - job_name: 'postgres'
    static_configs:
      - targets: ['postgres-exporter:9187']
```

---

## Alerting

### Simple Email Alerts

**Monitor script:**

```bash
#!/bin/bash
# /usr/local/bin/monitor-supamanager.sh

API_URL="http://localhost:8080/health"
EMAIL="admin@yourdomain.com"

if ! curl -f -s $API_URL > /dev/null; then
    echo "SupaManager API is down!" | mail -s "ALERT: SupaManager Down" $EMAIL
fi
```

**Cron job:**

```bash
# Run every 5 minutes
*/5 * * * * /usr/local/bin/monitor-supamanager.sh
```

### Using Alertmanager

**alertmanager.yml:**

```yaml
global:
  smtp_smarthost: 'smtp.gmail.com:587'
  smtp_from: 'alerts@yourdomain.com'
  smtp_auth_username: 'alerts@yourdomain.com'
  smtp_auth_password: 'your-password'

route:
  receiver: 'email'

receivers:
  - name: 'email'
    email_configs:
      - to: 'admin@yourdomain.com'
```

---

## Monitoring Dashboard

### Grafana Dashboard Setup

**1. Access Grafana:**
```
http://localhost:3001
Login: admin / admin
```

**2. Add Data Sources:**
- Loki for logs
- Prometheus for metrics

**3. Create Dashboard:**

**Panels to include:**
- API response time
- Request rate
- Error rate
- Database connections
- CPU/Memory usage
- Disk usage

---

## Custom Metrics

### API Metrics (Future Enhancement)

Add metrics to supa-manager:

```go
// Add to main.go
import "github.com/prometheus/client_golang/prometheus"

var (
    requestCounter = prometheus.NewCounterVec(
        prometheus.CounterOpts{
            Name: "api_requests_total",
            Help: "Total API requests",
        },
        []string{"method", "endpoint", "status"},
    )
)

func init() {
    prometheus.MustRegister(requestCounter)
}

// In middleware
func metricsMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        c.Next()
        requestCounter.WithLabelValues(
            c.Request.Method,
            c.Request.URL.Path,
            fmt.Sprintf("%d", c.Writer.Status()),
        ).Inc()
    }
}
```

---

## Monitoring Checklist

### Daily

- [ ] Check service status
- [ ] Review error logs
- [ ] Check API response times

### Weekly

- [ ] Review disk usage
- [ ] Check database size
- [ ] Analyze slow queries
- [ ] Review security logs

### Monthly

- [ ] Capacity planning review
- [ ] Performance trend analysis
- [ ] Backup verification
- [ ] Update monitoring rules

---

## Troubleshooting

### High CPU Usage

```bash
# Check container stats
docker stats

# Check process inside container
docker exec supabase-manager-supa-manager-1 top

# Check database queries
docker exec supabase-manager-database-1 psql -U postgres -c "SELECT pid, query, state FROM pg_stat_activity WHERE state != 'idle';"
```

### High Memory Usage

```bash
# Check memory usage
docker stats --no-stream

# Check for memory leaks
docker exec supabase-manager-supa-manager-1 ps aux

# Database memory
docker exec supabase-manager-database-1 psql -U postgres -c "SELECT * FROM pg_settings WHERE name = 'shared_buffers';"
```

### Disk Space Issues

```bash
# Check disk usage
df -h

# Check Docker disk usage
docker system df

# Clean up
docker system prune -a
```

---

## See Also

- [Deployment](Deployment) - Production deployment guide
- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [Backup & Recovery](Backup-Recovery) - Backup procedures
- [CLI Commands](CLI-Commands) - Useful commands
