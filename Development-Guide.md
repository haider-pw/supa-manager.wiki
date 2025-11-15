# Development Guide

This guide will help you set up a development environment for contributing to SupaManager. Whether you're fixing bugs, adding features, or improving documentation, this guide has you covered.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure](#project-structure)
4. [Working with the API](#working-with-the-api)
5. [Working with Studio](#working-with-studio)
6. [Database Development](#database-development)
7. [Testing](#testing)
8. [Code Style and Standards](#code-style-and-standards)
9. [Debugging](#debugging)
10. [Contributing Changes](#contributing-changes)

---

## Prerequisites

### Required Software

- **Go 1.21+** - Backend API development
- **Node.js 18+** - Studio frontend development
- **npm or yarn** - JavaScript package management
- **Docker & Docker Compose** - Running services
- **Git** - Version control
- **PostgreSQL client** (optional but recommended)
- **sqlc** - SQL code generation

### Install Go

```bash
# Download and install Go 1.21 or higher
wget https://go.dev/dl/go1.21.0.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.21.0.linux-amd64.tar.gz

# Add to PATH (add to ~/.bashrc or ~/.zshrc)
export PATH=$PATH:/usr/local/go/bin
export GOPATH=$HOME/go
export PATH=$PATH:$GOPATH/bin

# Verify installation
go version
```

### Install Node.js

```bash
# Using nvm (recommended)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 18
nvm use 18

# Verify installation
node --version
npm --version
```

### Install sqlc

```bash
# Linux
curl -L https://github.com/sqlc-dev/sqlc/releases/download/v1.25.0/sqlc_1.25.0_linux_amd64.tar.gz | tar -xz
sudo mv sqlc /usr/local/bin/

# macOS
brew install sqlc

# Verify installation
sqlc version
```

---

## Development Environment Setup

### 1. Fork and Clone Repository

```bash
# Fork the repository on GitHub first, then:
git clone git@github.com:YOUR_USERNAME/supa-manager.git
cd supa-manager

# Add upstream remote
git remote add upstream git@github.com:haider-pw/supa-manager.git
```

### 2. Start Development Services

```bash
# Start database
docker compose up database -d

# Wait for database to be healthy
docker compose ps database
```

### 3. Set Up API Development Environment

```bash
cd supa-manager

# Copy environment file
cp .env.example .env

# Install Go dependencies
go mod download

# Run database migrations (automatic on first run)
go run main.go
```

The API will start on `http://localhost:8080`.

### 4. Set Up Studio Development Environment

```bash
cd studio

# The studio requires patching Supabase Studio source
# Build the patched version
./build.sh v1.24.04 supa-manager/studio:v1.24.04 .env

# Or run Studio in Docker
docker compose up studio
```

---

## Project Structure

```
supa-manager/
├── supa-manager/          # Main API service (Go)
│   ├── api/              # HTTP handlers
│   │   ├── api.go       # Router setup
│   │   ├── getProfile.go # Individual handlers
│   │   └── ...
│   ├── conf/             # Configuration management
│   ├── database/         # sqlc-generated database code
│   ├── queries/          # SQL query definitions
│   ├── migrations/       # Database migrations
│   ├── utils/            # Shared utilities
│   ├── permissions/      # Authorization logic
│   ├── main.go          # Entry point
│   ├── go.mod           # Go dependencies
│   └── sqlc.yaml        # sqlc configuration
│
├── studio/               # Patched Supabase Studio
│   ├── patches/         # Patch files for Studio
│   ├── build.sh         # Build script
│   ├── patch.sh         # Patch application script
│   └── .env             # Studio configuration
│
├── version-service/      # Container version tracking
│   ├── main.go
│   ├── queries/
│   └── migrations/
│
├── dns-example-service/  # DNS hook service template
│
├── helm/                # Kubernetes deployment
│   └── studio-chart/
│
└── docker-compose.yml    # Local development stack
```

---

## Working with the API

### Running the API Locally

```bash
cd supa-manager

# Run with hot reload (using air - optional)
go install github.com/cosmtrek/air@latest
air

# Or run directly
go run main.go
```

The API will listen on `:8080` by default.

### Adding a New API Endpoint

**1. Define the handler function:**

Create a new file in `api/`:

```go
// api/getExample.go
package api

import (
    "net/http"
    "github.com/gin-gonic/gin"
)

func getExample(c *gin.Context) {
    c.JSON(http.StatusOK, gin.H{
        "message": "Hello from example endpoint",
    })
}
```

**2. Register the route:**

Edit `api/api.go`:

```go
func SetupRouter(queries *database.Queries) *gin.Engine {
    r := gin.Default()

    // ... existing routes ...

    r.GET("/api/example", getExample)

    return r
}
```

**3. Test the endpoint:**

```bash
curl http://localhost:8080/api/example
```

### Working with Database Queries

**1. Define SQL queries in `queries/`:**

```sql
-- queries/example.sql

-- name: GetProjectByRef :one
SELECT * FROM project WHERE project_ref = $1 LIMIT 1;

-- name: ListProjectsByOrg :many
SELECT * FROM project
WHERE organization_id = $1
ORDER BY created_at DESC;
```

**2. Generate Go code:**

```bash
cd supa-manager
sqlc generate
```

This creates type-safe functions in `database/`.

**3. Use in handlers:**

```go
func getProjectByRef(c *gin.Context) {
    ref := c.Param("ref")

    project, err := queries.GetProjectByRef(c.Request.Context(), ref)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": "project not found"})
        return
    }

    c.JSON(http.StatusOK, project)
}
```

### Creating Database Migrations

**1. Create migration file:**

```bash
cd supa-manager/migrations
touch 01_add_project_description.sql
```

**2. Write migration SQL:**

```sql
-- 01_add_project_description.sql
ALTER TABLE project ADD COLUMN description TEXT;
```

**3. Restart the API:**

Migrations are applied automatically on startup.

```bash
# Check migrations were applied
docker exec -it supabase-manager-database-1 psql -U postgres -d supabase -c "SELECT * FROM migrations;"
```

---

## Working with Studio

### Modifying Studio Patches

Studio patches are located in `studio/patches/`.

**1. Apply existing patches:**

```bash
cd studio
./patch.sh v1.24.04
```

**2. Make changes:**

```bash
cd supabase  # Patched Studio source
# Make your changes to the source files
```

**3. Create a new patch:**

```bash
git diff > ../patches/05-my-new-feature.patch
```

**4. Test the build:**

```bash
cd ..
./build.sh v1.24.04 supa-manager/studio:test .env
```

### Studio Environment Variables

Edit `studio/.env`:

```bash
NEXT_PUBLIC_API_URL=http://localhost:8080
NEXT_PUBLIC_SITE_URL=http://localhost:3000
NEXT_PUBLIC_GOTRUE_URL=http://localhost:8080/auth
```

---

## Database Development

### Accessing the Database

```bash
# Using Docker
docker exec -it supabase-manager-database-1 psql -U postgres -d supabase

# Using local psql
psql -h localhost -U postgres -d supabase
```

### Common Development Queries

```sql
-- View all accounts
SELECT id, email, username FROM accounts;

-- View all organizations with member counts
SELECT o.name, COUNT(om.account_id) as members
FROM organizations o
LEFT JOIN organization_membership om ON o.id = om.organization_id
GROUP BY o.id, o.name;

-- View all projects with organization names
SELECT p.project_ref, p.project_name, o.name as org_name, p.status
FROM project p
JOIN organizations o ON p.organization_id = o.id;

-- Clear all data (for testing)
TRUNCATE project, organization_membership, organizations, accounts CASCADE;
```

### Resetting the Database

```bash
# Stop all services
docker compose down

# Remove database volume
docker volume rm supabase-manager_database-data

# Start fresh
docker compose up database -d
```

---

## Testing

### Manual Testing

```bash
# Health check
curl http://localhost:8080/health

# Create account (signup)
curl -X POST http://localhost:8080/auth/v1/signup \
  -H "Content-Type: application/json" \
  -d '{"email": "test@example.com", "password": "password123"}'

# Login
curl -X POST http://localhost:8080/auth/v1/token?grant_type=password \
  -H "Content-Type: application/json" \
  -d '{"email": "test@example.com", "password": "password123"}'
```

### Unit Tests

Currently, no test framework is configured. To add tests:

```bash
cd supa-manager

# Create test file
cat > api/example_test.go << 'EOF'
package api

import (
    "testing"
)

func TestExample(t *testing.T) {
    // Your test here
}
EOF

# Run tests
go test ./...
```

---

## Code Style and Standards

### Go Code Style

Follow standard Go conventions:

```bash
# Format code
go fmt ./...

# Run linter
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
golangci-lint run
```

### SQL Style

- Use lowercase for SQL keywords in queries
- Use snake_case for table and column names
- Add comments for complex queries
- Always use parameterized queries ($1, $2, etc.)

### Git Commit Messages

Follow conventional commits:

```
feat: add project description field
fix: resolve authentication token expiry issue
docs: update installation guide
chore: update dependencies
```

---

## Debugging

### API Debugging

**Enable debug logging:**

```go
// In main.go
gin.SetMode(gin.DebugMode)
```

**Check logs:**

```bash
# Docker logs
docker compose logs -f supa-manager

# Local run logs
go run main.go  # Logs to stdout
```

### Database Debugging

**Enable query logging:**

```bash
# Connect to PostgreSQL
docker exec -it supabase-manager-database-1 psql -U postgres -d supabase

# Enable query logging
ALTER SYSTEM SET log_statement = 'all';
SELECT pg_reload_conf();
```

**View logs:**

```bash
docker compose logs -f database
```

### Studio Debugging

**Check browser console:**
- Open DevTools (F12)
- Look for API request errors
- Check Network tab for failed requests

**Check Studio logs:**

```bash
docker compose logs -f studio
```

---

## Contributing Changes

### Before Submitting

1. **Format your code:**
   ```bash
   go fmt ./...
   ```

2. **Test your changes:**
   ```bash
   go run main.go
   # Test manually or with automated tests
   ```

3. **Update documentation:**
   - Update relevant wiki pages
   - Add comments to complex code
   - Update README if needed

4. **Commit your changes:**
   ```bash
   git add .
   git commit -m "feat: add your feature description"
   ```

5. **Push and create PR:**
   ```bash
   git push origin your-feature-branch
   # Create PR on GitHub
   ```

See [Contributing](Contributing) for detailed contribution guidelines.

---

## Useful Development Commands

```bash
# Restart API after code changes
docker compose restart supa-manager

# Rebuild API image
docker compose up --build supa-manager

# View all logs
docker compose logs -f

# Clear database and start fresh
docker compose down -v && docker compose up -d

# Generate sqlc code
cd supa-manager && sqlc generate

# Run Go tests
go test ./...

# Update Go dependencies
go get -u ./...
go mod tidy
```

---

## Getting Help

- **Discord:** [Harry's Discord](https://discord.gg/4k5HRe6YEp)
- **GitHub Issues:** [Report bugs](https://github.com/haider-pw/supa-manager/issues)
- **Architecture Docs:** [Architecture Overview](Architecture-Overview)
- **API Docs:** [API Reference](API-Reference)

---

## See Also

- [Contributing](Contributing) - Contribution guidelines
- [Code Structure](Code-Structure) - Detailed code organization
- [Running Tests](Running-Tests) - Testing guide
- [Architecture Overview](Architecture-Overview) - System design
