# Database Schema

This page documents the database schema used by SupaManager's management database. This is separate from the Supabase project databases and stores all management-related data.

---

## Table of Contents

1. [Overview](#overview)
2. [Schema Diagram](#schema-diagram)
3. [Tables](#tables)
4. [Relationships](#relationships)
5. [Indexes](#indexes)
6. [Working with the Schema](#working-with-the-schema)

---

## Overview

SupaManager uses a PostgreSQL database to store management data including:

- User accounts and authentication
- Organizations (teams)
- Organization membership and roles
- Project metadata and configuration
- Migration history

**Database Details:**
- **Default Database Name:** `supabase`
- **Schema:** `public`
- **Migration System:** File-based SQL migrations in `supa-manager/migrations/`
- **ORM/Query Builder:** sqlc (type-safe SQL code generation)

---

## Schema Diagram

```
┌─────────────────┐
│   migrations    │
│  (tracking)     │
└─────────────────┘

┌─────────────────┐         ┌──────────────────────┐         ┌─────────────────┐
│    accounts     │────────▶│ organization_        │◀────────│  organizations  │
│   (users)       │         │    membership        │         │    (teams)      │
└─────────────────┘         └──────────────────────┘         └─────────────────┘
                                                                       │
                                                                       │
                                                                       ▼
                                                               ┌─────────────────┐
                                                               │    projects     │
                                                               │  (supabase)     │
                                                               └─────────────────┘
```

---

## Tables

### migrations

Tracks which database migrations have been applied.

**Columns:**

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | text | NO | - | Migration file name (e.g., "00_init.sql") |
| `note` | text | YES | NULL | Optional description of the migration |
| `applied_at` | timestamptz | NO | now() | Timestamp when migration was applied |

**Primary Key:** `id`

**Purpose:**
- Prevents duplicate migration execution
- Tracks migration history
- Enables safe database upgrades

**Example Data:**
```sql
id           | note                  | applied_at
-------------|----------------------|----------------------------
00_init.sql  | Initial schema setup | 2025-11-15 10:30:00+00
```

---

### accounts

Stores user account information and authentication credentials.

**Columns:**

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | serial | NO | auto | Unique account identifier |
| `gotrue_id` | text | NO | gen_random_uuid() | GoTrue-compatible UUID for authentication |
| `email` | text | NO | - | User's email address (login credential) |
| `password_hash` | text | NO | - | Bcrypt-hashed password |
| `username` | text | NO | - | User's username |
| `first_name` | text | YES | NULL | User's first name (optional) |
| `last_name` | text | YES | NULL | User's last name (optional) |
| `created_at` | timestamptz | NO | now() | Account creation timestamp |
| `updated_at` | timestamptz | NO | now() | Last update timestamp |

**Primary Key:** `id`

**Unique Constraints:**
- Email should be unique (not enforced in schema - consider adding)
- GoTrue ID is unique by default (UUID generation)

**Security Notes:**
- Passwords are hashed using bcrypt before storage
- `gotrue_id` is used for JWT token generation and authentication
- Never expose `password_hash` through APIs

**Example Data:**
```sql
id | gotrue_id                              | email              | username
---|----------------------------------------|--------------------|----------
1  | 123e4567-e89b-12d3-a456-426614174000  | user@example.com   | johndoe
```

---

### organizations

Represents teams or organizations that own projects.

**Columns:**

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | serial | NO | auto | Unique organization identifier |
| `slug` | text | NO | gen_random_uuid() | URL-friendly identifier (e.g., "acme-corp") |
| `name` | text | NO | - | Display name for the organization |
| `created_at` | timestamptz | NO | now() | Organization creation timestamp |
| `updated_at` | timestamptz | NO | now() | Last update timestamp |

**Primary Key:** `id`

**Unique Constraints:**
- Slug should be unique (not enforced in schema - consider adding)

**Notes:**
- Organizations can have multiple members (via `organization_membership`)
- Organizations can own multiple projects
- Slug is used in URLs and APIs

**Example Data:**
```sql
id | slug       | name              | created_at
---|------------|-------------------|-----------------------
1  | acme-corp  | Acme Corporation  | 2025-11-15 10:30:00+00
2  | startup-x  | StartupX          | 2025-11-15 11:00:00+00
```

---

### organization_membership

Junction table linking accounts to organizations with roles.

**Columns:**

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `organization_id` | int | NO | - | Foreign key to organizations.id |
| `account_id` | int | NO | - | Foreign key to accounts.id |
| `role` | text | NO | - | User's role in the organization |
| `created_at` | timestamptz | NO | now() | Membership creation timestamp |
| `updated_at` | timestamptz | NO | now() | Last update timestamp |

**Primary Key:** `(organization_id, account_id)` (composite)

**Foreign Keys:**
- `organization_id` → `organizations(id)`
- `account_id` → `accounts(id)`

**Roles:**
The `role` field is a text field that typically contains:
- `owner` - Full organization access
- `member` - Can create and manage projects
- `readonly` - View-only access

> **Note:** Roles are not enforced at the database level. Application logic handles role permissions.

**Example Data:**
```sql
organization_id | account_id | role   | created_at
----------------|------------|--------|-----------------------
1               | 1          | owner  | 2025-11-15 10:30:00+00
1               | 2          | member | 2025-11-15 11:00:00+00
2               | 1          | member | 2025-11-15 11:30:00+00
```

---

### project

Stores Supabase project metadata and configuration.

**Columns:**

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | serial | NO | auto | Unique project identifier |
| `project_ref` | text | NO | - | Short reference ID (e.g., "abc123xyz") |
| `project_name` | text | NO | - | Display name for the project |
| `organization_id` | int | NO | - | Foreign key to organizations.id |
| `status` | text | NO | - | Current project status |
| `cloud_provider` | text | NO | 'k8s' | Infrastructure provider (k8s, docker, etc.) |
| `region` | text | NO | 'mars-1' | Geographic region for the project |
| `jwt_secret` | text | NO | - | JWT secret for the project's auth system |
| `created_at` | timestamptz | NO | now() | Project creation timestamp |
| `updated_at` | timestamptz | NO | now() | Last update timestamp |

**Primary Key:** `id`

**Foreign Keys:**
- `organization_id` → `organizations(id)`

**Status Values:**
- `ACTIVE_HEALTHY` - Project running normally
- `ACTIVE_UNHEALTHY` - Project running with issues
- `PAUSED` - Project paused
- `INACTIVE` - Project stopped
- `COMING_UP` - Project being provisioned
- `UNKNOWN` - Status unknown (current default)

**Notes:**
- `project_ref` is used in project URLs: `https://{project_ref}.{DOMAIN_BASE}`
- `jwt_secret` is encrypted before storage using `ENCRYPTION_SECRET`
- Currently, provisioning is not implemented, so projects remain in `UNKNOWN` status

**Example Data:**
```sql
id | project_ref | project_name | organization_id | status  | region
---|-------------|--------------|-----------------|---------|--------
1  | abc123xyz   | Production   | 1               | UNKNOWN | us-east-1
2  | def456uvw   | Staging      | 1               | UNKNOWN | eu-west-1
```

---

## Relationships

### One-to-Many Relationships

**organizations → projects**
- One organization can have many projects
- Foreign key: `project.organization_id` → `organizations.id`
- Cascade behavior: Not defined (consider adding ON DELETE CASCADE)

### Many-to-Many Relationships

**accounts ↔ organizations** (via organization_membership)
- One account can be a member of many organizations
- One organization can have many members
- Junction table: `organization_membership`
- Composite primary key: `(organization_id, account_id)`

---

## Indexes

### Default Indexes

Primary key columns automatically have unique indexes:
- `migrations.id`
- `accounts.id`
- `organizations.id`
- `organization_membership.(organization_id, account_id)`
- `project.id`

### Recommended Additional Indexes

For better query performance, consider adding:

```sql
-- Unique constraint on email
CREATE UNIQUE INDEX idx_accounts_email ON accounts(email);

-- Unique constraint on organization slug
CREATE UNIQUE INDEX idx_organizations_slug ON organizations(slug);

-- Unique constraint on project reference
CREATE UNIQUE INDEX idx_project_ref ON project(project_ref);

-- Index for looking up projects by organization
CREATE INDEX idx_project_org ON project(organization_id);

-- Index for looking up memberships by account
CREATE INDEX idx_membership_account ON organization_membership(account_id);
```

---

## Working with the Schema

### Viewing the Schema

**Connect to database:**
```bash
# Using Docker
docker exec -it supabase-manager-database-1 psql -U postgres -d supabase

# Using local psql
psql -h localhost -U postgres -d supabase
```

**List all tables:**
```sql
\dt
```

**Describe a table:**
```sql
\d accounts
\d projects
```

**View all data in a table:**
```sql
SELECT * FROM accounts;
SELECT * FROM organizations;
SELECT * FROM projects;
```

### Common Queries

**Find all projects for an organization:**
```sql
SELECT p.project_ref, p.project_name, p.status, p.created_at
FROM project p
WHERE p.organization_id = 1
ORDER BY p.created_at DESC;
```

**Find all organizations a user belongs to:**
```sql
SELECT o.name, o.slug, om.role
FROM organizations o
JOIN organization_membership om ON o.id = om.organization_id
WHERE om.account_id = 1;
```

**Count projects per organization:**
```sql
SELECT o.name, COUNT(p.id) as project_count
FROM organizations o
LEFT JOIN project p ON o.id = p.organization_id
GROUP BY o.id, o.name
ORDER BY project_count DESC;
```

**Find account by email:**
```sql
SELECT id, email, username, created_at
FROM accounts
WHERE email = 'user@example.com';
```

### Migrations

**Check applied migrations:**
```sql
SELECT * FROM migrations ORDER BY applied_at;
```

**Add a new migration:**

1. Create migration file in `supa-manager/migrations/`:
   ```bash
   touch supa-manager/migrations/01_add_indexes.sql
   ```

2. Write SQL migration:
   ```sql
   -- 01_add_indexes.sql
   CREATE UNIQUE INDEX idx_accounts_email ON accounts(email);
   CREATE UNIQUE INDEX idx_organizations_slug ON organizations(slug);
   ```

3. Restart supa-manager service:
   ```bash
   docker compose restart supa-manager
   ```

4. Migration will be automatically applied on startup

### Backup and Restore

**Backup the database:**
```bash
docker exec supabase-manager-database-1 pg_dump -U postgres supabase > backup.sql
```

**Restore from backup:**
```bash
cat backup.sql | docker exec -i supabase-manager-database-1 psql -U postgres supabase
```

**Backup specific table:**
```bash
docker exec supabase-manager-database-1 pg_dump -U postgres -t accounts supabase > accounts_backup.sql
```

---

## Using sqlc

SupaManager uses [sqlc](https://sqlc.dev) to generate type-safe Go code from SQL queries.

### Query Files

SQL queries are defined in `supa-manager/queries/*.sql`:

```sql
-- name: GetAccount :one
SELECT * FROM accounts WHERE id = $1;

-- name: ListOrganizations :many
SELECT * FROM organizations ORDER BY name;

-- name: CreateProject :one
INSERT INTO project (project_ref, project_name, organization_id, status, jwt_secret)
VALUES ($1, $2, $3, $4, $5)
RETURNING *;
```

### Generate Code

```bash
cd supa-manager
sqlc generate
```

This generates type-safe Go functions in `supa-manager/database/`.

### Usage in Code

```go
// Get account by ID
account, err := queries.GetAccount(ctx, accountID)

// List all organizations
orgs, err := queries.ListOrganizations(ctx)

// Create a project
project, err := queries.CreateProject(ctx, CreateProjectParams{
    ProjectRef:     "abc123",
    ProjectName:    "My Project",
    OrganizationID: orgID,
    Status:         "UNKNOWN",
    JwtSecret:      encryptedSecret,
})
```

---

## Security Considerations

### Password Storage
- Never store plaintext passwords
- Use bcrypt hashing (implemented in authentication code)
- Password hashes should never be exposed via API

### Encryption
- `jwt_secret` in projects table should be encrypted
- Use `ENCRYPTION_SECRET` environment variable for encryption
- Consider encrypting other sensitive fields

### Access Control
- Database credentials should be restricted
- Use least-privilege principles
- Consider row-level security for multi-tenant isolation

### SQL Injection Prevention
- Always use parameterized queries (sqlc handles this)
- Never concatenate user input into SQL strings
- Validate and sanitize all inputs

---

## See Also

- [Configuration Reference](Configuration-Reference) - Database configuration options
- [Environment Variables](Environment-Variables) - DATABASE_URL and related settings
- [Development Guide](Development-Guide) - Working with migrations and sqlc
- [Backup & Recovery](Backup-Recovery) - Database backup strategies
