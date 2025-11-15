# Environment Variables

This page documents all environment variables used by SupaManager services. These variables control the behavior, configuration, and integration of the entire system.

---

## Table of Contents

1. [SupaManager API (supa-manager)](#supamanager-api-supa-manager)
2. [Studio Frontend](#studio-frontend)
3. [Version Service](#version-service)
4. [DNS Hook Service](#dns-hook-service)
5. [Security Best Practices](#security-best-practices)

---

## SupaManager API (supa-manager)

These variables are defined in `supa-manager/.env`.

### Database Configuration

#### `DATABASE_URL`
- **Type:** Connection string
- **Required:** Yes
- **Default:** `postgres://postgres:postgres@localhost:5432/supabase`
- **Description:** PostgreSQL connection string for the management database
- **Format:** `postgres://username:password@host:port/database`
- **Example:**
  ```bash
  DATABASE_URL=postgres://postgres:secure_password@database:5432/supabase
  ```

### Authentication & Security

#### `ALLOW_SIGNUP`
- **Type:** Boolean
- **Required:** No
- **Default:** `true`
- **Description:** Controls whether new users can self-register through the Studio UI
- **Values:**
  - `true` - Anyone can create an account
  - `false` - Only existing users can login (admins must create accounts manually)
- **Production Recommendation:** Set to `false` after creating admin accounts
- **Example:**
  ```bash
  ALLOW_SIGNUP=false
  ```

#### `JWT_SECRET`
- **Type:** String
- **Required:** Yes
- **Default:** `secret` (insecure)
- **Description:** Secret key used to sign and verify JWT authentication tokens
- **Security:** **CRITICAL - Must be changed in production**
- **Generation:**
  ```bash
  openssl rand -base64 32
  ```
- **Example:**
  ```bash
  JWT_SECRET=dGhpc2lzYXNlY3VyZXJhbmRvbXN0cmluZw==
  ```

#### `ENCRYPTION_SECRET`
- **Type:** String
- **Required:** Yes
- **Default:** `secret` (insecure)
- **Description:** Secret key used to encrypt sensitive data in the database (e.g., API keys, credentials)
- **Security:** **CRITICAL - Must be changed in production**
- **Note:** Changing this after data is encrypted will make existing data unreadable
- **Generation:**
  ```bash
  openssl rand -base64 32
  ```
- **Example:**
  ```bash
  ENCRYPTION_SECRET=YW5vdGhlcnNlY3VyZXJhbmRvbWtleQ==
  ```

### Version Service Configuration

#### `SERVICE_VERSION_URL`
- **Type:** URL
- **Required:** No
- **Default:** `https://supamanager.io/updates`
- **Description:** URL of the version service that provides latest Supabase container versions
- **Use Cases:**
  - Use public service for latest versions
  - Host locally for air-gapped environments
  - Point to custom version service
- **Example:**
  ```bash
  # Public service (default)
  SERVICE_VERSION_URL=https://supamanager.io/updates

  # Local service
  SERVICE_VERSION_URL=http://version-service:8081

  # Custom service
  SERVICE_VERSION_URL=https://versions.mycompany.com
  ```

### PostgreSQL Project Defaults

These settings define the default configuration for Supabase projects created through SupaManager.

#### `POSTGRES_DISK_SIZE`
- **Type:** Integer (GB)
- **Required:** No
- **Default:** `10`
- **Description:** Default disk size allocated for each project's PostgreSQL database (in gigabytes)
- **Example:**
  ```bash
  POSTGRES_DISK_SIZE=25
  ```

#### `POSTGRES_DEFAULT_VERSION`
- **Type:** String (version number)
- **Required:** No
- **Default:** `14.2`
- **Description:** Default PostgreSQL version for new projects
- **Format:** Major.Minor version
- **Example:**
  ```bash
  POSTGRES_DEFAULT_VERSION=15.3
  ```

#### `POSTGRES_DOCKER_IMAGE`
- **Type:** String (Docker image name)
- **Required:** No
- **Default:** `supabase/postgres`
- **Description:** Docker image to use for PostgreSQL instances
- **Note:** Should be Supabase's custom PostgreSQL image with extensions
- **Example:**
  ```bash
  # Default Supabase image
  POSTGRES_DOCKER_IMAGE=supabase/postgres

  # Custom registry
  POSTGRES_DOCKER_IMAGE=myregistry.com/supabase/postgres
  ```

### Domain Configuration

#### `DOMAIN_STUDIO_URL`
- **Type:** URL
- **Required:** Yes
- **Default:** `http://localhost:3000`
- **Description:** URL where Supabase Studio is accessible
- **Use Cases:**
  - Development: `http://localhost:3000`
  - Production: `https://studio.yourdomain.com`
- **Example:**
  ```bash
  # Development
  DOMAIN_STUDIO_URL=http://localhost:3000

  # Production
  DOMAIN_STUDIO_URL=https://studio.supamanager.example.com
  ```

#### `DOMAIN_BASE`
- **Type:** Domain name
- **Required:** Yes
- **Default:** `supamanager.io`
- **Description:** Base domain used for project-specific URLs
- **Format:** Projects will be accessible at `https://{project-ref}.{DOMAIN_BASE}`
- **Example:**
  ```bash
  DOMAIN_BASE=supabase.mycompany.com

  # Projects will be:
  # https://abc123.supabase.mycompany.com
  # https://xyz789.supabase.mycompany.com
  ```

### DNS Hook Configuration

#### `DOMAIN_DNS_HOOK_URL`
- **Type:** URL
- **Required:** No
- **Default:** `http://localhost:8081`
- **Description:** URL of the DNS hook service that manages dynamic DNS records
- **Purpose:** Automatically creates/updates DNS records when projects are created/deleted
- **Example:**
  ```bash
  # Local service
  DOMAIN_DNS_HOOK_URL=http://dns-service:8081

  # External service
  DOMAIN_DNS_HOOK_URL=https://dns-hook.mycompany.com
  ```

#### `DOMAIN_DNS_HOOK_KEY`
- **Type:** String
- **Required:** No (if DNS hook is used)
- **Default:** `mysecretkey`
- **Description:** Authentication key for the DNS hook service
- **Security:** Must match the key configured in the DNS hook service
- **Example:**
  ```bash
  DOMAIN_DNS_HOOK_KEY=your-secure-random-key-here
  ```

---

## Studio Frontend

These variables are defined in `studio/.env`.

### API Connection

#### `PLATFORM_PG_META_URL`
- **Type:** URL
- **Required:** Yes
- **Default:** `http://supa-manager:8080/pg`
- **Description:** Internal URL for PostgreSQL metadata API
- **Note:** Uses Docker service name `supa-manager` for container-to-container communication
- **Example:**
  ```bash
  PLATFORM_PG_META_URL=http://supa-manager:8080/pg
  ```

#### `NEXT_PUBLIC_API_URL`
- **Type:** URL
- **Required:** Yes
- **Default:** `http://localhost:8080`
- **Description:** Public-facing SupaManager API URL (used by browser)
- **Example:**
  ```bash
  # Development
  NEXT_PUBLIC_API_URL=http://localhost:8080

  # Production
  NEXT_PUBLIC_API_URL=https://api.supamanager.example.com
  ```

#### `NEXT_PUBLIC_SITE_URL`
- **Type:** URL
- **Required:** Yes
- **Default:** `http://localhost:3000`
- **Description:** Public URL where Studio is accessible
- **Example:**
  ```bash
  # Development
  NEXT_PUBLIC_SITE_URL=http://localhost:3000

  # Production
  NEXT_PUBLIC_SITE_URL=https://studio.supamanager.example.com
  ```

#### `NEXT_PUBLIC_GOTRUE_URL`
- **Type:** URL
- **Required:** Yes
- **Default:** `http://localhost:8080/auth`
- **Description:** URL for authentication endpoints (GoTrue-compatible API)
- **Example:**
  ```bash
  # Development
  NEXT_PUBLIC_GOTRUE_URL=http://localhost:8080/auth

  # Production
  NEXT_PUBLIC_GOTRUE_URL=https://api.supamanager.example.com/auth
  ```

---

## Version Service

These variables are defined in `version-service/.env`.

#### `DATABASE_URL`
- **Type:** Connection string
- **Required:** Yes
- **Description:** PostgreSQL connection string for version data storage
- **Example:**
  ```bash
  DATABASE_URL=postgres://postgres:password@localhost:5432/versions
  ```

#### `PUSHING_ACCOUNTS`
- **Type:** Comma-separated list
- **Required:** Yes
- **Description:** GitHub usernames authorized to push version updates (verified via SSH signature)
- **Example:**
  ```bash
  PUSHING_ACCOUNTS=username1,username2,username3
  ```

#### `LISTEN_ADDRESS`
- **Type:** Host:Port
- **Required:** No
- **Default:** `0.0.0.0:8081`
- **Description:** Address and port for the version service to listen on
- **Example:**
  ```bash
  LISTEN_ADDRESS=0.0.0.0:8081
  ```

---

## DNS Hook Service

These variables are defined in `dns-example-service/.env`.

#### `HOOK_AUTH_KEY`
- **Type:** String
- **Required:** Yes
- **Description:** Authentication key that must match `DOMAIN_DNS_HOOK_KEY` in supa-manager
- **Security:** Use a strong random key
- **Example:**
  ```bash
  HOOK_AUTH_KEY=your-secure-random-key-here
  ```

#### `DNS_PROVIDER`
- **Type:** String
- **Required:** Yes
- **Description:** DNS provider to use (e.g., cloudflare, route53, digitalocean)
- **Example:**
  ```bash
  DNS_PROVIDER=cloudflare
  ```

#### Provider-specific variables
Additional environment variables depend on your DNS provider. See the [dns-example-service README](https://github.com/haider-pw/supa-manager/tree/main/dns-example-service) for details.

---

## Security Best Practices

### Production Checklist

Before deploying to production, ensure you:

- [ ] **Change all default secrets**
  - `JWT_SECRET` - Generate new value
  - `ENCRYPTION_SECRET` - Generate new value
  - `DOMAIN_DNS_HOOK_KEY` - Use strong random key

- [ ] **Change database passwords**
  - Management database password
  - Version service database password

- [ ] **Configure HTTPS**
  - Use TLS certificates for all public endpoints
  - Update URLs to use `https://`

- [ ] **Disable public signup** (if appropriate)
  - Set `ALLOW_SIGNUP=false`

- [ ] **Secure DNS hook service**
  - Use strong authentication key
  - Restrict network access if possible

### Generating Secure Secrets

```bash
# Generate a secure random secret (32 bytes, base64 encoded)
openssl rand -base64 32

# Generate multiple secrets at once
for i in {1..3}; do echo "Secret $i: $(openssl rand -base64 32)"; done
```

### Environment Variable Files

**Development:**
```bash
supa-manager/.env
studio/.env
version-service/.env
dns-example-service/.env
```

**Production:**
- Never commit `.env` files to version control
- Use environment-specific files (`.env.production`, `.env.staging`)
- Consider using secret management tools (HashiCorp Vault, AWS Secrets Manager, etc.)

### Docker Compose Override

For different environments, use Docker Compose override files:

```bash
# Development (default)
docker-compose.yml

# Production overrides
docker-compose.prod.yml

# Usage
docker compose -f docker-compose.yml -f docker-compose.prod.yml up
```

---

## Configuration Examples

### Local Development

**supa-manager/.env:**
```bash
DATABASE_URL=postgres://postgres:postgres@database:5432/supabase
ALLOW_SIGNUP=true
JWT_SECRET=dev-secret-not-for-production
ENCRYPTION_SECRET=dev-secret-not-for-production
SERVICE_VERSION_URL=https://supamanager.io/updates
POSTGRES_DISK_SIZE=10
POSTGRES_DEFAULT_VERSION=14.2
POSTGRES_DOCKER_IMAGE=supabase/postgres
DOMAIN_STUDIO_URL=http://localhost:3000
DOMAIN_BASE=localhost
DOMAIN_DNS_HOOK_URL=http://dns-service:8081
DOMAIN_DNS_HOOK_KEY=dev-hook-key
```

### Production Setup

**supa-manager/.env:**
```bash
DATABASE_URL=postgres://supamgr:SecurePass123!@db.internal:5432/supabase
ALLOW_SIGNUP=false
JWT_SECRET=dGhpc2lzYXNlY3VyZXJhbmRvbXN0cmluZw==
ENCRYPTION_SECRET=YW5vdGhlcnNlY3VyZXJhbmRvbWtleQ==
SERVICE_VERSION_URL=https://versions.mycompany.com
POSTGRES_DISK_SIZE=50
POSTGRES_DEFAULT_VERSION=15.3
POSTGRES_DOCKER_IMAGE=registry.mycompany.com/supabase/postgres
DOMAIN_STUDIO_URL=https://studio.supamanager.mycompany.com
DOMAIN_BASE=supabase.mycompany.com
DOMAIN_DNS_HOOK_URL=https://dns-hook.internal.mycompany.com
DOMAIN_DNS_HOOK_KEY=prod-secure-random-key-abc123xyz789
```

---

## See Also

- [Configuration Reference](Configuration-Reference) - Detailed configuration guide
- [Installation Guide](Installation-Guide) - Setup instructions
- [Deployment](Deployment) - Production deployment guide
- [Troubleshooting](Troubleshooting) - Common configuration issues
