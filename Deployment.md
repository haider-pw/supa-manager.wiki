# Deployment Guide

Production deployment guide for SupaManager covering Docker Compose, Kubernetes, and cloud platforms.

---

## Table of Contents

1. [Overview](#overview)
2. [Pre-Deployment Checklist](#pre-deployment-checklist)
3. [Docker Compose Deployment](#docker-compose-deployment)
4. [Kubernetes Deployment](#kubernetes-deployment)
5. [Cloud Platform Deployments](#cloud-platform-deployments)
6. [SSL/TLS Configuration](#ssltls-configuration)
7. [Monitoring and Logging](#monitoring-and-logging)
8. [Backup Strategy](#backup-strategy)
9. [Scaling](#scaling)

---

## Overview

SupaManager can be deployed using:
- **Docker Compose** - Simple, single-server deployments
- **Kubernetes** - Scalable, production-grade deployments
- **Cloud Platforms** - AWS, GCP, Azure

**Minimum Requirements:**
- 4 GB RAM
- 2 CPU cores
- 50 GB disk space
- Ubuntu 20.04+ or similar Linux

**Recommended for Production:**
- 8 GB RAM
- 4 CPU cores
- 100 GB+ disk space
- Backup storage
- Load balancer
- SSL certificates

---

## Pre-Deployment Checklist

### Security

- [ ] Change all default secrets
- [ ] Generate secure JWT_SECRET
- [ ] Generate secure ENCRYPTION_SECRET
- [ ] Change database passwords
- [ ] Configure DNS_HOOK_KEY
- [ ] Set ALLOW_SIGNUP=false (if needed)
- [ ] Set up SSL/TLS certificates
- [ ] Configure firewall rules

### Infrastructure

- [ ] Provision servers/VMs
- [ ] Set up DNS records
- [ ] Configure load balancer (if applicable)
- [ ] Set up backup storage
- [ ] Configure monitoring
- [ ] Set up log aggregation

### Configuration

- [ ] Update environment variables
- [ ] Configure domain names
- [ ] Set up email service (future)
- [ ] Configure external services (DNS provider, etc.)

---

## Docker Compose Deployment

### Single Server Setup

**1. Prepare server:**

```bash
# Update system
sudo apt-get update && sudo apt-get upgrade -y

# Install Docker
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER

# Install Docker Compose (if not included)
sudo curl -L "https://github.com/docker/compose/releases/download/v2.20.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

**2. Clone repository:**

```bash
git clone https://github.com/haider-pw/supa-manager.git
cd supa-manager
```

**3. Build Studio image:**

```bash
cd studio
./build.sh v1.24.04 supa-manager/studio:v1.24.04 .env
cd ..
```

**4. Configure environment:**

```bash
# Generate secrets
openssl rand -base64 32  # For JWT_SECRET
openssl rand -base64 32  # For ENCRYPTION_SECRET

# Edit configuration
nano supa-manager/.env
```

**Production supa-manager/.env:**
```bash
DATABASE_URL=postgres://postgres:SECURE_PASSWORD@database:5432/supabase
ALLOW_SIGNUP=false
JWT_SECRET=<generated-secret>
ENCRYPTION_SECRET=<generated-secret>
SERVICE_VERSION_URL=https://supamanager.io/updates
POSTGRES_DISK_SIZE=50
POSTGRES_DEFAULT_VERSION=15.3
POSTGRES_DOCKER_IMAGE=supabase/postgres
DOMAIN_STUDIO_URL=https://studio.yourdomain.com
DOMAIN_BASE=apps.yourdomain.com
DOMAIN_DNS_HOOK_URL=http://dns-service:8081
DOMAIN_DNS_HOOK_KEY=<secure-hook-key>
```

**Production studio/.env:**
```bash
PLATFORM_PG_META_URL=http://supa-manager:8080/pg
NEXT_PUBLIC_API_URL=https://api.yourdomain.com
NEXT_PUBLIC_SITE_URL=https://studio.yourdomain.com
NEXT_PUBLIC_GOTRUE_URL=https://api.yourdomain.com/auth
```

**5. Create production docker-compose:**

```yaml
# docker-compose.prod.yml
version: '3.8'

services:
  database:
    image: postgres:14
    restart: always
    environment:
      POSTGRES_PASSWORD: ${DATABASE_PASSWORD}
      POSTGRES_DB: supabase
    volumes:
      - database-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  supa-manager:
    build: ./supa-manager
    restart: always
    depends_on:
      database:
        condition: service_healthy
    env_file:
      - supa-manager/.env
    # Don't expose port directly in production
    # Use reverse proxy instead

  studio:
    image: supa-manager/studio:v1.24.04
    restart: always
    depends_on:
      - supa-manager
    env_file:
      - studio/.env
    # Don't expose port directly

  # Nginx reverse proxy
  nginx:
    image: nginx:alpine
    restart: always
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
    depends_on:
      - studio
      - supa-manager

volumes:
  database-data:
```

**6. Start services:**

```bash
docker compose -f docker-compose.prod.yml up -d
```

**7. Verify deployment:**

```bash
# Check services
docker compose ps

# Check logs
docker compose logs -f

# Test API
curl https://api.yourdomain.com/health

# Test Studio
curl -I https://studio.yourdomain.com
```

---

## Kubernetes Deployment

### Using Helm Chart

**1. Prerequisites:**

```bash
# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# Install Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

**2. Configure values:**

```bash
cd helm/studio-chart

# Copy and edit values
cp values.yaml values.prod.yaml
nano values.prod.yaml
```

**Production values.yaml:**
```yaml
# Global settings
global:
  domain: yourdomain.com

# Database
postgresql:
  enabled: true
  auth:
    postgresPassword: "SECURE_PASSWORD"
  persistence:
    enabled: true
    size: 100Gi
    storageClass: "standard"

# Supa-Manager API
supaManager:
  replicaCount: 2
  image:
    repository: your-registry/supa-manager
    tag: "latest"
  env:
    JWT_SECRET: "<generated-secret>"
    ENCRYPTION_SECRET: "<generated-secret>"
    ALLOW_SIGNUP: "false"

# Studio
studio:
  replicaCount: 2
  image:
    repository: your-registry/studio
    tag: "v1.24.04"

# Ingress
ingress:
  enabled: true
  className: nginx
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
  hosts:
    - host: studio.yourdomain.com
      paths:
        - path: /
          service: studio
    - host: api.yourdomain.com
      paths:
        - path: /
          service: supa-manager
  tls:
    - secretName: supamanager-tls
      hosts:
        - studio.yourdomain.com
        - api.yourdomain.com
```

**3. Deploy:**

```bash
# Create namespace
kubectl create namespace supamanager

# Install chart
helm install supamanager-release . \
  -f values.prod.yaml \
  --namespace supamanager

# Check status
helm status supamanager-release -n supamanager
kubectl get pods -n supamanager
```

**4. Verify deployment:**

```bash
# Check pods
kubectl get pods -n supamanager

# Check services
kubectl get svc -n supamanager

# Check ingress
kubectl get ingress -n supamanager

# View logs
kubectl logs -f deployment/supa-manager -n supamanager
```

---

## SSL/TLS Configuration

### Using Let's Encrypt with Nginx

**1. Install Certbot:**

```bash
sudo apt-get install certbot python3-certbot-nginx
```

**2. Obtain certificates:**

```bash
sudo certbot --nginx -d studio.yourdomain.com -d api.yourdomain.com
```

**3. Configure Nginx:**

```nginx
# /etc/nginx/sites-available/supamanager

# Studio
server {
    listen 443 ssl http2;
    server_name studio.yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/studio.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/studio.yourdomain.com/privkey.pem;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# API
server {
    listen 443 ssl http2;
    server_name api.yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/api.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.yourdomain.com/privkey.pem;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

# HTTP redirect
server {
    listen 80;
    server_name studio.yourdomain.com api.yourdomain.com;
    return 301 https://$server_name$request_uri;
}
```

**4. Auto-renewal:**

```bash
# Test renewal
sudo certbot renew --dry-run

# Cron job (already configured by certbot)
# Certificates auto-renew every 60 days
```

---

## Monitoring and Logging

See [Monitoring](Monitoring) page for detailed setup.

**Quick setup:**

```bash
# View logs
docker compose logs -f

# Export logs to file
docker compose logs > logs-$(date +%Y%m%d).log

# Monitor resource usage
docker stats
```

---

## Backup Strategy

See [Backup & Recovery](Backup-Recovery) for detailed procedures.

**Essential backups:**

```bash
# Database backup
docker exec supabase-manager-database-1 pg_dump -U postgres supabase > backup-$(date +%Y%m%d).sql

# Environment files
tar -czf config-backup-$(date +%Y%m%d).tar.gz supa-manager/.env studio/.env

# Volumes
docker run --rm -v supabase-manager_database-data:/data -v $(pwd):/backup ubuntu tar czf /backup/data-backup.tar.gz /data
```

---

## Scaling

### Horizontal Scaling (Kubernetes)

```bash
# Scale API pods
kubectl scale deployment supa-manager --replicas=5 -n supamanager

# Scale Studio pods
kubectl scale deployment studio --replicas=3 -n supamanager
```

### Database Scaling

For production, consider:
- PostgreSQL read replicas
- Connection pooling (PgBouncer)
- Separate management DB and project DBs

---

## See Also

- [Monitoring](Monitoring) - Monitoring and alerting setup
- [Backup & Recovery](Backup-Recovery) - Backup procedures
- [Environment Variables](Environment-Variables) - Configuration reference
- [Troubleshooting](Troubleshooting) - Common issues
