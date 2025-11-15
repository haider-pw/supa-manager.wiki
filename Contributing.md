# Contributing to SupaManager

Thank you for your interest in contributing to SupaManager! This guide will help you get started with contributing code, documentation, or other improvements.

---

## Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [Getting Started](#getting-started)
3. [Development Setup](#development-setup)
4. [Making Changes](#making-changes)
5. [Submitting Changes](#submitting-changes)
6. [Contribution Guidelines](#contribution-guidelines)
7. [Community](#community)

---

## Code of Conduct

### Our Pledge

We are committed to providing a welcoming and inspiring community for all.

### Expected Behavior

- Be respectful and inclusive
- Welcome newcomers and help them get started
- Be patient and constructive in feedback
- Focus on what is best for the community

### Unacceptable Behavior

- Harassment, discrimination, or trolling
- Personal attacks or insults
- Publishing others' private information
- Unethical or unprofessional conduct

---

## Getting Started

### Ways to Contribute

- **Code** - Fix bugs, add features, improve performance
- **Documentation** - Improve wiki pages, add examples, fix typos
- **Testing** - Report bugs, test new features, write tests
- **Design** - Improve UI/UX, create graphics, design components
- **Community** - Help others, answer questions, share knowledge

### Finding Issues to Work On

**Good First Issues:**
- Look for issues labeled `good first issue`
- Check the roadmap for upcoming features
- Review open issues for bugs

**Current Priorities:**
1. Project provisioning implementation
2. Testing framework setup
3. Documentation improvements
4. Bug fixes

---

## Development Setup

### Prerequisites

- Go 1.21+
- Node.js 18+
- Docker & Docker Compose
- Git

See the [Development Guide](Development-Guide) for detailed setup instructions.

### Fork and Clone

```bash
# Fork the repository on GitHub first

# Clone your fork
git clone git@github.com:YOUR_USERNAME/supa-manager.git
cd supa-manager

# Add upstream remote
git remote add upstream git@github.com:haider-pw/supa-manager.git

# Create a branch for your changes
git checkout -b feature/my-feature
```

### Start Development Environment

```bash
# Start database
docker compose up database -d

# Run API locally
cd supa-manager
go run main.go

# Or run everything in Docker
docker compose up -d
```

---

## Making Changes

### Branching Strategy

**Branch naming:**
- `feature/description` - New features
- `fix/description` - Bug fixes
- `docs/description` - Documentation updates
- `refactor/description` - Code refactoring
- `test/description` - Test additions

**Examples:**
```bash
git checkout -b feature/project-provisioning
git checkout -b fix/authentication-bug
git checkout -b docs/update-installation-guide
```

### Commit Messages

Follow conventional commits format:

**Format:**
```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types:**
- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation changes
- `style` - Code style changes (formatting, etc.)
- `refactor` - Code refactoring
- `test` - Adding or updating tests
- `chore` - Maintenance tasks

**Examples:**
```bash
git commit -m "feat(api): add project provisioning endpoint"
git commit -m "fix(auth): resolve token expiry issue"
git commit -m "docs(wiki): update installation guide"
git commit -m "test(api): add tests for organization endpoints"
```

**Good commit:**
```
feat(provisioning): implement Docker Compose provisioning

- Add Docker Compose template generation
- Implement service configuration
- Add network setup for projects
- Update project status on successful provisioning

Closes #42
```

### Code Style

**Go:**
```bash
# Format code
go fmt ./...

# Run linter (install first if needed)
golangci-lint run

# Common conventions:
# - Use meaningful variable names
# - Add comments for complex logic
# - Keep functions small and focused
# - Handle errors explicitly
```

**SQL:**
```sql
-- Use lowercase for keywords
-- Use snake_case for identifiers
-- Add comments for complex queries

-- name: GetProjectByRef :one
SELECT * FROM project
WHERE project_ref = $1
LIMIT 1;
```

### Testing Your Changes

```bash
# Run existing tests (when available)
go test ./...

# Test manually
go run main.go

# Test API endpoints
curl http://localhost:8080/health

# Check logs for errors
docker compose logs -f supa-manager
```

---

## Submitting Changes

### Before Submitting

**1. Update from upstream:**
```bash
git fetch upstream
git rebase upstream/main
```

**2. Format and lint:**
```bash
go fmt ./...
golangci-lint run
```

**3. Test your changes:**
```bash
# Run tests
go test ./...

# Manual testing
go run main.go
# Test affected functionality
```

**4. Update documentation:**
- Add/update wiki pages if needed
- Update README.md if relevant
- Add code comments for complex logic

**5. Commit your changes:**
```bash
git add .
git commit -m "feat: add your feature"
```

### Creating a Pull Request

**1. Push your branch:**
```bash
git push origin feature/my-feature
```

**2. Create PR on GitHub:**
- Go to your fork on GitHub
- Click "New Pull Request"
- Select your branch
- Fill in the PR template

**3. PR template:**
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Refactoring

## Testing
How to test these changes

## Checklist
- [ ] Code follows project style
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] No breaking changes (or documented)
```

**4. Wait for review:**
- Maintainers will review your PR
- Address feedback and make changes
- Push updates to the same branch

**5. After approval:**
- PR will be merged by maintainers
- Your changes will be included in the next release

---

## Contribution Guidelines

### API Changes

**Adding new endpoints:**

1. Define handler in `api/`
2. Register route in `api/api.go`
3. Add SQL queries if needed
4. Update API documentation
5. Test thoroughly

**Example structure:**
```go
// api/getExample.go
package api

func getExample(c *gin.Context) {
    // Implementation
}
```

### Database Changes

**Adding migrations:**

1. Create numbered SQL file:
   ```bash
   touch supa-manager/migrations/03_add_feature.sql
   ```

2. Write migration:
   ```sql
   -- Add new column
   ALTER TABLE project ADD COLUMN description TEXT;

   -- Add index
   CREATE INDEX idx_project_description ON project(description);
   ```

3. Test migration:
   ```bash
   # Restart API to run migration
   docker compose restart supa-manager

   # Verify in database
   docker exec -it supabase-manager-database-1 psql -U postgres -d supabase -c "\d project"
   ```

### Documentation Changes

**Wiki updates:**

1. Edit files in `wiki/` directory
2. Use GitHub-flavored Markdown
3. Add links to related pages
4. Test links work correctly

**Code documentation:**
```go
// GetProject retrieves a project by its ID.
// Returns an error if the project doesn't exist.
func GetProject(id int32) (Project, error) {
    // Implementation
}
```

### Studio/Frontend Changes

**Modifying Studio:**

1. Apply patches:
   ```bash
   cd studio
   ./patch.sh v1.24.04
   ```

2. Make changes in `studio/supabase/`

3. Create new patch:
   ```bash
   cd supabase
   git diff > ../patches/05-my-feature.patch
   ```

4. Test build:
   ```bash
   cd ..
   ./build.sh v1.24.04 supa-manager/studio:test .env
   ```

---

## Pull Request Review Process

### Review Timeline

- Initial review: 1-3 days
- Follow-up reviews: 1-2 days
- Simple changes may be merged faster

### Review Criteria

Reviewers will check:
- Code quality and style
- Tests (when applicable)
- Documentation updates
- No breaking changes
- Performance considerations
- Security implications

### Addressing Feedback

```bash
# Make requested changes
git add .
git commit -m "address review feedback"

# Push to same branch
git push origin feature/my-feature

# PR will update automatically
```

---

## Community

### Getting Help

**Discord:**
- Join [Harry's Discord](https://discord.gg/4k5HRe6YEp)
- Ask questions in #development channel
- Share ideas and get feedback

**GitHub Discussions:**
- Ask questions
- Share ideas
- Discuss features

**GitHub Issues:**
- Report bugs
- Request features
- Track progress

### Communication

**Being a good community member:**
- Be responsive to feedback
- Help review others' PRs when you can
- Share knowledge and experience
- Be patient with newcomers

**When asking for help:**
- Provide context and details
- Share relevant code/logs
- Describe what you've tried
- Be respectful of others' time

---

## Recognition

Contributors will be:
- Listed in CONTRIBUTORS.md (coming soon)
- Mentioned in release notes
- Credited in commit messages
- Recognized in the community

---

## License

By contributing to SupaManager, you agree that your contributions will be licensed under the GNU General Public License v3.0.

---

## Additional Resources

- [Development Guide](Development-Guide) - Setup development environment
- [Code Structure](Code-Structure) - Understand the codebase
- [Architecture Overview](Architecture-Overview) - System design
- [Roadmap](Roadmap) - Future plans

---

## Questions?

If you have questions about contributing:
- Ask on [Discord](https://discord.gg/4k5HRe6YEp)
- Open a GitHub Discussion
- Reach out to maintainers

Thank you for contributing to SupaManager! 🎉
