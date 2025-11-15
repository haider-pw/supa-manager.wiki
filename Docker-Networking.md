# Docker Networking

Understanding Docker networking in SupaManager and how services communicate with each other.

---

## Overview

SupaManager uses Docker Compose to orchestrate multiple services. Understanding the networking layer is crucial for:
- Debugging connectivity issues
- Configuring external access
- Setting up production deployments
- Troubleshooting API communication

---

## Docker Compose Network

### Default Network

Docker Compose automatically creates a default network for all services defined in `docker-compose.yml`.

**Network name:**
```
supabase-manager_default
```

**View network details:**
```bash
docker network ls | grep supabase-manager
docker network inspect supabase-manager_default
```

### Service Discovery

Services can communicate using service names as hostnames:

```yaml
# docker-compose.yml
services:
  database:     # Hostname: database
  supa-manager: # Hostname: supa-manager
  studio:       # Hostname: studio
```

**Example:** From `supa-manager` container, you can connect to PostgreSQL using:
```
postgres://postgres:password@database:5432/supabase
```

---

## Service Communication

### Internal Communication

Services communicate internally using service names:

```
studio → supa-manager:8080
supa-manager → database:5432
```

**Configuration in studio/.env:**
```bash
# Internal API URL (container-to-container)
PLATFORM_PG_META_URL=http://supa-manager:8080/pg
```

### External Communication

External clients (browsers, API tools) access services via published ports:

```
Browser → localhost:3000 → studio:3000 (mapped)
Browser → localhost:8080 → supa-manager:8080 (mapped)
psql → localhost:5432 → database:5432 (mapped)
```

**Configuration in studio/.env:**
```bash
# External API URL (browser-to-host)
NEXT_PUBLIC_API_URL=http://localhost:8080
```

---

## Port Mappings

### Default Port Mappings

| Service | Internal Port | External Port | Protocol |
|---------|--------------|---------------|----------|
| studio | 3000 | 3000 | HTTP |
| supa-manager | 8080 | 8080 | HTTP |
| database | 5432 | 5432 | PostgreSQL |

**Defined in docker-compose.yml:**
```yaml
services:
  studio:
    ports:
      - "3000:3000"  # host:container

  supa-manager:
    ports:
      - "8080:8080"

  database:
    ports:
      - "5432:5432"
```

### Changing Port Mappings

To avoid port conflicts, modify the host port (left side):

```yaml
services:
  studio:
    ports:
      - "3001:3000"  # Access via localhost:3001

  supa-manager:
    ports:
      - "8081:8080"  # Access via localhost:8081
```

**Update environment variables accordingly:**
```bash
# studio/.env
NEXT_PUBLIC_API_URL=http://localhost:8081
NEXT_PUBLIC_SITE_URL=http://localhost:3001
```

---

## Network Architecture

### Development Setup

```
┌─────────────────────────────────────────────┐
│ Host Machine (Your Computer)                │
│                                             │
│  Browser (localhost:3000)                   │
│     │                                       │
│     │ HTTP                                  │
│     ▼                                       │
│  ┌────────────────────────────────────┐    │
│  │ Docker Network: supabase-manager   │    │
│  │                                    │    │
│  │  ┌─────────┐      ┌──────────┐   │    │
│  │  │ Studio  │─────▶│  Supa    │   │    │
│  │  │  :3000  │      │ Manager  │   │    │
│  │  └─────────┘      │  :8080   │   │    │
│  │                   └─────┬────┘   │    │
│  │                         │         │    │
│  │                         ▼         │    │
│  │                   ┌──────────┐   │    │
│  │                   │ Database │   │    │
│  │                   │  :5432   │   │    │
│  │                   └──────────┘   │    │
│  └────────────────────────────────────┘    │
└─────────────────────────────────────────────┘
```

### Production Setup (Example)

```
┌──────────────────────────────────────┐
│ Internet                              │
└────────────┬─────────────────────────┘
             │
             ▼
┌────────────────────────────────────┐
│ Reverse Proxy (Nginx/Caddy)        │
│ - studio.example.com → :3000       │
│ - api.example.com → :8080          │
└────────────┬───────────────────────┘
             │
             ▼
┌────────────────────────────────────┐
│ Docker Network                     │
│                                    │
│  Studio ──────▶ Supa-Manager      │
│                      │             │
│                      ▼             │
│                  Database          │
│              (internal only)       │
└────────────────────────────────────┘
```

---

## DNS Resolution

### Internal DNS

Docker provides automatic DNS resolution:

```bash
# From supa-manager container
ping database  # Resolves to database container IP

# From studio container
curl http://supa-manager:8080/health  # Resolves to supa-manager IP
```

### Container Hostnames

Each service has multiple hostnames:

1. **Service name:** `database`, `supa-manager`, `studio`
2. **Container name:** `supabase-manager-database-1`, etc.
3. **Container ID:** `a1b2c3d4e5f6`

**Recommended:** Always use service names for consistency.

---

## Environment-Specific Configuration

### Local Development

**supa-manager/.env:**
```bash
# Use service name for internal communication
DATABASE_URL=postgres://postgres:postgres@database:5432/supabase

# Use localhost for external access
DOMAIN_STUDIO_URL=http://localhost:3000
```

**studio/.env:**
```bash
# Internal (container-to-container)
PLATFORM_PG_META_URL=http://supa-manager:8080/pg

# External (browser-to-host)
NEXT_PUBLIC_API_URL=http://localhost:8080
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

### Production

**supa-manager/.env:**
```bash
# Internal database connection
DATABASE_URL=postgres://postgres:password@database:5432/supabase

# External URLs with domain names
DOMAIN_STUDIO_URL=https://studio.example.com
```

**studio/.env:**
```bash
# Internal
PLATFORM_PG_META_URL=http://supa-manager:8080/pg

# External
NEXT_PUBLIC_API_URL=https://api.example.com
NEXT_PUBLIC_SITE_URL=https://studio.example.com
```

---

## Network Troubleshooting

### Check Network Connectivity

```bash
# List networks
docker network ls

# Inspect network
docker network inspect supabase-manager_default

# Check which containers are connected
docker network inspect supabase-manager_default --format '{{range .Containers}}{{.Name}} {{end}}'
```

### Test Service Communication

```bash
# From host to service
curl http://localhost:8080/health

# From container to container
docker exec supabase-manager-supa-manager-1 curl http://database:5432
docker exec supabase-manager-studio-1 curl http://supa-manager:8080/health
```

### DNS Resolution Issues

```bash
# Test DNS resolution inside container
docker exec supabase-manager-supa-manager-1 nslookup database
docker exec supabase-manager-supa-manager-1 ping -c 3 database

# Check /etc/hosts inside container
docker exec supabase-manager-supa-manager-1 cat /etc/hosts
```

### Port Conflicts

```bash
# Check if port is already in use
sudo lsof -i :3000
sudo lsof -i :8080
sudo lsof -i :5432

# Find which process is using port
sudo netstat -tulpn | grep :3000
```

---

## Custom Network Configuration

### Creating Custom Network

```yaml
# docker-compose.yml
networks:
  frontend:
  backend:

services:
  studio:
    networks:
      - frontend

  supa-manager:
    networks:
      - frontend
      - backend

  database:
    networks:
      - backend
```

This separates frontend from backend services.

### External Network

Connect to existing network:

```yaml
networks:
  existing_network:
    external: true

services:
  supa-manager:
    networks:
      - existing_network
```

---

## Security Considerations

### Exposing Services

**Internal only (no port mapping):**
```yaml
services:
  database:
    # No ports section - only accessible from other containers
```

**External access (with port mapping):**
```yaml
services:
  studio:
    ports:
      - "3000:3000"  # Accessible from host
```

### Binding to Specific Interfaces

**Bind to localhost only:**
```yaml
services:
  studio:
    ports:
      - "127.0.0.1:3000:3000"  # Only local access
```

**Bind to all interfaces:**
```yaml
services:
  studio:
    ports:
      - "0.0.0.0:3000:3000"  # External access allowed
```

### Network Isolation

For production, consider:
- Using separate networks for frontend/backend
- Not exposing database ports externally
- Using firewall rules
- Implementing network policies in Kubernetes

---

## Advanced Networking

### Host Network Mode

Use host network (not recommended for production):

```yaml
services:
  supa-manager:
    network_mode: "host"
```

### macvlan Network

For direct network access:

```yaml
networks:
  macvlan_net:
    driver: macvlan
    driver_opts:
      parent: eth0
```

### IPv6 Support

Enable IPv6:

```yaml
networks:
  default:
    enable_ipv6: true
```

---

## See Also

- [Installation Guide](Installation-Guide) - Setup instructions
- [Configuration Reference](Configuration-Reference) - All configuration options
- [Environment Variables](Environment-Variables) - Environment variable reference
- [Troubleshooting](Troubleshooting) - Common issues
