# Lightweight PostgreSQL with Docker on 1GB RAM VPS

This guide is optimized for a **1GB RAM, 1 CPU core** VPS with minimal resource usage. No SSL configuration needed (but basic security is still covered).

---

## 📋 Prerequisites

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update

# Install the Docker packages.
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

---

## 📁 Project Structure

Create a minimal structure:

```bash
mkdir -p ~/postgres-docker/{config,data,backups}
cd ~/postgres-docker
```

---

## ⚙️ PostgreSQL Configuration (Optimized for 1GB RAM)

### Create `config/postgresql.conf`:

```ini
# config/postgresql.conf

# Connection settings
listen_addresses = '*'
port = 5432
max_connections = 50                    # Reduced for low memory

# Memory settings for 1GB RAM
shared_buffers = '256MB'                # 25% of 1GB
effective_cache_size = '512MB'          # 50% of RAM
work_mem = '4MB'                        # Conservative per operation
maintenance_work_mem = '64MB'           # For VACUUM operations

# Storage performance (for HDD or SSD)
effective_io_concurrency = 1            # 1 for HDD, 200 for SSD
random_page_cost = 4.0                  # 1.1 for SSD, 4.0 for HDD

# Write Ahead Log (reduces disk I/O)
wal_buffers = '4MB'
min_wal_size = '80MB'
max_wal_size = '1GB'
checkpoint_completion_target = 0.9
checkpoint_timeout = '15min'            # Longer interval saves resources

# Logging (minimal to save disk I/O)
log_min_duration_statement = 5000       # Log only queries > 5 seconds
log_connections = off                   # Disable to save resources
log_disconnections = off
log_line_prefix = '%t [%p]: '

# Background writer (smooths out writes)
bgwriter_delay = '200ms'
bgwriter_lru_maxpages = 100
bgwriter_lru_multiplier = 2.0

# Vacuum tuning (autovacuum is critical)
autovacuum = on
autovacuum_vacuum_scale_factor = 0.1
autovacuum_analyze_scale_factor = 0.05
autovacuum_naptime = '1min'
autovacuum_vacuum_threshold = 50

# Timeouts
statement_timeout = 0
idle_in_transaction_session_timeout = '5min'  # Clean up stuck connections
```

### Create `config/pg_hba.conf`:

```conf
# config/pg_hba.conf

# TYPE  DATABASE    USER        ADDRESS         METHOD

# Local connections (inside container)
local   all         postgres                    trust
local   all         all                         trust

# Localhost with password (for PgBouncer)
host    all         all         127.0.0.1/32    scram-sha-256
host    all         all         ::1/128         scram-sha-256

# External connections - allow only from your app IP (REPLACE THIS)
# host    all         all         YOUR_APP_SERVER_IP/32    scram-sha-256

# Fallback for development (REMOVE IN PRODUCTION)
host    all         all         0.0.0.0/0               scram-sha-256
```

---

### 🔄 PgBouncer Configuration (Essential for 1GB RAM)

With only 1GB RAM, PgBouncer is **critical**. PostgreSQL would die with 50 concurrent connections (each ~10MB). PgBouncer handles 1000 connections using only ~2MB .

### Create `pgbouncer.ini`:

```ini
# pgbouncer.ini

[databases]
postgres = host=postgres port=5432 dbname=postgres

[pgbouncer]
listen_addr = 0.0.0.0
listen_port = 6432
auth_type = scram-sha-256
auth_file = /etc/pgbouncer/userlist.txt

# Pool settings - CRITICAL for low memory
pool_mode = transaction                 # Must be transaction mode
default_pool_size = 10                  # Connections to Postgres (low!)
max_client_conn = 500                   # Many clients can connect
reserve_pool_size = 2
reserve_pool_timeout = 3

# Server settings - aggressively free idle connections
server_lifetime = 3600
server_idle_timeout = 60                # 1 minute idle timeout
server_connect_timeout = 15
server_check_delay = 30

# Client settings
client_idle_timeout = 600               # Disconnect idle clients

# Logging minimal
log_connections = 0
log_disconnections = 0
log_pooler_errors = 1

# Admin
admin_users = postgres
stats_users = postgres
```

### Create `userlist.txt`:

```txt
"postgres" "your_strong_postgres_password"
"app_user" "your_app_password"
```

---

### 🐳 Docker Compose Configuration

Create `docker-compose.yml`:

```yaml
services:
  postgres:
    image: postgres:16-alpine # Lightweight Alpine image
    container_name: postgres-db
    restart: unless-stopped
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_INITDB_ARGS: '--auth-host=scram-sha-256'
    volumes:
      - ./data:/var/lib/postgresql/data # Persistent storage
      - ./config/postgresql.conf:/etc/postgresql/postgresql.conf:ro
      - ./config/pg_hba.conf:/etc/postgresql/pg_hba.conf:ro
    command: >
      postgres
      -c config_file=/etc/postgresql/postgresql.conf
    ports:
      - '127.0.0.1:5432:5432' # Only local for PgBouncer
    networks:
      - db-network
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U postgres']
      interval: 30s
      timeout: 5s
      retries: 3
    mem_limit: 512m # Hard limit
    mem_reservation: 256m # Reserve this much
    cpu_shares: 512 # Relative CPU weight
    deploy:
      resources:
        limits:
          cpus: '0.8' # Max 80% of 1 core
          memory: 512M

  pgbouncer:
    image: edoburu/pgbouncer:latest # Minimal PgBouncer image
    container_name: postgres-pgbouncer
    restart: unless-stopped
    environment:
      DB_HOST: postgres
      DB_PORT: 5432
      DB_USER: postgres
      DB_PASSWORD: ${POSTGRES_PASSWORD}
      DB_NAME: ${POSTGRES_DB}
      POOL_MODE: transaction
      DEFAULT_POOL_SIZE: 10
      MAX_CLIENT_CONN: 500
    volumes:
      - ./pgbouncer.ini:/etc/pgbouncer/pgbouncer.ini:ro
      - ./userlist.txt:/etc/pgbouncer/userlist.txt:ro
    ports:
      - '0.0.0.0:6432:6432' # Expose to outside
    networks:
      - db-network
    depends_on:
      postgres:
        condition: service_healthy
    mem_limit: 128m
    mem_reservation: 64m
    cpu_shares: 256

  # Optional: Automated backup service
  backup:
    image: postgres:16-alpine
    container_name: postgres-backup
    restart: unless-stopped
    volumes:
      - ./backups:/backups
    environment:
      PGPASSWORD: ${POSTGRES_PASSWORD}
      PGUSER: postgres
      PGHOST: postgres
      PGDATABASE: ${POSTGRES_DB}
    entrypoint: |
      sh -c '
      while true; do
        DATE=$$(date +%Y%m%d_%H%M%S)
        pg_dump -h postgres -U postgres -d $${PGDATABASE} -F c \
          -f /backups/backup_$${DATE}.dump
        # Keep only last 3 days of backups (save space)
        find /backups -name "backup_*.dump" -mtime +3 -delete
        sleep 86400
      done
      '
    networks:
      - db-network
    depends_on:
      - postgres
    mem_limit: 64m
    cpu_shares: 128

networks:
  db-network:
    driver: bridge
```

### Create `.env` file:

```env
POSTGRES_PASSWORD=ChangeThisStrongPassword123!
POSTGRES_DB=myappdb
```

---

### 🚀 Starting the Database

```bash
cd ~/postgres-docker

# Create necessary directories
mkdir -p data backups config

# Ensure proper permissions
chmod 755 data backups

# Start the stack
docker compose up -d

# Check status
docker compose ps
docker compose logs

# Verify PostgreSQL is running
docker exec postgres-db pg_isready -U postgres

# Test PgBouncer connection
docker exec postgres-pgbouncer psql -U postgres -d postgres -c "SELECT 1;"
```

---

### 👤 Creating Application User

```bash
docker exec -it postgres-db psql -U postgres -c "CREATE USER db_user WITH PASSWORD 'YetAnotherStrong123';"
```

```bash
docker exec -it postgres-db psql -U postgres -c "CREATE DATABASE myappdb OWNER db_user;"
```

```bash
docker exec -it postgres-db psql -U postgres -d myappdb -c "GRANT ALL ON SCHEMA public TO db_user; ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON TABLES TO db_user;"
```

Restart PgBouncer:

```bash
docker compose restart pgbouncer
```

---

### 🔥 Firewall Configuration (Basic Security)

Since no SSL, restrict access by IP address:

```bash
# Install UFW
sudo apt install ufw -y

# Allow SSH (IMPORTANT: Do this first)
sudo ufw allow 22/tcp

# Allow PgBouncer ONLY from your application server IP
# REPLACE with your actual app server IP
sudo ufw allow from 123.456.78.90 to any port 6432 proto tcp

# Block all other incoming connections
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Enable firewall
sudo ufw --force enable

# Check rules
sudo ufw status verbose
```

If your application runs on the **same VPS**, skip the firewall step and just bind to localhost:

```yaml
# In docker-compose.yml, change pgbouncer ports:
ports:
  - '127.0.0.1:6432:6432' # Only localhost
```

---

### 📊 Performance Monitoring (Low-Overhead)

Create a simple monitoring script `monitor.sh`:

```bash
#!/bin/bash
# monitor.sh

echo "=== Docker Containers ==="
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.MemUsage}}\t{{.CPUPerc}}"

echo -e "\n=== PostgreSQL Connections ==="
docker exec postgres-db psql -U postgres -c "SELECT count(*) FROM pg_stat_activity;" -t

echo -e "\n=== PgBouncer Pool Status ==="
docker exec postgres-pgbouncer psql -U postgres pgbouncer -c "SHOW POOLS;" 2>/dev/null

echo -e "\n=== Database Size ==="
docker exec postgres-db psql -U postgres -c "SELECT pg_database_size('myappdb')/1024/1024 || ' MB';" -t

echo -e "\n=== Memory Usage ==="
free -h
```

Make it executable:

```bash
chmod +x monitor.sh
```

Run it periodically:

```bash
watch -n 10 ./monitor.sh
```

---

### 🔗 Prisma Connection String

In your **application** (where Prisma runs), use this connection string:

```env
DATABASE_URL="postgresql://app_user:app_password_here@YOUR_VPS_IP:6432/myappdb?pgbouncer=true&connection_limit=5"
```

**Key parameters explained:**

- `pgbouncer=true` - Required for transaction pooling mode
- `connection_limit=5` - Prevents your app from opening too many connections
- Port `6432` (PgBouncer) - NOT port 5432

**In your Prisma schema:**

```prisma
// schema.prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
  previewFeatures = ["driverAdapters"]  // Helps with connection pooling
}
```

**Prisma client configuration:**

```typescript
// lib/prisma.ts
import { PrismaClient } from '@prisma/client';

// Single instance pattern - critical for connection management
const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

export const prisma =
  globalForPrisma.prisma ??
  new PrismaClient({
    log: process.env.NODE_ENV === 'development' ? ['error', 'warn'] : ['error'],
    // This helps with connection limits
    datasources: {
      db: {
        url: process.env.DATABASE_URL
      }
    }
  });

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma;
```

---

### 💾 Backup and Restore

#### Automated Daily Backup (Cron)

Create backup script `backups/backup.sh`:

```bash
#!/bin/bash
# backups/backup.sh

BACKUP_DIR="/home/your_user/postgres-docker/backups"
DATE=$(date +%Y%m%d_%H%M%S)
RETENTION_DAYS=3

cd ~/postgres-docker

# Create backup
docker exec postgres-db pg_dump -U postgres -d myappdb -F c \
  > "$BACKUP_DIR/backup_$DATE.dump"

# Compress to save space
gzip "$BACKUP_DIR/backup_$DATE.dump"

# Remove old backups
find "$BACKUP_DIR" -name "backup_*.dump.gz" -mtime +$RETENTION_DAYS -delete

# Log success
echo "$(date): Backup created backup_$DATE.dump.gz" >> "$BACKUP_DIR/backup.log"
```

Make executable:

```bash
chmod +x backups/backup.sh
```

Add to crontab:

```bash
crontab -e
```

Add this line:

```cron
0 2 * * * /home/your_user/postgres-docker/backups/backup.sh
```

#### Manual Restore

```bash
# Restore from backup
gunzip -c backups/backup_20240101_020000.dump.gz | docker exec -i postgres-db pg_restore -U postgres -d myappdb --clean --if-exists
```

---

### 🛠️ Maintenance Tasks

#### Weekly Vacuum (Cron)

```bash
crontab -e
```

Add:

```cron
# Weekly vacuum every Sunday at 3 AM
0 3 * * 0 docker exec postgres-db psql -U postgres -d myappdb -c "VACUUM ANALYZE;"

# Weekly reindex every Sunday at 4 AM
0 4 * * 0 docker exec postgres-db psql -U postgres -d myappdb -c "REINDEX DATABASE CONCURRENTLY myappdb;"
```

#### Check Database Size

```bash
docker exec postgres-db psql -U postgres -c "
SELECT
  datname,
  pg_size_pretty(pg_database_size(datname)) as size
FROM pg_database
WHERE datname = 'myappdb';
"
```

#### View Active Queries

```bash
docker exec postgres-db psql -U postgres -c "
SELECT
  pid,
  usename,
  application_name,
  state,
  query,
  now() - query_start as duration
FROM pg_stat_activity
WHERE state != 'idle'
ORDER BY duration DESC;
"
```

---

### ⚡ Performance Tuning for 1GB RAM

If you experience performance issues:

#### 1. Reduce `shared_buffers` further (if memory pressure)

```ini
# In config/postgresql.conf
shared_buffers = '128MB'  # Was 256MB
```

#### 2. Reduce PgBouncer pool size

```yaml
# In docker-compose.yml under pgbouncer environment
DEFAULT_POOL_SIZE: 5 # Was 10
```

#### 3. Enable query caching for read-heavy workloads

Add to `postgresql.conf`:

```ini
shared_buffers = '256MB'   # Keep as is
effective_cache_size = '512MB'
```

#### 4. Monitor memory pressure

```bash
# Check container memory usage
docker stats --no-stream

# Check system memory
free -h

# Check swap usage (enable swap if needed)
swapon --show
```

#### 5. Enable swap (if VPS allows)

```bash
# Create 1GB swap file
sudo fallocate -l 1G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# Make permanent
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

---

### 🚨 Troubleshooting

#### Problem: Container crashes with OOM (Out of Memory)

**Solution:** Reduce memory limits in docker-compose.yml:

```yaml
postgres:
  mem_limit: 384m # Reduce from 512m
  mem_reservation: 192m
```

#### Problem: "Connection refused" to PgBouncer

```bash
# Check if PgBouncer is running
docker ps | grep pgbouncer

# Check logs
docker compose logs pgbouncer

# Verify port is listening
netstat -tlnp | grep 6432
```

#### Problem: Prisma connection timeout

```bash
# Increase PgBouncer pool size
DEFAULT_POOL_SIZE: 20  # In docker-compose.yml

# Or check for connection leaks
docker exec postgres-pgbouncer psql -U postgres pgbouncer -c "SHOW CLIENTS;"
```

#### Problem: Database is slow

```bash
# Check for long-running queries
docker exec postgres-db psql -U postgres -c "
SELECT pid, now() - query_start as duration, query
FROM pg_stat_activity
WHERE state = 'active'
ORDER BY duration DESC
LIMIT 5;
"

# Check if autovacuum is running
docker exec postgres-db psql -U postgres -c "SELECT * FROM pg_stat_progress_vacuum;"

# Update statistics manually
docker exec postgres-db psql -U postgres -d myappdb -c "ANALYZE;"
```

#### Problem: Out of disk space (unlimited storage available, but check anyway)

```bash
# Check disk usage
df -h

# Check PostgreSQL data size
docker exec postgres-db du -sh /var/lib/postgresql/data

# Clean old logs
docker exec postgres-db psql -U postgres -c "SELECT pg_logical_emit_message(true, 'cleanup', 'manual cleanup');"

# Vacuum full to reclaim space
docker exec postgres-db psql -U postgres -d myappdb -c "VACUUM FULL;"
```

---

### 📝 Quick Reference Card

| Component  | Port | Internal Access            | External Access         |
| ---------- | ---- | -------------------------- | ----------------------- |
| PostgreSQL | 5432 | Only via Docker network    | None (localhost only)   |
| PgBouncer  | 6432 | Docker network + localhost | Your app server IP only |

| Setting                         | Value | Reason                     |
| ------------------------------- | ----- | -------------------------- |
| `shared_buffers`                | 256MB | 25% of 1GB RAM             |
| `max_connections` (PG)          | 50    | Direct PG connections      |
| `default_pool_size` (PgBouncer) | 10    | Connections to PG          |
| `max_client_conn`               | 500   | Concurrent clients         |
| `work_mem`                      | 4MB   | Conservative per-operation |

| Prisma Setting       | Value        | Why                                 |
| -------------------- | ------------ | ----------------------------------- |
| `pgbouncer=true`     | Required     | Compatible with transaction pooling |
| `connection_limit=5` | Per instance | Prevents connection exhaustion      |

---

### ✅ Final Checklist

- [ ] Created directory structure (`~/postgres-docker/`)
- [ ] Configured `postgresql.conf` with 1GB RAM settings
- [ ] Configured `pg_hba.conf` with app server IP
- [ ] Created `docker-compose.yml` with memory limits
- [ ] Started containers (`docker compose up -d`)
- [ ] Created app user and database
- [ ] Configured firewall (UFW) to allow only app server IP on port 6432
- [ ] Tested connection from application with Prisma
- [ ] Set up automated backups (cron)
- [ ] Scheduled weekly vacuum/reindex
- [ ] Enabled swap for safety (optional)

---

This setup will comfortably run on 1GB RAM with room to spare. The key is using PgBouncer in transaction mode, keeping connection pools small, and monitoring resource usage. For most web applications with < 100 concurrent users, this configuration works perfectly.
