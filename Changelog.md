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
| 0.2.0 | 2025-11-15 | Comprehensive documentation |
| 0.1.0 | 2025-11-01 | Initial release with core features |
| 0.0.1 | 2025-10-15 | Project initialization |

---

## Migration Guides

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
