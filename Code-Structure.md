# Code Structure

Detailed overview of the codebase organization, file structure, and key components of SupaManager.

---

## Repository Structure

```
supa-manager/
├── .git/
├── .github/               # GitHub Actions, workflows
├── .gitignore
├── docker-compose.yml     # Local development stack
├── README.md
│
├── supa-manager/          # Main API service (Go)
├── studio/                # Patched Supabase Studio (Next.js)
├── version-service/       # Version tracking service (Go)
├── dns-example-service/   # DNS hook service template (Go)
├── helm/                  # Kubernetes deployment charts
└── wiki/                  # Documentation wiki (separate repo)
```

---

## Supa-Manager API Service

Main backend service written in Go.

### Directory Structure

```
supa-manager/
├── main.go               # Application entry point
├── go.mod                # Go module definition
├── go.sum                # Dependency checksums
├── sqlc.yaml             # sqlc configuration
├── Dockerfile            # Container build definition
├── .env                  # Environment variables (not in git)
├── .env.example          # Environment template
│
├── api/                  # HTTP API handlers
│   ├── api.go           # Router setup, middleware
│   ├── getProfile.go    # GET /platform/profile
│   ├── postSignup.go    # POST /auth/v1/signup
│   ├── postToken.go     # POST /auth/v1/token
│   ├── postPlatformProjects.go
│   └── ...              # One file per endpoint
│
├── conf/                 # Configuration management
│   ├── config.go        # Configuration struct
│   ├── env.go           # Environment variable parsing
│   └── migrations.go    # Migration runner
│
├── database/             # Generated database code (sqlc)
│   ├── db.go            # Database connection
│   ├── models.go        # Generated type definitions
│   ├── accounts.sql.go  # Generated query functions
│   ├── organizations.sql.go
│   └── ...
│
├── queries/              # SQL query definitions
│   ├── accounts.sql     # Account queries
│   ├── organizations.sql
│   ├── projects.sql
│   └── ...
│
├── migrations/           # Database migrations
│   ├── 00_init.sql      # Initial schema
│   └── ...              # Numbered migration files
│
├── utils/                # Shared utilities
│   ├── crypto.go        # Encryption/hashing
│   ├── jwt.go           # JWT token handling
│   └── ...
│
└── permissions/          # Authorization logic
    ├── organization.go  # Organization permissions
    ├── project.go       # Project permissions
    └── ...
```

### Key Files

#### main.go

Application entry point:

```go
func main() {
    // Load configuration
    config := conf.LoadConfig()

    // Connect to database
    db := connectDatabase(config.DatabaseURL)

    // Run migrations
    runMigrations(db)

    // Set up router
    router := api.SetupRouter(db)

    // Start server
    router.Run(":8080")
}
```

#### api/api.go

Router setup and middleware:

```go
func SetupRouter(queries *database.Queries) *gin.Engine {
    r := gin.Default()

    // Middleware
    r.Use(cors.New(corsConfig()))
    r.Use(recoveryMiddleware())

    // Public routes
    r.POST("/auth/v1/signup", postSignup)
    r.POST("/auth/v1/token", postToken)

    // Protected routes (require authentication)
    authorized := r.Group("/platform")
    authorized.Use(authMiddleware())
    {
        authorized.GET("/profile", getProfile)
        authorized.GET("/organizations", getOrganizations)
        authorized.POST("/projects", postProjects)
    }

    return r
}
```

#### api/postPlatformProjects.go

Example endpoint handler:

```go
package api

import (
    "net/http"
    "github.com/gin-gonic/gin"
)

type CreateProjectRequest struct {
    Name           string `json:"name" binding:"required"`
    OrganizationID int    `json:"organization_id" binding:"required"`
    Region         string `json:"region"`
}

func postPlatformProjects(c *gin.Context) {
    // Parse request
    var req CreateProjectRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }

    // Get authenticated user
    userID := c.GetInt("user_id")

    // Check permissions
    if !hasOrgAccess(userID, req.OrganizationID) {
        c.JSON(http.StatusForbidden, gin.H{"error": "no access"})
        return
    }

    // Create project
    project, err := queries.CreateProject(c.Request.Context(), CreateProjectParams{
        ProjectName:    req.Name,
        OrganizationID: req.OrganizationID,
        // ...
    })

    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": "failed to create"})
        return
    }

    c.JSON(http.StatusOK, project)
}
```

### Database Layer (sqlc)

#### Query Definition

```sql
-- queries/projects.sql

-- name: GetProject :one
SELECT * FROM project WHERE id = $1 LIMIT 1;

-- name: GetProjectByRef :one
SELECT * FROM project WHERE project_ref = $1 LIMIT 1;

-- name: ListProjectsByOrg :many
SELECT * FROM project
WHERE organization_id = $1
ORDER BY created_at DESC;

-- name: CreateProject :one
INSERT INTO project (
    project_ref,
    project_name,
    organization_id,
    status,
    jwt_secret
) VALUES (
    $1, $2, $3, $4, $5
)
RETURNING *;

-- name: UpdateProjectStatus :exec
UPDATE project
SET status = $2, updated_at = now()
WHERE id = $1;

-- name: DeleteProject :exec
DELETE FROM project WHERE id = $1;
```

#### Generated Code

```go
// database/projects.sql.go (generated)

type Project struct {
    ID             int32
    ProjectRef     string
    ProjectName    string
    OrganizationID int32
    Status         string
    CloudProvider  string
    Region         string
    JwtSecret      string
    CreatedAt      time.Time
    UpdatedAt      time.Time
}

func (q *Queries) GetProject(ctx context.Context, id int32) (Project, error) {
    // ... generated implementation
}

func (q *Queries) CreateProject(ctx context.Context, arg CreateProjectParams) (Project, error) {
    // ... generated implementation
}
```

---

## Studio Frontend

Patched version of Supabase Studio (Next.js/React).

### Directory Structure

```
studio/
├── build.sh              # Build patched Docker image
├── patch.sh              # Apply patches to Studio
├── .env                  # Configuration
├── .env.example
│
├── patches/              # Patch files
│   ├── 01-api-urls.patch
│   ├── 02-auth.patch
│   ├── 03-branding.patch
│   └── ...
│
└── supabase/            # Patched Studio source (gitignored)
    ├── apps/
    │   └── studio/
    │       ├── pages/
    │       ├── components/
    │       ├── lib/
    │       └── ...
    └── package.json
```

### Patch System

**1. Patches are applied in order:**

```bash
./patch.sh v1.24.04

# Downloads Supabase Studio v1.24.04
# Applies patches in order:
#   - 01-api-urls.patch
#   - 02-auth.patch
#   - 03-branding.patch
```

**2. Patches modify Studio to work with supa-manager:**

- Change API endpoints
- Update authentication flow
- Customize branding
- Remove cloud-specific features

---

## Version Service

Tracks and distributes Supabase container versions.

### Directory Structure

```
version-service/
├── main.go              # Entry point
├── go.mod
├── sqlc.yaml
│
├── queries/             # SQL queries
│   └── versions.sql
│
├── migrations/          # Database schema
│   └── 00_init.sql
│
└── database/            # Generated code
    └── ...
```

### Key Endpoints

- `GET /updates` - Get latest versions
- `POST /updates` - Push new versions (authenticated)

---

## DNS Example Service

Template for DNS hook service.

### Directory Structure

```
dns-example-service/
├── main.go              # HTTP server
├── handler.go           # Hook handler
├── providers/           # DNS provider integrations
│   ├── cloudflare.go
│   ├── route53.go
│   └── digitalocean.go
└── .env.example
```

### Integration Points

**Receives webhooks from supa-manager:**

```json
{
  "action": "create",
  "project_ref": "abc123",
  "domain": "abc123.example.com",
  "target": "10.0.1.50"
}
```

**Creates DNS records:**
- A record: `abc123.example.com` → `10.0.1.50`
- CNAME for wildcard: `*.abc123.example.com` → `abc123.example.com`

---

## Helm Charts

Kubernetes deployment configuration.

### Directory Structure

```
helm/
└── studio-chart/
    ├── Chart.yaml           # Chart metadata
    ├── values.yaml          # Default values
    ├── templates/
    │   ├── deployment.yaml  # Deployments
    │   ├── service.yaml     # Services
    │   ├── ingress.yaml     # Ingress rules
    │   ├── configmap.yaml   # ConfigMaps
    │   └── secret.yaml      # Secrets
    └── README.md
```

### Deployment Resources

- **Studio deployment** - Frontend UI
- **Supa-manager deployment** - Backend API
- **Version service deployment**
- **DNS service deployment**
- **PostgreSQL StatefulSet** - Database
- **Container registry** - For Studio images

---

## Code Organization Patterns

### API Handler Pattern

Each endpoint gets its own file:

```
api/
├── getProfile.go           # GET /platform/profile
├── patchProfile.go         # PATCH /platform/profile
├── getOrganizations.go     # GET /platform/organizations
├── postOrganizations.go    # POST /platform/organizations
└── ...
```

**Naming convention:**
- `{method}{Path}.go`
- Example: `postPlatformProjects.go` for `POST /platform/projects`

### Database Query Pattern

SQL queries defined separately from code:

```
queries/accounts.sql    → database/accounts.sql.go
queries/organizations.sql → database/organizations.sql.go
queries/projects.sql    → database/projects.sql.go
```

### Migration Pattern

Numbered SQL files:

```
migrations/
├── 00_init.sql           # Initial schema
├── 01_add_field.sql      # Add new field
├── 02_create_index.sql   # Add index
└── ...
```

---

## Development Workflow

### Adding a New Feature

**1. Database changes (if needed):**
```sql
-- migrations/03_add_feature.sql
ALTER TABLE project ADD COLUMN new_field TEXT;
```

**2. Update queries:**
```sql
-- queries/projects.sql
-- name: UpdateNewField :exec
UPDATE project SET new_field = $2 WHERE id = $1;
```

**3. Generate code:**
```bash
sqlc generate
```

**4. Implement handler:**
```go
// api/patchProjectFeature.go
func patchProjectFeature(c *gin.Context) {
    // Implementation
}
```

**5. Register route:**
```go
// api/api.go
r.PATCH("/platform/projects/:ref/feature", patchProjectFeature)
```

---

## See Also

- [Development Guide](Development-Guide) - Setup development environment
- [API Reference](API-Reference) - API documentation
- [Database Schema](Database-Schema) - Database structure
- [Contributing](Contributing) - Contribution guidelines
