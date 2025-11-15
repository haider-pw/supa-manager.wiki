# Running Tests

Guide to testing SupaManager - manual testing, automated tests, and testing procedures.

---

## Overview

> **Note:** SupaManager currently does not have a comprehensive test suite. This page documents testing approaches and will be updated as tests are added.

---

## Manual Testing

### API Testing

**Health Check:**

```bash
curl http://localhost:8080/health

# Expected: {"status":"ok"}
```

**Authentication Flow:**

```bash
# 1. Sign up
curl -X POST http://localhost:8080/auth/v1/signup \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "testpassword123"
  }'

# Expected: {"access_token": "...", "user": {...}}

# 2. Login
TOKEN=$(curl -s -X POST "http://localhost:8080/auth/v1/token?grant_type=password" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "testpassword123"
  }' | jq -r '.access_token')

echo "Token: $TOKEN"

# 3. Get profile
curl http://localhost:8080/platform/profile \
  -H "Authorization: Bearer $TOKEN"

# Expected: {"id": "...", "email": "test@example.com", ...}
```

**Organization Operations:**

```bash
# List organizations
curl http://localhost:8080/platform/organizations \
  -H "Authorization: Bearer $TOKEN"

# Create organization
curl -X POST http://localhost:8080/platform/organizations \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test Org",
    "slug": "test-org"
  }'
```

**Project Operations:**

```bash
# List projects
curl http://localhost:8080/platform/projects \
  -H "Authorization: Bearer $TOKEN"

# Create project
curl -X POST http://localhost:8080/platform/projects \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test Project",
    "organization_id": 1,
    "region": "us-east-1"
  }'

# Get project
curl http://localhost:8080/platform/projects/PROJECT_REF \
  -H "Authorization: Bearer $TOKEN"
```

### UI Testing

**Studio Interface:**

1. **Access Studio:**
   - Navigate to http://localhost:3000
   - Verify page loads

2. **Sign Up:**
   - Click "Sign Up"
   - Enter email and password
   - Submit form
   - Verify redirect to dashboard

3. **Create Organization:**
   - Click "New Organization"
   - Enter name and slug
   - Submit
   - Verify organization appears

4. **Create Project:**
   - Select organization
   - Click "New Project"
   - Fill in details
   - Submit
   - Verify project appears in list

5. **Navigation:**
   - Test switching between organizations
   - Test project selection
   - Verify menus work

---

## Automated Testing

### Setting Up Go Tests

**Example test file:**

```go
// supa-manager/api/auth_test.go
package api

import (
    "testing"
    "net/http"
    "net/http/httptest"
    "github.com/gin-gonic/gin"
    "github.com/stretchr/testify/assert"
)

func TestHealthEndpoint(t *testing.T) {
    router := gin.Default()
    router.GET("/health", getHealth)

    w := httptest.NewRecorder()
    req, _ := http.NewRequest("GET", "/health", nil)
    router.ServeHTTP(w, req)

    assert.Equal(t, 200, w.Code)
    assert.Contains(t, w.Body.String(), "ok")
}

func TestSignupEndpoint(t *testing.T) {
    // Test implementation
}
```

**Run tests:**

```bash
cd supa-manager
go test ./...

# With coverage
go test -cover ./...

# Verbose output
go test -v ./...

# Specific package
go test ./api

# Specific test
go test -run TestHealthEndpoint ./api
```

### Integration Tests

**Test script:**

```bash
#!/bin/bash
# test-integration.sh

set -e

API_URL="http://localhost:8080"

echo "1. Testing health endpoint..."
curl -f $API_URL/health || exit 1

echo "2. Testing signup..."
RESPONSE=$(curl -s -X POST $API_URL/auth/v1/signup \
  -H "Content-Type: application/json" \
  -d '{"email": "test@example.com", "password": "testpass123"}')

TOKEN=$(echo $RESPONSE | jq -r '.access_token')

if [ "$TOKEN" = "null" ]; then
    echo "Signup failed"
    exit 1
fi

echo "3. Testing profile..."
curl -f $API_URL/platform/profile \
  -H "Authorization: Bearer $TOKEN" || exit 1

echo "4. Testing organization creation..."
curl -f -X POST $API_URL/platform/organizations \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Test Org", "slug": "test-org"}' || exit 1

echo "All tests passed!"
```

**Run integration tests:**

```bash
chmod +x test-integration.sh
./test-integration.sh
```

---

## Database Testing

### Schema Validation

```bash
# Verify tables exist
docker exec supabase-manager-database-1 psql -U postgres -d supabase -c "\dt"

# Expected tables:
# - migrations
# - accounts
# - organizations
# - organization_membership
# - project

# Check table structure
docker exec supabase-manager-database-1 psql -U postgres -d supabase -c "\d accounts"
```

### Migration Testing

```bash
# Check migrations applied
docker exec supabase-manager-database-1 psql -U postgres -d supabase -c "SELECT * FROM migrations;"

# Test migration on clean database
docker compose down -v
docker compose up database -d
# Wait for database
sleep 10
# Start API (migrations run automatically)
docker compose up supa-manager -d
# Verify migrations
docker compose logs supa-manager | grep migration
```

### Data Integrity Tests

```sql
-- Test foreign key constraints
-- This should fail (no org with id 999)
INSERT INTO project (project_ref, project_name, organization_id, status, jwt_secret)
VALUES ('test', 'Test', 999, 'UNKNOWN', 'secret');

-- Test unique constraints (if added)
-- This should fail if email already exists
INSERT INTO accounts (email, password_hash, username)
VALUES ('existing@example.com', 'hash', 'user');
```

---

## Load Testing

### Using Apache Bench

```bash
# Install Apache Bench
sudo apt-get install apache2-utils

# Test health endpoint
ab -n 1000 -c 10 http://localhost:8080/health

# Test with authentication (save token to file)
ab -n 100 -c 5 -H "Authorization: Bearer $TOKEN" http://localhost:8080/platform/profile
```

### Using k6

**Install k6:**

```bash
sudo gpg -k
sudo gpg --no-default-keyring --keyring /usr/share/keyrings/k6-archive-keyring.gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys C5AD17C747E3415A3642D57D77C6C491D6AC1D69
echo "deb [signed-by=/usr/share/keyrings/k6-archive-keyring.gpg] https://dl.k6.io/deb stable main" | sudo tee /etc/apt/sources.list.d/k6.list
sudo apt-get update
sudo apt-get install k6
```

**Test script:**

```javascript
// load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  vus: 10,
  duration: '30s',
};

export default function () {
  const res = http.get('http://localhost:8080/health');

  check(res, {
    'status is 200': (r) => r.status === 200,
  });

  sleep(1);
}
```

**Run test:**

```bash
k6 run load-test.js
```

---

## End-to-End Testing

### Playwright (Future)

**Setup:**

```bash
npm init playwright@latest
```

**Example test:**

```javascript
// e2e/login.spec.js
import { test, expect } from '@playwright/test';

test('user can login', async ({ page }) => {
  await page.goto('http://localhost:3000');

  await page.fill('[name="email"]', 'test@example.com');
  await page.fill('[name="password"]', 'password123');
  await page.click('button[type="submit"]');

  await expect(page).toHaveURL(/.*dashboard/);
});
```

---

## Test Data Management

### Creating Test Data

```bash
# SQL script to create test data
docker exec -i supabase-manager-database-1 psql -U postgres -d supabase << EOF
-- Create test account
INSERT INTO accounts (email, password_hash, username, gotrue_id)
VALUES (
  'test@example.com',
  '\$2a\$10\$YourBcryptHash',
  'testuser',
  gen_random_uuid()::text
);

-- Create test organization
INSERT INTO organizations (name, slug)
VALUES ('Test Organization', 'test-org');

-- Add membership
INSERT INTO organization_membership (organization_id, account_id, role)
VALUES (1, 1, 'owner');

-- Create test project
INSERT INTO project (
  project_ref,
  project_name,
  organization_id,
  status,
  jwt_secret
) VALUES (
  'testproj123',
  'Test Project',
  1,
  'UNKNOWN',
  'test-secret'
);
EOF
```

### Cleaning Test Data

```bash
# Remove all test data
docker exec -i supabase-manager-database-1 psql -U postgres -d supabase << EOF
TRUNCATE project, organization_membership, organizations, accounts CASCADE;
EOF
```

---

## Continuous Integration

### GitHub Actions (Future)

**.github/workflows/test.yml:**

```yaml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:14
        env:
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: supabase
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v2

      - name: Set up Go
        uses: actions/setup-go@v2
        with:
          go-version: 1.21

      - name: Run tests
        working-directory: ./supa-manager
        env:
          DATABASE_URL: postgres://postgres:postgres@localhost:5432/supabase
        run: go test -v ./...
```

---

## Test Checklist

### Before Release

- [ ] All unit tests pass
- [ ] Integration tests pass
- [ ] Manual API testing complete
- [ ] UI testing complete
- [ ] Database migrations tested
- [ ] Load testing performed
- [ ] Security testing done
- [ ] Documentation updated

---

## Contributing Tests

See [Contributing](Contributing) for guidelines on adding tests.

**Priority areas needing tests:**
1. Authentication endpoints
2. Authorization checks
3. Database queries
4. API endpoints
5. Error handling

---

## See Also

- [Development Guide](Development-Guide) - Development setup
- [Contributing](Contributing) - Contributing guidelines
- [API Reference](API-Reference) - API documentation
- [Troubleshooting](Troubleshooting) - Common issues
