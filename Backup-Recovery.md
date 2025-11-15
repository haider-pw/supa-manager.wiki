# Backup & Recovery

Comprehensive guide to backing up and restoring SupaManager data.

---

## Overview

**What to Back Up:**
- Management database
- Environment configuration
- Docker volumes (if applicable)
- SSL certificates
- Custom patches/modifications

**Not Needed:**
- Docker images (can be rebuilt)
- Application code (in git)
- Temporary files

---

## Database Backup

### Manual Backup

**Full database backup:**

```bash
# Backup to file
docker exec supabase-manager-database-1 pg_dump -U postgres supabase > backup.sql

# Backup with timestamp
docker exec supabase-manager-database-1 pg_dump -U postgres supabase > backup-$(date +%Y%m%d-%H%M%S).sql

# Compressed backup
docker exec supabase-manager-database-1 pg_dump -U postgres supabase | gzip > backup-$(date +%Y%m%d).sql.gz
```

**Schema-only backup:**

```bash
docker exec supabase-manager-database-1 pg_dump -U postgres --schema-only supabase > schema.sql
```

**Data-only backup:**

```bash
docker exec supabase-manager-database-1 pg_dump -U postgres --data-only supabase > data.sql
```

**Specific tables:**

```bash
# Single table
docker exec supabase-manager-database-1 pg_dump -U postgres -t accounts supabase > accounts.sql

# Multiple tables
docker exec supabase-manager-database-1 pg_dump -U postgres -t accounts -t organizations supabase > users-orgs.sql
```

### Automated Backup

**Backup script:**

```bash
#!/bin/bash
# /usr/local/bin/backup-supamanager.sh

BACKUP_DIR="/backups/supamanager"
DATE=$(date +%Y%m%d-%H%M%S)
RETENTION_DAYS=30

# Create backup directory
mkdir -p $BACKUP_DIR

# Database backup
docker exec supabase-manager-database-1 pg_dump -U postgres supabase | gzip > "$BACKUP_DIR/db-$DATE.sql.gz"

# Environment files backup
tar -czf "$BACKUP_DIR/config-$DATE.tar.gz" -C /path/to/supa-manager supa-manager/.env studio/.env

# Remove old backups
find $BACKUP_DIR -name "*.sql.gz" -mtime +$RETENTION_DAYS -delete
find $BACKUP_DIR -name "*.tar.gz" -mtime +$RETENTION_DAYS -delete

echo "Backup completed: $DATE"
```

**Make executable:**

```bash
chmod +x /usr/local/bin/backup-supamanager.sh
```

**Cron job:**

```bash
# Edit crontab
crontab -e

# Daily backup at 2 AM
0 2 * * * /usr/local/bin/backup-supamanager.sh >> /var/log/supamanager-backup.log 2>&1

# Hourly backup
0 * * * * /usr/local/bin/backup-supamanager.sh >> /var/log/supamanager-backup.log 2>&1
```

---

## Database Recovery

### Full Restore

**Stop services first:**

```bash
docker compose down
```

**Start database only:**

```bash
docker compose up database -d

# Wait for database to be ready
sleep 10
```

**Restore database:**

```bash
# From uncompressed backup
cat backup.sql | docker exec -i supabase-manager-database-1 psql -U postgres supabase

# From compressed backup
gunzip -c backup.sql.gz | docker exec -i supabase-manager-database-1 psql -U postgres supabase

# Drop and recreate database first (if needed)
docker exec -i supabase-manager-database-1 psql -U postgres << EOF
DROP DATABASE IF EXISTS supabase;
CREATE DATABASE supabase;
EOF

cat backup.sql | docker exec -i supabase-manager-database-1 psql -U postgres supabase
```

**Start all services:**

```bash
docker compose up -d
```

**Verify restore:**

```bash
# Check tables exist
docker exec supabase-manager-database-1 psql -U postgres -d supabase -c "\dt"

# Check data
docker exec supabase-manager-database-1 psql -U postgres -d supabase -c "SELECT count(*) FROM accounts;"
```

### Partial Restore

**Restore specific tables:**

```bash
# Restore single table
cat accounts.sql | docker exec -i supabase-manager-database-1 psql -U postgres supabase

# Restore with transaction
docker exec -i supabase-manager-database-1 psql -U postgres supabase << EOF
BEGIN;
\i accounts.sql
COMMIT;
EOF
```

---

## Docker Volume Backup

### Backup Volumes

**Database volume:**

```bash
# Stop services
docker compose down

# Backup volume
docker run --rm \
  -v supabase-manager_database-data:/data \
  -v $(pwd):/backup \
  ubuntu tar czf /backup/database-volume-$(date +%Y%m%d).tar.gz -C /data .

# Start services
docker compose up -d
```

### Restore Volumes

```bash
# Stop services
docker compose down

# Remove old volume
docker volume rm supabase-manager_database-data

# Recreate volume
docker volume create supabase-manager_database-data

# Restore data
docker run --rm \
  -v supabase-manager_database-data:/data \
  -v $(pwd):/backup \
  ubuntu tar xzf /backup/database-volume-20251115.tar.gz -C /data

# Start services
docker compose up -d
```

---

## Configuration Backup

### Backup Configuration Files

```bash
# Create backup directory
mkdir -p ~/backups/supamanager/config

# Backup environment files
tar -czf ~/backups/supamanager/config/config-$(date +%Y%m%d).tar.gz \
  supa-manager/.env \
  studio/.env \
  docker-compose.yml \
  docker-compose.prod.yml

# Backup with encryption (optional)
tar -czf - supa-manager/.env studio/.env | openssl enc -aes-256-cbc -salt -out config-encrypted-$(date +%Y%m%d).tar.gz.enc
```

### Restore Configuration

```bash
# Extract configuration
tar -xzf config-20251115.tar.gz

# Decrypt (if encrypted)
openssl enc -aes-256-cbc -d -in config-encrypted-20251115.tar.gz.enc | tar -xzf -
```

---

## Remote Backup

### AWS S3

**Install AWS CLI:**

```bash
sudo apt-get install awscli
aws configure
```

**Backup to S3:**

```bash
#!/bin/bash
# backup-to-s3.sh

BUCKET="s3://your-backup-bucket/supamanager"
DATE=$(date +%Y%m%d)

# Create local backup
docker exec supabase-manager-database-1 pg_dump -U postgres supabase | gzip > /tmp/backup-$DATE.sql.gz

# Upload to S3
aws s3 cp /tmp/backup-$DATE.sql.gz $BUCKET/

# Clean up local file
rm /tmp/backup-$DATE.sql.gz

echo "Backup uploaded to S3: backup-$DATE.sql.gz"
```

**Restore from S3:**

```bash
# Download from S3
aws s3 cp s3://your-backup-bucket/supamanager/backup-20251115.sql.gz .

# Restore database
gunzip -c backup-20251115.sql.gz | docker exec -i supabase-manager-database-1 psql -U postgres supabase
```

### Rsync to Remote Server

```bash
# Backup to remote server
rsync -avz --progress \
  ~/backups/supamanager/ \
  user@backup-server:/backups/supamanager/

# With SSH key
rsync -avz --progress -e "ssh -i ~/.ssh/backup_key" \
  ~/backups/supamanager/ \
  user@backup-server:/backups/supamanager/
```

---

## Point-in-Time Recovery

### Enable WAL Archiving

**Configure PostgreSQL for PITR:**

```sql
-- In PostgreSQL configuration
ALTER SYSTEM SET wal_level = replica;
ALTER SYSTEM SET archive_mode = on;
ALTER SYSTEM SET archive_command = 'test ! -f /archives/%f && cp %p /archives/%f';
SELECT pg_reload_conf();
```

**Base backup:**

```bash
docker exec supabase-manager-database-1 pg_basebackup -U postgres -D /tmp/base-backup -Ft -z -P
```

**Restore to specific time:**

```bash
# 1. Restore base backup
# 2. Copy WAL files
# 3. Create recovery.conf with recovery_target_time
# 4. Start PostgreSQL
```

---

## Disaster Recovery

### Complete System Restore

**1. Prepare new server:**

```bash
# Install Docker
curl -fsSL https://get.docker.com | sudo sh

# Clone repository
git clone https://github.com/haider-pw/supa-manager.git
cd supa-manager
```

**2. Restore configuration:**

```bash
# Copy backup files
scp user@old-server:~/backups/supamanager/config-latest.tar.gz .

# Extract
tar -xzf config-latest.tar.gz
```

**3. Build Studio:**

```bash
cd studio
./build.sh v1.24.04 supa-manager/studio:v1.24.04 .env
cd ..
```

**4. Start services:**

```bash
docker compose up database -d
sleep 10
```

**5. Restore database:**

```bash
# Copy database backup
scp user@old-server:~/backups/supamanager/db-latest.sql.gz .

# Restore
gunzip -c db-latest.sql.gz | docker exec -i supabase-manager-database-1 psql -U postgres supabase
```

**6. Start all services:**

```bash
docker compose up -d
```

**7. Verify:**

```bash
# Check services
docker compose ps

# Test API
curl http://localhost:8080/health

# Test login
# Open http://localhost:3000
```

---

## Backup Verification

### Test Restore Procedure

**Monthly verification:**

```bash
#!/bin/bash
# test-restore.sh

# Create test directory
mkdir -p /tmp/restore-test
cd /tmp/restore-test

# Start test database
docker run -d --name test-postgres -e POSTGRES_PASSWORD=postgres postgres:14

# Restore backup
gunzip -c ~/backups/supamanager/db-latest.sql.gz | docker exec -i test-postgres psql -U postgres

# Verify data
docker exec test-postgres psql -U postgres -c "SELECT count(*) FROM accounts;"

# Cleanup
docker stop test-postgres
docker rm test-postgres
cd ..
rm -rf /tmp/restore-test

echo "Restore test completed successfully"
```

---

## Backup Monitoring

### Check Backup Age

```bash
#!/bin/bash
# check-backup-age.sh

BACKUP_DIR="/backups/supamanager"
MAX_AGE_HOURS=24

LATEST_BACKUP=$(find $BACKUP_DIR -name "*.sql.gz" -type f -printf '%T@ %p\n' | sort -n | tail -1 | cut -f2- -d" ")
BACKUP_AGE=$(($(date +%s) - $(stat -L --format %Y "$LATEST_BACKUP")))
BACKUP_AGE_HOURS=$((BACKUP_AGE / 3600))

if [ $BACKUP_AGE_HOURS -gt $MAX_AGE_HOURS ]; then
    echo "WARNING: Latest backup is $BACKUP_AGE_HOURS hours old!"
    # Send alert
else
    echo "OK: Latest backup is $BACKUP_AGE_HOURS hours old"
fi
```

---

## Backup Best Practices

### Recommendations

- **3-2-1 Rule:**
  - 3 copies of data
  - 2 different media types
  - 1 off-site backup

- **Retention Policy:**
  - Daily backups for 7 days
  - Weekly backups for 4 weeks
  - Monthly backups for 12 months

- **Testing:**
  - Test restore monthly
  - Document procedures
  - Time the restore process

- **Security:**
  - Encrypt sensitive backups
  - Secure backup storage
  - Limit access to backups

- **Monitoring:**
  - Alert on backup failures
  - Check backup age daily
  - Verify backup size

---

## See Also

- [Deployment](Deployment) - Production deployment
- [Monitoring](Monitoring) - System monitoring
- [Database Schema](Database-Schema) - Database structure
- [CLI Commands](CLI-Commands) - Backup commands
