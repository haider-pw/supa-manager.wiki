# Installation Guide

This comprehensive guide will walk you through installing and configuring SupaManager on your system. For a quick 5-minute setup, see the [Quick Start](Quick-Start) guide instead.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [System Requirements](#system-requirements)
3. [Installation Steps](#installation-steps)
4. [Configuration](#configuration)
5. [Verification](#verification)
6. [Post-Installation](#post-installation)
7. [Troubleshooting](#troubleshooting)
8. [Next Steps](#next-steps)

---

## Prerequisites

Before installing SupaManager, ensure you have the following software installed on your Linux/Ubuntu machine:

### Required Software

#### Docker Engine
SupaManager runs entirely in Docker containers. You need Docker version 20.10 or higher.

**Check if Docker is installed:**
```bash
docker --version
```

**Install Docker if needed:**
```bash
# Update package list
sudo apt-get update

# Install Docker using the official script
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Add your user to the docker group (to run without sudo)
sudo usermod -aG docker $USER

# IMPORTANT: Log out and back in for group changes to take effect
```

**Verify installation:**
```bash
docker --version
docker compose version
```

You should see:
```
Docker version 24.0.0 or higher
Docker Compose version v2.20.0 or higher
```

#### Git
Required for cloning the repository.

**Check if Git is installed:**
```bash
git --version
```

**Install Git if needed:**
```bash
sudo apt-get install git
```

### Optional but Recommended

- **Build tools** (if you plan to modify the Studio UI):
  - Node.js 18+ and npm
  - Build essentials: `sudo apt-get install build-essential`

- **Database client** (for database management):
  - PostgreSQL client: `sudo apt-get install postgresql-client`

---

## System Requirements

### Minimum Requirements

- **CPU:** 2 cores
- **RAM:** 4 GB
- **Disk Space:** 20 GB free
- **OS:** Ubuntu 20.04+, Debian 11+, or any Linux with Docker support

### Recommended Requirements

- **CPU:** 4+ cores
- **RAM:** 8+ GB
- **Disk Space:** 50+ GB (more if hosting multiple Supabase projects)
- **OS:** Ubuntu 22.04 LTS

### Network Requirements

The following ports will be used:

| Port | Service | Purpose |
|------|---------|---------|
| 3000 | Studio UI | Web interface |
| 8080 | API Server | Management API |
| 5432 | PostgreSQL | Management database |

**Ensure these ports are available:**
```bash
sudo lsof -i :3000
sudo lsof -i :8080
sudo lsof -i :5432
```

If any ports are in use, you'll need to stop those services or modify the port mappings in `docker-compose.yml`.

---

## Installation Steps

### Step 1: Clone the Repository

```bash
# Clone the repository
git clone https://github.com/haider-pw/supa-manager.git

# Navigate to the project directory
cd supa-manager

# Verify files
ls -la
```

You should see:
- `docker-compose.yml` - Service orchestration
- `supa-manager/` - Backend API
- `studio/` - Frontend UI
- `version-service/` - Version tracking
- `dns-example-service/` - DNS hook example

### Step 2: Build the Patched Studio Image

SupaManager uses a patched version of Supabase Studio that's configured to work with the management API.

```bash
# Navigate to the studio directory
cd studio

# Review the build script (optional)
cat build.sh

# Build the patched Studio image (this takes 5-10 minutes)
./build.sh v1.24.04 supa-manager/studio:v1.24.04 .env
```

**What this does:**
1. Downloads Supabase Studio v1.24.04 source code
2. Applies patches from `studio/patches/` directory
3. Builds a Next.js production build
4. Creates Docker image tagged as `supa-manager/studio:v1.24.04`

**Build output:**
- You'll see npm install progress
- Next.js build compilation
- Docker image creation

**Verify the image:**
```bash
docker images | grep supa-manager/studio
```

You should see:
```
supa-manager/studio   v1.24.04   <image-id>   <time>   <size>
```

```bash
# Return to project root
cd ..
```

### Step 3: Configure Environment Variables

SupaManager comes with sensible defaults, but you should review and customize the configuration for production use.

#### Backend Configuration (supa-manager/.env)

```bash
# Review the backend configuration
cat supa-manager/.env
```

**Key settings to review:**

```bash
# Database connection (default is fine for development)
DATABASE_URL=postgres://postgres:postgres@database:5432/supabase

# Authentication - CHANGE THESE FOR PRODUCTION
ALLOW_SIGNUP=true                # Set to false to disable public signup
JWT_SECRET=secret                # MUST change for production
ENCRYPTION_SECRET=secret         # MUST change for production

# Project defaults
POSTGRES_DISK_SIZE=10
POSTGRES_DEFAULT_VERSION=14.2
POSTGRES_DOCKER_IMAGE=supabase/postgres

# Domain configuration
DOMAIN_STUDIO_URL=http://localhost:3000
DOMAIN_BASE=supamanager.io

# DNS webhook (for automatic DNS updates)
DOMAIN_DNS_HOOK_URL=http://localhost:8081
DOMAIN_DNS_HOOK_KEY=mysecretkey
```

**For production deployment:**

1. **Generate secure secrets:**
```bash
# Generate JWT secret
openssl rand -base64 32

# Generate encryption secret
openssl rand -base64 32
```

2. **Update supa-manager/.env:**
```bash
JWT_SECRET=<your-generated-jwt-secret>
ENCRYPTION_SECRET=<your-generated-encryption-secret>
```

3. **Change database password:**
Update both `docker-compose.yml` and `supa-manager/.env` with matching passwords.

#### Frontend Configuration (studio/.env)

```bash
# Review the frontend configuration
cat studio/.env
```

Default configuration:
```bash
PLATFORM_PG_META_URL=http://supa-manager:8080/pg
NEXT_PUBLIC_API_URL=http://localhost:8080
NEXT_PUBLIC_SITE_URL=http://localhost:3000
NEXT_PUBLIC_GOTRUE_URL=http://localhost:8080/auth
```

**Note:** These defaults work for local development. For production, update URLs to match your domain.

### Step 4: Review Docker Compose Configuration

```bash
# View the service configuration
cat docker-compose.yml
```

The stack includes:
- **database** - PostgreSQL 14 (management database)
- **supa-manager** - Go API server
- **studio** - Patched Supabase Studio UI

**Optional: Customize ports**

If ports 3000, 8080, or 5432 are in use, edit `docker-compose.yml`:

```yaml
services:
  studio:
    ports:
      - "3001:3000"  # Change external port to 3001
```

### Step 5: Start the Services

```bash
# Start all services in detached mode (background)
docker compose up -d
```

**Alternatively, run in foreground to see logs:**
```bash
docker compose up
```

**Expected output:**
```
[+] Running 3/3
 ✔ Container supabase-manager-database-1      Started
 ✔ Container supabase-manager-supa-manager-1  Started
 ✔ Container supabase-manager-studio-1        Started
```

### Step 6: Wait for Services to Initialize

The database and API need time to initialize (30-60 seconds):

```bash
# Watch service status
watch docker compose ps

# Or check manually
docker compose ps
```

**Healthy state:**
```
NAME                              STATUS
supabase-manager-database-1       Up (healthy)
supabase-manager-supa-manager-1   Up
supabase-manager-studio-1         Up
```

**Monitor logs for initialization:**
```bash
# All logs
docker compose logs -f

# Just API logs (look for "migrations applied")
docker compose logs -f supa-manager
```

You should see:
```
supa-manager-1  | Applied migration: 00_init.sql
supa-manager-1  | Applied migration: 01_add_project_fields.sql
supa-manager-1  | Server listening on :8080
```

---

## Configuration

### Database Configuration

The management database stores:
- User accounts
- Organizations
- Projects
- API keys

**Default credentials:**
```
Host: localhost
Port: 5432
Database: supabase
Username: postgres
Password: postgres
```

**Connect to the database:**
```bash
# Using Docker exec
docker exec -it supabase-manager-database-1 psql -U postgres -d supabase

# Using local psql (if installed)
psql -h localhost -U postgres -d supabase
```

**View tables:**
```sql
\dt
```

You should see:
- `accounts`
- `organizations`
- `organization_membership`
- `projects`
- `migrations`

### Security Configuration

#### Change Default Passwords

**1. Database password:**

Edit `docker-compose.yml`:
```yaml
database:
  environment:
    POSTGRES_PASSWORD: your-secure-password
```

Edit `supa-manager/.env`:
```bash
DATABASE_URL=postgres://postgres:your-secure-password@database:5432/supabase
```

**2. Generate secure secrets:**
```bash
# Generate random secrets
openssl rand -base64 32  # For JWT_SECRET
openssl rand -base64 32  # For ENCRYPTION_SECRET
```

Update `supa-manager/.env` with the generated values.

**3. Restart services:**
```bash
docker compose down
docker compose up -d
```

#### Disable Public Signup

To prevent public user registration:

Edit `supa-manager/.env`:
```bash
ALLOW_SIGNUP=false
```

Create the first admin account before disabling signup.

### Network Configuration

#### Accessing from Remote Machines

By default, services bind to `localhost`. To access from other machines:

**Option 1: Bind to all interfaces**

Edit `docker-compose.yml`:
```yaml
services:
  studio:
    ports:
      - "0.0.0.0:3000:3000"  # Listen on all interfaces
```

**Option 2: Use a reverse proxy (recommended)**

Configure Nginx or Caddy to proxy requests:
```nginx
# Nginx example
server {
    listen 80;
    server_name studio.yourdomain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
    }
}
```

---

## Verification

### Verify Services Are Running

```bash
# Check service status
docker compose ps

# Check service health
docker compose ps --format "table {{.Name}}\t{{.Status}}\t{{.Ports}}"
```

### Verify API Health

```bash
# Health check endpoint
curl http://localhost:8080/health

# Expected response
{"status":"ok"}
```

### Verify Studio UI

1. **Open browser:** http://localhost:3000
2. **You should see:** Supabase Studio login page
3. **Branding:** Should show SupaManager customization

### Verify Database Connection

```bash
# Connect to database
docker exec -it supabase-manager-database-1 psql -U postgres -d supabase

# Check migrations were applied
SELECT * FROM migrations;

# You should see migration records
```

### Verify Logs

Check that services started without errors:

```bash
# All logs
docker compose logs

# Look for errors (should return nothing)
docker compose logs | grep -i error
docker compose logs | grep -i fatal
```

---

## Post-Installation

### Create Your First Account

1. **Navigate to Studio:** http://localhost:3000
2. **Click "Sign Up"**
3. **Enter details:**
   - Email: your-email@example.com
   - Password: secure-password
4. **Click "Sign Up"**
5. **You'll be logged in automatically**

### Create Your First Organization

1. **Click "New Organization"** in the Studio UI
2. **Enter organization details:**
   - Name: My Organization
   - Slug: my-org
3. **Click "Create"**

### Create Your First Project

> **Note:** Project provisioning is not yet implemented. Projects will be created in the database but won't spin up actual Supabase infrastructure.

1. **Select your organization**
2. **Click "New Project"**
3. **Enter project details:**
   - Name: My Project
   - Database password: secure-password
   - Region: (select any)
4. **Click "Create Project"**

The project will be created in the database but won't have running services yet.

### Configure Backup Strategy

**1. Database backups:**
```bash
# Create backup directory
mkdir -p backups

# Backup the management database
docker exec supabase-manager-database-1 pg_dump -U postgres supabase > backups/backup-$(date +%Y%m%d-%H%M%S).sql
```

**2. Automate backups with cron:**
```bash
# Edit crontab
crontab -e

# Add daily backup at 2 AM
0 2 * * * docker exec supabase-manager-database-1 pg_dump -U postgres supabase > /path/to/backups/backup-$(date +\%Y\%m\%d).sql
```

### Set Up Monitoring

**1. Check service health:**
```bash
# Create health check script
cat > check_health.sh << 'EOF'
#!/bin/bash
curl -f http://localhost:8080/health || echo "API is down!"
EOF

chmod +x check_health.sh
```

**2. Monitor logs:**
```bash
# Follow all logs
docker compose logs -f

# Follow specific service
docker compose logs -f supa-manager
```

---

## Troubleshooting

### Port Already in Use

**Error:** `bind: address already in use`

**Solution 1: Find and stop the conflicting service**
```bash
# Find process using port 3000
sudo lsof -i :3000

# Kill the process
sudo kill -9 <PID>
```

**Solution 2: Change the port mapping**
```bash
# Edit docker-compose.yml
# Change "3000:3000" to "3001:3000"
```

### Studio Build Fails

**Error:** `Patches failed to apply`

**Solution:**
```bash
cd studio

# Clean previous build attempts
rm -rf supabase

# Ensure you're using correct version
./build.sh v1.24.04 supa-manager/studio:v1.24.04 .env
```

### Database Won't Start

**Error:** `database container is unhealthy`

**Check logs:**
```bash
docker compose logs database
```

**Common causes:**
1. Port 5432 already in use
2. Insufficient disk space
3. Permission issues with data volume

**Solution:**
```bash
# Stop all services
docker compose down

# Remove volumes and start fresh
docker compose down -v

# Start again
docker compose up -d
```

### API Returns 500 Errors

**Check API logs:**
```bash
docker compose logs supa-manager
```

**Common issues:**
1. Database not connected
2. Migrations not applied
3. Invalid JWT_SECRET

**Solution:**
```bash
# Restart API service
docker compose restart supa-manager

# Check migrations were applied
docker exec -it supabase-manager-database-1 psql -U postgres -d supabase -c "SELECT * FROM migrations;"
```

### Cannot Login to Studio

**Symptoms:**
- Login button does nothing
- 401 errors in browser console

**Check:**
1. API is running: `curl http://localhost:8080/health`
2. CORS is enabled (should be default)
3. Browser console for errors

**Solution:**
```bash
# Check API logs for authentication errors
docker compose logs supa-manager | grep -i auth

# Verify JWT_SECRET is set
docker compose exec supa-manager env | grep JWT_SECRET
```

### Out of Disk Space

**Check disk usage:**
```bash
df -h
docker system df
```

**Clean up Docker:**
```bash
# Remove unused images
docker image prune -a

# Remove unused volumes
docker volume prune

# Remove stopped containers
docker container prune
```

---

## Next Steps

After successful installation:

1. **Read the [Quick Start](Quick-Start) guide** for basic usage
2. **Review [Configuration Reference](Configuration-Reference)** for advanced options
3. **Check [Architecture Overview](Architecture-Overview)** to understand the system
4. **Join [Discord](https://discord.gg/4k5HRe6YEp)** for community support
5. **Read the [Roadmap](Roadmap)** to see what's coming next

### Development Setup

If you want to modify SupaManager:

1. **Install Go 1.21+**
2. **Install Node.js 18+**
3. **Read [Development Guide](Development-Guide)**
4. **Review [Contributing](Contributing) guidelines**

### Production Deployment

For production use:

1. **Review [Deployment](Deployment) guide**
2. **Set up [Monitoring](Monitoring)**
3. **Configure [Backup & Recovery](Backup-Recovery)**
4. **Read [Security Best Practices](#security-configuration)**

---

## Getting Help

If you encounter issues:

1. **Check [Troubleshooting](Troubleshooting) page**
2. **Search [GitHub Issues](https://github.com/haider-pw/supa-manager/issues)**
3. **Ask on [Discord](https://discord.gg/4k5HRe6YEp)**
4. **Read the [FAQ](FAQ)**

---

**Congratulations!** You now have SupaManager installed and running.
