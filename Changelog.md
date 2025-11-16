# Changelog

All notable changes to SupaManager will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Planned Features

- Dynamic Supabase project provisioning (Docker Compose)
- Project lifecycle management (pause/resume/delete)
- Real-time project status monitoring
- Resource usage tracking
- Team member invitation system
- Organization role management
- API key generation for projects
- Project settings management
- Kubernetes deployment support
- Comprehensive test suite
- CI/CD pipeline
- Backup automation
- Monitoring dashboards

See [Roadmap](Roadmap) for detailed plans.

---

## [0.3.0] - 2025-11-16 (Update v4)

### Added

- **New API Endpoints**
  - `GET /projects/:ref/upgrade/status` - Project upgrade eligibility and status
  - `GET /projects/:ref/health` - Health check for all Supabase services
  - `GET /projects/:ref/supervisor` - Supervisor process status
  - `GET /projects/:ref/analytics/endpoints/usage.api-counts` - Analytics usage data
  - `GET /projects/:ref/analytics/endpoints/usage.api-requests-count` - Request count metrics
  - `GET /platform/projects/:ref/analytics/endpoints/*` - Platform analytics endpoints
  - `GET /platform/pg-meta/:ref/types` - PostgreSQL custom types metadata
  - `GET /platform/pg-meta/:ref/publications` - PostgreSQL publications metadata
  - `GET /platform/pg-meta/:ref/tables` - List database tables with columns
  - `POST /platform/pg-meta/:ref/tables` - Create new database tables
  - `PATCH /platform/pg-meta/:ref/tables` - Update table settings (RLS, comments)
  - `DELETE /platform/pg-meta/:ref/tables` - Delete database tables
  - `POST /platform/pg-meta/:ref/columns` - Add columns to tables

- **Documentation**
  - Comprehensive `PROJECT_ROADMAP.md` with 8-phase development plan
  - Security assessment and vulnerability tracking
  - Testing strategy and coverage targets (80%+)
  - Production readiness checklist
  - Timeline estimates (18-25 weeks to full production)

- **Database Schema Enhancements**
  - New migration `01_add_project_infrastructure.sql`
  - Added `docker_compose_path` column for provisioning paths
  - Added `docker_network_name` column for Docker networking
  - Added `postgres_port`, `kong_http_port`, `kong_https_port` for port management
  - Added `anon_key` and `service_role_key` columns for JWT storage
  - Added `provisioned_at` timestamp column

- **JWT Token Generation**
  - Dynamic JWT token generation from project `jwt_secret`
  - Support for `anon` and `service_role` token types
  - 10-year token expiry (Supabase-compatible)
  - Automatic token generation if not stored in database

- **Infrastructure Components**
  - Provisioner package stub for future implementation
  - `utils.GenerateProjectRef()` for URL-friendly project references
  - Proper nullable field handling with pgtype

### Fixed

- **Critical:** JavaScript `.split()` TypeError breaking Studio UI
- **Critical:** API keys showing "a.b.c" placeholder instead of real JWT tokens
- **Security:** Removed hardcoded secrets from repository (15 files with passwords, JWT secrets, API keys)
- **Security:** Added `supa-manager/projects/` to `.gitignore` to prevent future leaks
- Database schema mismatch causing undefined field errors
- Nullable fields returning `null` instead of empty values in JSON
- Missing API endpoints causing 404 errors in Studio
- Build cache issues preventing code updates from being deployed
- Database editor crashes when accessing tables view
- Table creation, update, and deletion now functional (stub implementation)

### Changed

- **Go Version:** Upgraded from 1.21 to 1.24 with automatic toolchain selection
- **Dependencies:** Updated Docker SDK and resolved dependency conflicts
- **Architecture:** Merged Phase 2 provisioning design with interface-based provisioner
- Updated all sqlc-generated queries to include new columns
- Improved error handling for JWT generation
- Enhanced API response consistency
- Updated Docker build process for better layer management
- API now uses `DockerProvisioner` implementation with Phase 2 interface

### Known Issues

- Analytics endpoints return mock/empty data (implementation pending Phase 3)
- pg-meta endpoints return mock/empty responses (actual database operations in Phase 3/4)
- Table and column operations don't persist to actual PostgreSQL databases yet
- Missing pg-meta endpoints: schemas, functions, triggers, policies, roles, etc.
- Zero test coverage - comprehensive testing suite needed (see PROJECT_ROADMAP.md)
- pg-meta endpoints return empty arrays (database connection pending)
- Provisioning is stub implementation only

### Migration Guide

```bash
# Pull update-v4 branch
git pull origin update-v4

# Stop services
docker compose down

# Rebuild and restart (migration runs automatically)
docker compose up -d --build

# Verify Studio UI loads without errors
```

### Breaking Changes

None - this is a backward-compatible update.

---

## [0.2.0] - 2025-11-15

### Added

- Comprehensive wiki documentation
  - Installation Guide
  - First Steps guide
  - Environment Variables reference
  - Database Schema documentation
  - Development Guide
  - CLI Commands reference
  - Docker Networking guide
  - Service Communication docs
  - Code Structure overview
  - Contributing guidelines
  - Deployment guide
  - Monitoring guide
  - Backup & Recovery procedures
  - Running Tests guide
- Wiki moved to separate repository for better GitHub integration

### Changed

- Improved documentation structure
- Updated installation instructions
- Enhanced configuration examples

---

## [0.1.0] - 2025-11-01

### Added

- Initial release of SupaManager
- User authentication and authorization
  - Sign up / Login / Logout
  - JWT token-based authentication
  - Password hashing with bcrypt
- Organization management
  - Create organizations
  - Organization membership
  - Role-based access (owner, member, readonly)
- Project management
  - Create project metadata
  - Project listing and details
  - Organization-based project grouping
- Supabase Studio integration
  - Patched Studio v1.24.04
  - Custom API endpoint configuration
  - Authentication integration
- Management API
  - RESTful API endpoints
  - GoTrue-compatible auth endpoints
  - Platform API endpoints
- Database layer
  - PostgreSQL management database
  - sqlc-generated type-safe queries
  - Automatic migration system
- Services
  - Version service for tracking Supabase component versions
  - DNS hook service template for dynamic DNS management
- Deployment options
  - Docker Compose for local development
  - Helm charts for Kubernetes deployment
- Documentation
  - README with quick start guide
  - Project analysis documentation
  - Supabase architecture documentation
  - Claude.ai code context file

### Known Issues

- Project provisioning not yet implemented (projects created in database only)
- Projects remain in "UNKNOWN" status
- JWT key generation returns placeholder data
- No real-time status monitoring
- Team member invitation not available
- No automated testing suite

---

## [0.0.1] - 2025-10-15

### Added

- Initial project setup
- Basic project structure
- Database schema design
- API framework setup with Gin
- Studio patching system

---

## Version History Summary

| Version | Date | Key Features |
|---------|------|--------------|
| 0.3.0 | 2025-11-16 | Studio UI fixes, JWT generation, new API endpoints |
| 0.2.0 | 2025-11-15 | Comprehensive documentation |
| 0.1.0 | 2025-11-01 | Initial release with core features |
| 0.0.1 | 2025-10-15 | Project initialization |

---

## Migration Guides

### Upgrading from 0.2.0 to 0.3.0

**Important:** This update includes database migrations. Backup your database first!

```bash
# Backup database
docker compose exec database pg_dump -U supamanager supamanager > backup_$(date +%Y%m%d).sql

# Pull latest code
git checkout update-v4  # or merge the PR after approval
git pull

# Stop services
docker compose down

# Rebuild and restart (migration runs automatically)
docker compose up -d --build

# Verify Studio UI loads at http://localhost:3000
# Check that API keys display properly (not "a.b.c")
```

**New columns added:** `docker_compose_path`, `docker_network_name`, `postgres_port`, `kong_http_port`, `kong_https_port`, `anon_key`, `service_role_key`, `provisioned_at`

**Rollback if needed:**
```bash
git checkout main
docker compose down
docker compose up -d --build
# Restore database from backup if necessary
```

### Upgrading from 0.1.0 to 0.2.0

No breaking changes. Simply pull the latest code:

```bash
cd supa-manager
git pull origin main

# No database migrations needed
# Restart services
docker compose down
docker compose up -d
```

---

## Breaking Changes

No breaking changes in current releases.

---

## Deprecations

None currently.

---

## Security Updates

### Current Release

No security vulnerabilities reported.

### Reporting Security Issues

Please report security vulnerabilities to the maintainers via:
- Email: [maintainer email]
- GitHub Security Advisory (preferred)

Do not open public issues for security vulnerabilities.

---

## Contributors

### Core Team

- **Harry Bairstow** ([@TheHarryET](https://twitter.com/TheHarryET)) - Original author and maintainer

### Contributors

- Syed Haider Hassan ([@haider-pw](https://github.com/haider-pw)) - Documentation

Thank you to all contributors who have helped make SupaManager better!

---

## Links

- **Repository:** https://github.com/haider-pw/supa-manager
- **Issues:** https://github.com/haider-pw/supa-manager/issues
- **Discord:** https://discord.gg/4k5HRe6YEp
- **Wiki:** https://github.com/haider-pw/supa-manager/wiki

---

## Release Notes Format

Each release includes:

- **Added** - New features
- **Changed** - Changes to existing functionality
- **Deprecated** - Features that will be removed in future versions
- **Removed** - Features that have been removed
- **Fixed** - Bug fixes
- **Security** - Security vulnerability fixes

---

## Upcoming Releases

### v0.3.0 (Planned)

**Focus:** Project Provisioning

- Docker Compose-based project provisioning
- Service configuration and startup
- Network setup for projects
- Basic project lifecycle (create/start/stop)

**Target:** Q1 2026

### v0.4.0 (Planned)

**Focus:** Project Management

- Full project lifecycle (pause/resume/delete)
- Real-time status monitoring
- Resource usage tracking
- Project settings management

**Target:** Q2 2026

### v1.0.0 (Planned)

**Focus:** Production Ready

- Complete feature set
- Comprehensive testing
- Production documentation
- Performance optimization
- Security hardening

**Target:** Q3 2026

---

## See Also

- [Roadmap](Roadmap) - Detailed feature roadmap
- [Contributing](Contributing) - How to contribute
- [Installation Guide](Installation-Guide) - Getting started

---

**Last Updated:** November 15, 2025
