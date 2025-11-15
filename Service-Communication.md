# Service Communication

Understanding how services communicate in SupaManager and the data flow between components.

---

## Overview

SupaManager consists of multiple services that work together:
- **Studio** (Frontend) - User interface
- **Supa-Manager** (Backend) - Management API
- **Database** (PostgreSQL) - Data storage
- **Version Service** (Optional) - Version tracking
- **DNS Hook Service** (Optional) - DNS management

This page explains how these services communicate and exchange data.

---

## Service Communication Diagram

```
┌──────────┐
│ Browser  │
└─────┬────┘
      │
      │ HTTP/HTTPS
      │
      ▼
┌──────────────┐
│    Studio    │
│  (Frontend)  │
└──────┬───────┘
       │
       │ REST API
       │
       ▼
┌──────────────────┐         ┌─────────────────┐
│  Supa-Manager    │────────▶│  Version        │
│  (Backend API)   │  HTTP   │  Service        │
└────────┬─────────┘         └─────────────────┘
         │
         │ PostgreSQL
         │ Protocol
         │
         ▼
   ┌────────────┐             ┌─────────────────┐
   │  Database  │             │  DNS Hook       │
   │ (Postgres) │◀───────────▶│  Service        │
   └────────────┘   HTTP      └─────────────────┘
```

---

## Studio ↔ Supa-Manager Communication

### Authentication Flow

**1. User Login:**

```
Browser → POST /auth/v1/token?grant_type=password
          ├── email: user@example.com
          └── password: ********

Supa-Manager:
  1. Hash and verify password against database
  2. Generate JWT token with gotrue_id
  3. Return access_token and refresh_token

Browser ← {
            "access_token": "eyJ0eXAi...",
            "refresh_token": "...",
            "expires_in": 3600
          }
```

**2. Subsequent Requests:**

```
Browser → GET /platform/profile
          └── Authorization: Bearer eyJ0eXAi...

Supa-Manager:
  1. Verify JWT signature
  2. Extract user ID from token
  3. Fetch user data from database
  4. Return profile

Browser ← {
            "id": "123e4567...",
            "email": "user@example.com",
            ...
          }
```

### API Endpoints Used by Studio

**Authentication:**
- `POST /auth/v1/signup` - User registration
- `POST /auth/v1/token` - Login
- `POST /auth/v1/logout` - Logout
- `GET /auth/v1/user` - Get current user

**Profile:**
- `GET /platform/profile` - Get user profile
- `PATCH /platform/profile` - Update profile

**Organizations:**
- `GET /platform/organizations` - List organizations
- `POST /platform/organizations` - Create organization
- `GET /platform/organizations/:id` - Get organization details
- `PATCH /platform/organizations/:id` - Update organization
- `DELETE /platform/organizations/:id` - Delete organization

**Projects:**
- `GET /platform/projects` - List all projects
- `POST /platform/projects` - Create project
- `GET /platform/projects/:ref` - Get project details
- `PATCH /platform/projects/:ref` - Update project
- `DELETE /platform/projects/:ref` - Delete project
- `GET /platform/projects/:ref/api-keys` - Get API keys

**PostgreSQL Metadata:**
- `GET /pg/*` - PostgreSQL metadata endpoints (proxied to project databases)

### Environment Configuration

**Studio needs two API URLs:**

**1. Internal URL (container-to-container):**
```bash
# studio/.env
PLATFORM_PG_META_URL=http://supa-manager:8080/pg
```

**2. External URL (browser-to-host):**
```bash
# studio/.env
NEXT_PUBLIC_API_URL=http://localhost:8080
NEXT_PUBLIC_GOTRUE_URL=http://localhost:8080/auth
```

### CORS Configuration

Supa-Manager allows all origins by default for Studio integration:

```go
// In api/api.go
router.Use(cors.New(cors.Config{
    AllowAllOrigins: true,
    AllowMethods:    []string{"GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"},
    AllowHeaders:    []string{"Origin", "Content-Type", "Authorization"},
}))
```

---

## Supa-Manager ↔ Database Communication

### Connection

**Connection String:**
```bash
# supa-manager/.env
DATABASE_URL=postgres://postgres:postgres@database:5432/supabase
```

**Connection Pooling:**
- Uses pgx/v5 PostgreSQL driver
- Connection established on startup
- Persistent connection pool maintained

### Query Execution

**Type-safe queries via sqlc:**

```sql
-- queries/accounts.sql
-- name: GetAccountByEmail :one
SELECT * FROM accounts WHERE email = $1 LIMIT 1;
```

**Generated Go code:**
```go
// database/accounts.sql.go
func (q *Queries) GetAccountByEmail(ctx context.Context, email string) (Account, error) {
    // ... generated code
}
```

**Usage in API:**
```go
account, err := queries.GetAccountByEmail(ctx, "user@example.com")
```

### Transactions

For operations requiring multiple queries:

```go
tx, err := db.Begin(ctx)
if err != nil {
    return err
}
defer tx.Rollback(ctx)

// Execute multiple queries
account, err := queries.CreateAccount(ctx, params)
membership, err := queries.CreateMembership(ctx, membershipParams)

// Commit if all succeed
return tx.Commit(ctx)
```

### Migrations

**Automatic migration on startup:**

```go
// In main.go or conf/
func runMigrations(db *pgxpool.Pool) error {
    files, _ := os.ReadDir("migrations")

    for _, file := range files {
        // Check if migration already applied
        applied := checkMigration(db, file.Name())
        if !applied {
            // Read and execute SQL
            sql, _ := os.ReadFile("migrations/" + file.Name())
            db.Exec(context.Background(), string(sql))

            // Record in migrations table
            recordMigration(db, file.Name())
        }
    }
}
```

---

## Supa-Manager ↔ Version Service Communication

### Purpose

Version service provides latest container versions for Supabase services:
- GoTrue (authentication)
- PostgREST (REST API)
- Realtime
- Storage
- Kong (API gateway)
- PostgreSQL

### API Call

**Request:**
```http
GET https://supamanager.io/updates
```

**Response:**
```json
{
  "gotrue": {
    "version": "v2.99.0",
    "image": "supabase/gotrue:v2.99.0"
  },
  "postgrest": {
    "version": "v12.0.1",
    "image": "postgrest/postgrest:v12.0.1"
  },
  ...
}
```

### Configuration

```bash
# supa-manager/.env
SERVICE_VERSION_URL=https://supamanager.io/updates

# Or use local version service
SERVICE_VERSION_URL=http://version-service:8081
```

### Usage in Project Creation

When creating a new project:

```go
func createProject(params CreateProjectParams) {
    // Fetch latest versions
    versions := fetchFromVersionService()

    // Use versions in project configuration
    project := Project{
        GoTrueVersion:    versions.GoTrue,
        PostgRESTVersion: versions.PostgREST,
        ...
    }

    // Provision project with these versions
    provisionProject(project)
}
```

---

## Supa-Manager ↔ DNS Hook Service Communication

### Purpose

DNS hook service automatically manages DNS records when projects are created or deleted.

### Project Creation Flow

**1. Project created:**
```http
POST /platform/projects
{
  "name": "My Project",
  "organization_id": 1
}
```

**2. Supa-Manager generates project ref:**
```
project_ref = "abc123xyz"
```

**3. Supa-Manager calls DNS hook:**
```http
POST http://dns-service:8081/hook
Authorization: Bearer mysecretkey

{
  "action": "create",
  "project_ref": "abc123xyz",
  "domain": "abc123xyz.supamanager.io",
  "target": "10.0.1.50"
}
```

**4. DNS service creates record:**
```
abc123xyz.supamanager.io → 10.0.1.50
```

### Project Deletion Flow

```http
POST http://dns-service:8081/hook
Authorization: Bearer mysecretkey

{
  "action": "delete",
  "project_ref": "abc123xyz",
  "domain": "abc123xyz.supamanager.io"
}
```

### Configuration

**Supa-Manager:**
```bash
DOMAIN_DNS_HOOK_URL=http://dns-service:8081
DOMAIN_DNS_HOOK_KEY=mysecretkey
DOMAIN_BASE=supamanager.io
```

**DNS Hook Service:**
```bash
HOOK_AUTH_KEY=mysecretkey
DNS_PROVIDER=cloudflare
```

### Authentication

DNS hook uses simple bearer token authentication:

```http
Authorization: Bearer mysecretkey
```

The hook service verifies the token matches `HOOK_AUTH_KEY`.

---

## Data Flow Examples

### Creating a Project

```
1. Browser → Studio
   User fills project creation form

2. Studio → Supa-Manager
   POST /platform/projects
   {
     "name": "My Project",
     "organization_id": 1,
     "region": "us-east-1"
   }

3. Supa-Manager → Database
   INSERT INTO project (...)
   VALUES (...)

4. Supa-Manager → Version Service
   GET /updates
   ← Returns latest versions

5. Supa-Manager → DNS Hook
   POST /hook
   {
     "action": "create",
     "project_ref": "abc123",
     ...
   }

6. DNS Hook → DNS Provider API
   Create DNS record

7. Supa-Manager → Database
   UPDATE project SET status = 'ACTIVE'

8. Supa-Manager → Studio
   ← Returns project data

9. Studio → Browser
   ← Displays new project
```

### User Login

```
1. Browser → Studio
   User enters email/password

2. Studio → Supa-Manager
   POST /auth/v1/token?grant_type=password
   {
     "email": "user@example.com",
     "password": "password123"
   }

3. Supa-Manager → Database
   SELECT * FROM accounts
   WHERE email = 'user@example.com'

4. Supa-Manager (internal)
   Verify password hash

5. Supa-Manager (internal)
   Generate JWT token

6. Supa-Manager → Studio
   ← {
       "access_token": "eyJ0eXAi...",
       "refresh_token": "...",
       "expires_in": 3600
     }

7. Studio → Browser
   ← Sets token in local storage

8. Studio → Browser
   ← Redirects to dashboard
```

---

## Security

### Authentication

- JWT tokens for API authentication
- Bearer token for DNS hook authentication
- Password hashing with bcrypt
- Token expiration and refresh

### Encryption

- Sensitive data encrypted at rest
- HTTPS for production deployments
- Database credentials never exposed in APIs

### Authorization

- Role-based access control
- Organization membership checks
- Project ownership validation

---

## See Also

- [Architecture Overview](Architecture-Overview) - System design
- [API Reference](API-Reference) - Complete API documentation
- [Docker Networking](Docker-Networking) - Network configuration
- [Environment Variables](Environment-Variables) - Configuration reference
