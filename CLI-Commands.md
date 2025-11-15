# CLI Commands

A comprehensive reference of command-line commands used with SupaManager, covering Docker Compose, Docker, database management, and development workflows.

---

## Table of Contents

1. [Docker Compose Commands](#docker-compose-commands)
2. [Docker Commands](#docker-commands)
3. [Database Commands](#database-commands)
4. [Development Commands](#development-commands)
5. [Studio Commands](#studio-commands)
6. [Git Commands](#git-commands)

---

## Docker Compose Commands

### Service Management

```bash
# Start all services in background
docker compose up -d

# Start all services with logs visible
docker compose up

# Start specific service
docker compose up -d database
docker compose up -d supa-manager
docker compose up -d studio

# Stop all services
docker compose down

# Stop and remove volumes (deletes all data)
docker compose down -v

# Restart all services
docker compose restart

# Restart specific service
docker compose restart supa-manager
docker compose restart studio
```

### Service Status and Logs

```bash
# View service status
docker compose ps

# View detailed status
docker compose ps --format "table {{.Name}}\t{{.Status}}\t{{.Ports}}"

# View logs (all services)
docker compose logs

# Follow logs in real-time
docker compose logs -f

# View logs for specific service
docker compose logs supa-manager
docker compose logs -f studio

# View last 100 lines
docker compose logs --tail=100 supa-manager
```

### Building and Updating

```bash
# Rebuild services after code changes
docker compose up --build

# Rebuild specific service
docker compose up --build supa-manager

# Pull latest images
docker compose pull

# Force recreate containers
docker compose up -d --force-recreate
```

### Cleanup

```bash
# Stop and remove containers
docker compose down

# Remove containers, networks, and volumes
docker compose down -v

# Remove containers and orphaned containers
docker compose down --remove-orphans
```

---

## Docker Commands

### Image Management

```bash
# List images
docker images

# List SupaManager images
docker images | grep supa-manager

# Remove image
docker rmi supa-manager/studio:v1.24.04

# Remove unused images
docker image prune

# Remove all unused images (careful!)
docker image prune -a
```

### Container Management

```bash
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# Stop container
docker stop <container-id>

# Start stopped container
docker start <container-id>

# Remove container
docker rm <container-id>

# Remove all stopped containers
docker container prune
```

### Container Execution

```bash
# Execute command in running container
docker exec -it supabase-manager-database-1 bash

# Execute as specific user
docker exec -it --user postgres supabase-manager-database-1 bash

# Execute single command
docker exec supabase-manager-database-1 ls -la /var/lib/postgresql/data
```

### System Information

```bash
# View Docker disk usage
docker system df

# View detailed disk usage
docker system df -v

# Clean up everything (careful!)
docker system prune -a --volumes
```

### Network Management

```bash
# List networks
docker network ls

# Inspect network
docker network inspect supabase-manager_default

# Remove unused networks
docker network prune
```

### Volume Management

```bash
# List volumes
docker volume ls

# Inspect volume
docker volume inspect supabase-manager_database-data

# Remove volume
docker volume rm supabase-manager_database-data

# Remove unused volumes
docker volume prune
```

---

## Database Commands

### Connecting to PostgreSQL

```bash
# Connect using docker exec
docker exec -it supabase-manager-database-1 psql -U postgres -d supabase

# Connect using local psql
psql -h localhost -U postgres -d supabase -W

# Connect with connection string
psql "postgres://postgres:postgres@localhost:5432/supabase"
```

### Database Operations

```bash
# List databases
docker exec -it supabase-manager-database-1 psql -U postgres -c "\l"

# List tables
docker exec -it supabase-manager-database-1 psql -U postgres -d supabase -c "\dt"

# Describe table
docker exec -it supabase-manager-database-1 psql -U postgres -d supabase -c "\d accounts"

# Run SQL query
docker exec -it supabase-manager-database-1 psql -U postgres -d supabase -c "SELECT * FROM accounts;"
```

### Backup and Restore

```bash
# Backup entire database
docker exec supabase-manager-database-1 pg_dump -U postgres supabase > backup.sql

# Backup with timestamp
docker exec supabase-manager-database-1 pg_dump -U postgres supabase > backup-$(date +%Y%m%d-%H%M%S).sql

# Backup specific table
docker exec supabase-manager-database-1 pg_dump -U postgres -t accounts supabase > accounts.sql

# Backup schema only
docker exec supabase-manager-database-1 pg_dump -U postgres --schema-only supabase > schema.sql

# Restore database
cat backup.sql | docker exec -i supabase-manager-database-1 psql -U postgres supabase

# Restore from file
docker exec -i supabase-manager-database-1 psql -U postgres supabase < backup.sql
```

### Database Maintenance

```bash
# Vacuum database
docker exec supabase-manager-database-1 psql -U postgres -d supabase -c "VACUUM;"

# Analyze database
docker exec supabase-manager-database-1 psql -U postgres -d supabase -c "ANALYZE;"

# Check database size
docker exec supabase-manager-database-1 psql -U postgres -c "SELECT pg_size_pretty(pg_database_size('supabase'));"

# Check table sizes
docker exec supabase-manager-database-1 psql -U postgres -d supabase -c "SELECT tablename, pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size FROM pg_tables WHERE schemaname = 'public' ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;"
```

---

## Development Commands

### Go Commands

```bash
# Run API locally
cd supa-manager
go run main.go

# Build binary
go build -o supa-manager

# Install dependencies
go mod download

# Update dependencies
go get -u ./...
go mod tidy

# Format code
go fmt ./...

# Run tests
go test ./...

# Run tests with coverage
go test -cover ./...

# Run linter
golangci-lint run
```

### sqlc Commands

```bash
# Generate database code
cd supa-manager
sqlc generate

# Verify SQL queries
sqlc verify

# Check sqlc version
sqlc version
```

### Node.js/npm Commands

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Run linter
npm run lint

# Format code
npm run format
```

---

## Studio Commands

### Building Studio

```bash
cd studio

# Build patched Studio image
./build.sh v1.24.04 supa-manager/studio:v1.24.04 .env

# Apply patches only (for development)
./patch.sh v1.24.04

# Clean previous builds
rm -rf supabase
```

### Studio Development

```bash
# After patching, run development server
cd studio/supabase
npm install
npm run dev

# Build production
npm run build
```

---

## Git Commands

### Basic Operations

```bash
# Clone repository
git clone git@github.com:haider-pw/supa-manager.git

# Check status
git status

# View diff
git diff

# Stage changes
git add .
git add file.go

# Commit
git commit -m "feat: add new feature"

# Push
git push origin main

# Pull latest changes
git pull origin main
```

### Branch Management

```bash
# Create new branch
git checkout -b feature/my-feature

# Switch branch
git checkout main

# List branches
git branch

# Delete branch
git branch -d feature/my-feature

# Push branch to remote
git push origin feature/my-feature
```

### Viewing History

```bash
# View commit history
git log

# View compact log
git log --oneline

# View file history
git log --follow file.go

# View diff for specific commit
git show <commit-hash>
```

---

## Troubleshooting Commands

### Port Conflicts

```bash
# Check what's using a port (Linux)
sudo lsof -i :3000
sudo lsof -i :8080
sudo lsof -i :5432

# Kill process using port
sudo kill -9 <PID>

# Check port availability (Linux)
netstat -tuln | grep 3000
```

### Disk Space

```bash
# Check disk space
df -h

# Check Docker disk usage
docker system df

# Free up space
docker system prune -a
docker volume prune
```

### Service Health

```bash
# Check API health
curl http://localhost:8080/health

# Check if service is responding
curl -I http://localhost:3000

# Check database connection
docker exec supabase-manager-database-1 pg_isready -U postgres
```

### Reset Everything

```bash
# Nuclear option: remove everything and start fresh
docker compose down -v
docker system prune -a --volumes
docker compose up -d
```

---

## Useful One-Liners

```bash
# Watch service logs
docker compose logs -f supa-manager | grep -i error

# Count records in all tables
docker exec supabase-manager-database-1 psql -U postgres -d supabase -c "SELECT schemaname,relname,n_live_tup FROM pg_stat_user_tables ORDER BY n_live_tup DESC;"

# Find container IP address
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' supabase-manager-supa-manager-1

# Export environment variables from .env
export $(cat supa-manager/.env | xargs)

# Create daily backup (add to cron)
docker exec supabase-manager-database-1 pg_dump -U postgres supabase > ~/backups/supamanager-$(date +\%Y\%m\%d).sql

# Monitor database connections
watch 'docker exec supabase-manager-database-1 psql -U postgres -c "SELECT count(*) FROM pg_stat_activity;"'
```

---

## See Also

- [Installation Guide](Installation-Guide) - Setup instructions
- [Development Guide](Development-Guide) - Development environment setup
- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [Docker Networking](Docker-Networking) - Container networking details
