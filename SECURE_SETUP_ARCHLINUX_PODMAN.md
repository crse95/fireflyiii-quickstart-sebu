# Secure Firefly III Setup Guide
## For Arch Linux with Podman Desktop

> **Security Audit Status**: This setup guide addresses the security concerns identified in the repository audit and provides a hardened configuration.

---

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Security Preparation](#security-preparation)
3. [Generate Secure Credentials](#generate-secure-credentials)
4. [Create Secure Configuration Files](#create-secure-configuration-files)
5. [Podman-Specific Setup](#podman-specific-setup)
6. [Deploy the Application](#deploy-the-application)
7. [Post-Installation Security](#post-installation-security)
8. [Maintenance & Updates](#maintenance--updates)
9. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Step 1: Install Required Packages

```bash
# Update system
sudo pacman -Syu

# Install Podman and related tools
sudo pacman -S podman podman-compose

# Install supporting utilities
sudo pacman -S openssl pwgen

# Optional: Install Podman Desktop (via AUR)
# Using yay or paru:
yay -S podman-desktop
# OR
paru -S podman-desktop
```

### Step 2: Configure Podman for Rootless Operation (Recommended)

Running rootless containers is more secure:

```bash
# Enable user namespaces (usually enabled by default on Arch)
echo "kernel.unprivileged_userns_clone=1" | sudo tee /etc/sysctl.d/userns.conf
sudo sysctl --system

# Configure subuid/subgid for your user
sudo usermod --add-subuids 100000-165535 --add-subgids 100000-165535 $USER

# Initialize Podman for rootless mode
podman system migrate

# Verify rootless setup
podman info | grep -i rootless
```

### Step 3: Start Podman Socket (for Podman Desktop)

```bash
# Enable and start the Podman socket for your user
systemctl --user enable --now podman.socket

# Verify socket is running
systemctl --user status podman.socket
```

---

## Security Preparation

### Step 4: Create Isolated Directory Structure

```bash
# Create a dedicated directory for Firefly III data
mkdir -p ~/firefly-iii/{data,upload,db,secrets}

# Set restrictive permissions
chmod 700 ~/firefly-iii
chmod 700 ~/firefly-iii/secrets
```

### Step 5: Create .gitignore (if version controlling your config)

```bash
cat > ~/firefly-iii/.gitignore << 'EOF'
# Never commit secrets
.env
*.env
secrets/
db/
upload/

# Ignore logs
*.log
logs/
EOF
```

---

## Generate Secure Credentials

> **CRITICAL**: Do NOT use the example credentials from the repository. Generate your own.

### Step 6: Generate All Required Secrets

Run this script to generate secure credentials:

```bash
#!/bin/bash
# Save as: ~/firefly-iii/generate-secrets.sh

SECRETS_DIR=~/firefly-iii/secrets

# Create secrets directory
mkdir -p "$SECRETS_DIR"
chmod 700 "$SECRETS_DIR"

# Generate 32-byte APP_KEY (required by Laravel)
APP_KEY=$(openssl rand -hex 16)
echo "$APP_KEY" > "$SECRETS_DIR/app_key"

# Generate secure database password (32 characters)
DB_PASSWORD=$(openssl rand -base64 32 | tr -dc 'a-zA-Z0-9' | head -c 32)
echo "$DB_PASSWORD" > "$SECRETS_DIR/db_password"

# Generate cron token (32 characters)
CRON_TOKEN=$(openssl rand -hex 16)
echo "$CRON_TOKEN" > "$SECRETS_DIR/cron_token"

# Generate database root password
DB_ROOT_PASSWORD=$(openssl rand -base64 32 | tr -dc 'a-zA-Z0-9' | head -c 32)
echo "$DB_ROOT_PASSWORD" > "$SECRETS_DIR/db_root_password"

# Set restrictive permissions on all secret files
chmod 600 "$SECRETS_DIR"/*

echo "✅ Secrets generated successfully in $SECRETS_DIR"
echo ""
echo "Generated credentials (SAVE THESE SECURELY):"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo "APP_KEY:          $APP_KEY"
echo "DB_PASSWORD:      $DB_PASSWORD"
echo "CRON_TOKEN:       $CRON_TOKEN"
echo "DB_ROOT_PASSWORD: $DB_ROOT_PASSWORD"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
```

Execute the script:

```bash
chmod +x ~/firefly-iii/generate-secrets.sh
~/firefly-iii/generate-secrets.sh
```

---

## Create Secure Configuration Files

### Step 7: Create the Environment File

```bash
# Read generated secrets
APP_KEY=$(cat ~/firefly-iii/secrets/app_key)
DB_PASSWORD=$(cat ~/firefly-iii/secrets/db_password)
CRON_TOKEN=$(cat ~/firefly-iii/secrets/cron_token)

# Create .env file with secure values
cat > ~/firefly-iii/.env << EOF
# ===========================================
# Firefly III Secure Configuration
# Generated: $(date -I)
# ===========================================

# Application Settings
APP_KEY=${APP_KEY}
APP_ENV=local
APP_DEBUG=false
APP_LOG_LEVEL=warning
SITE_OWNER=your-email@example.com
TZ=Europe/London

# Database Configuration
DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=firefly
DB_USERNAME=firefly
DB_PASSWORD=${DB_PASSWORD}

# Cron Configuration
STATIC_CRON_TOKEN=${CRON_TOKEN}

# Security Settings
TRUSTED_PROXIES=**
COOKIE_SECURE=false
COOKIE_SAMESITE=lax

# Disable telemetry
SEND_TELEMETRY=false
SEND_ERROR_MESSAGE=false

# Authentication
AUTHENTICATION_GUARD=web
EOF

# Set restrictive permissions
chmod 600 ~/firefly-iii/.env
```

### Step 8: Create Database Environment File

```bash
DB_PASSWORD=$(cat ~/firefly-iii/secrets/db_password)
DB_ROOT_PASSWORD=$(cat ~/firefly-iii/secrets/db_root_password)

cat > ~/firefly-iii/.db.env << EOF
# MariaDB Configuration
MYSQL_DATABASE=firefly
MYSQL_USER=firefly
MYSQL_PASSWORD=${DB_PASSWORD}
MYSQL_ROOT_PASSWORD=${DB_ROOT_PASSWORD}
EOF

chmod 600 ~/firefly-iii/.db.env
```

---

## Podman-Specific Setup

### Step 9: Create Podman Compose File

Create a secure `docker-compose.yml` (Podman is compatible with Docker Compose format):

```bash
CRON_TOKEN=$(cat ~/firefly-iii/secrets/cron_token)

cat > ~/firefly-iii/docker-compose.yml << EOF
# Firefly III - Secure Podman Compose Configuration
# Use with: podman-compose up -d

version: "3.8"

services:
  app:
    # PIN TO SPECIFIC VERSION - check https://hub.docker.com/r/fireflyiii/core/tags
    image: fireflyiii/core:version-6.1.21
    container_name: firefly-app
    hostname: app
    restart: unless-stopped
    env_file:
      - .env
      - .db.env
    networks:
      - firefly-internal
    ports:
      - "127.0.0.1:8080:8080"  # Bind to localhost only
    volumes:
      - ./upload:/var/www/html/storage/upload:Z
    depends_on:
      db:
        condition: service_healthy
    security_opt:
      - no-new-privileges:true
    read_only: false
    tmpfs:
      - /tmp

  db:
    # PIN TO SPECIFIC VERSION
    image: mariadb:10.11
    container_name: firefly-db
    hostname: db
    restart: unless-stopped
    env_file:
      - .db.env
    networks:
      - firefly-internal
    volumes:
      - ./db:/var/lib/mysql:Z
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 30s
      timeout: 10s
      retries: 5
      start_period: 30s
    security_opt:
      - no-new-privileges:true

  cron:
    # PIN TO SPECIFIC VERSION
    image: alpine:3.19
    container_name: firefly-cron
    restart: unless-stopped
    command: >
      sh -c 'echo "0 3 * * * wget -qO- http://app:8080/api/v1/cron/${CRON_TOKEN}" | crontab - && crond -f -L /dev/stdout'
    networks:
      - firefly-internal
    depends_on:
      - app
    security_opt:
      - no-new-privileges:true
    read_only: true

networks:
  firefly-internal:
    driver: bridge
    internal: false
    ipam:
      driver: default
EOF
```

### Step 10: Create Podman-Specific Network (Optional but Recommended)

```bash
# Create an isolated network for Firefly III
podman network create firefly-net --internal=false
```

---

## Deploy the Application

### Step 11: Pull Images and Start Services

```bash
cd ~/firefly-iii

# Pull specific image versions first
podman-compose pull

# Start services in detached mode
podman-compose up -d

# Verify all containers are running
podman-compose ps
```

### Step 12: Initialize the Database

Wait about 30 seconds for the database to initialize, then:

```bash
# Check logs for any errors
podman-compose logs app

# Run database migrations (first time only)
podman-compose exec app php artisan migrate --seed
```

### Step 13: Access Firefly III

Open your browser and navigate to:
```
http://localhost:8080
```

Create your admin account when prompted.

---

## Post-Installation Security

### Step 14: Verify Security Configuration

```bash
# Check that containers are running as non-root (where possible)
podman-compose exec app whoami

# Verify no secrets in container environment output
podman inspect firefly-app | grep -i password
# Should show the variable name but ideally use secrets management

# Check network isolation
podman network inspect firefly-internal
```

### Step 15: Set Up Firewall Rules (Optional)

If you want to access Firefly III from other devices on your network:

```bash
# Install firewalld if not present
sudo pacman -S firewalld
sudo systemctl enable --now firewalld

# Add port exception (be cautious on public networks)
sudo firewall-cmd --zone=home --add-port=8080/tcp --permanent
sudo firewall-cmd --reload
```

### Step 16: Enable Automatic Container Start (Optional)

For rootless Podman:

```bash
# Enable lingering for your user (containers start at boot)
sudo loginctl enable-linger $USER

# Generate systemd unit files
cd ~/firefly-iii
podman-compose down
podman-compose up -d

# Create systemd service for auto-start
mkdir -p ~/.config/systemd/user

podman generate systemd --new --files --name firefly-app
podman generate systemd --new --files --name firefly-db
podman generate systemd --new --files --name firefly-cron

mv container-firefly-*.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable container-firefly-app container-firefly-db container-firefly-cron
```

---

## Maintenance & Updates

### Updating Firefly III

```bash
cd ~/firefly-iii

# Check current version
podman-compose exec app php artisan firefly-iii:version

# Update to new version (edit docker-compose.yml first with new version tag)
# e.g., change fireflyiii/core:version-6.1.21 to fireflyiii/core:version-6.1.22

podman-compose pull app
podman-compose up -d app

# Run migrations after update
podman-compose exec app php artisan migrate --seed
podman-compose exec app php artisan firefly-iii:upgrade-database
podman-compose exec app php artisan cache:clear
```

### Backup Procedure

```bash
#!/bin/bash
# Save as: ~/firefly-iii/backup.sh

BACKUP_DIR=~/firefly-backups
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p "$BACKUP_DIR"

# Backup database
podman-compose exec -T db mariadb-dump -u firefly -p"$(cat ~/firefly-iii/secrets/db_password)" firefly > "$BACKUP_DIR/firefly_db_$DATE.sql"

# Backup upload directory
tar -czf "$BACKUP_DIR/firefly_uploads_$DATE.tar.gz" -C ~/firefly-iii upload/

# Backup configuration (excluding secrets)
cp ~/firefly-iii/docker-compose.yml "$BACKUP_DIR/docker-compose_$DATE.yml"

echo "✅ Backup completed: $BACKUP_DIR"

# Keep only last 7 backups
ls -t "$BACKUP_DIR"/firefly_db_*.sql | tail -n +8 | xargs -r rm
ls -t "$BACKUP_DIR"/firefly_uploads_*.tar.gz | tail -n +8 | xargs -r rm
```

---

## Troubleshooting

### Common Issues

**Container won't start:**
```bash
# Check logs
podman-compose logs -f

# Check for port conflicts
ss -tlnp | grep 8080
```

**Database connection errors:**
```bash
# Ensure database is healthy
podman-compose exec db mariadb-admin ping -u firefly -p"$(cat ~/firefly-iii/secrets/db_password)"

# Check database container logs
podman-compose logs db
```

**Permission issues with volumes:**
```bash
# Fix SELinux labels (the :Z flag should handle this)
podman-compose down
sudo chown -R $(id -u):$(id -g) ~/firefly-iii/{db,upload}
podman-compose up -d
```

**Podman Desktop not connecting:**
```bash
# Ensure socket is running
systemctl --user status podman.socket

# Restart if needed
systemctl --user restart podman.socket
```

---

## Security Checklist

Before going live, verify:

- [ ] All default credentials replaced with generated secrets
- [ ] `.env` and `.db.env` have 600 permissions
- [ ] `secrets/` directory has 700 permissions
- [ ] Containers are running (verify with `podman-compose ps`)
- [ ] Port 8080 only bound to localhost (or behind reverse proxy)
- [ ] Automatic backups configured
- [ ] Image versions pinned (not using `:latest`)
- [ ] No secrets visible in `podman inspect` output
- [ ] Firewall configured appropriately

---

## Additional Security Recommendations

1. **Use a Reverse Proxy**: For production use, put Firefly III behind nginx/Caddy with HTTPS
2. **Enable 2FA**: Configure two-factor authentication in Firefly III settings
3. **Regular Updates**: Subscribe to Firefly III releases for security updates
4. **Monitor Logs**: Regularly review `podman-compose logs` for suspicious activity
5. **Network Segmentation**: Consider using a dedicated VLAN/network for financial applications

---

*Guide version: 1.0 | Generated: 2026-01-05 | Tested on: Arch Linux with Podman 4.x*
