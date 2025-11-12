# Local Homelab Setup Guide

This guide will help you set up and run the homelab services on your local machine.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Initial Setup](#initial-setup)
- [Network Configuration](#network-configuration)
- [Environment Configuration](#environment-configuration)
- [Starting Services](#starting-services)
- [Managing Services](#managing-services)
- [Common Operations](#common-operations)
- [Troubleshooting](#troubleshooting)

## Prerequisites

### Required Software

- **Docker**: Version 20.10 or higher
- **Docker Compose**: Version 2.0 or higher (included with Docker Desktop)
- **Make**: For using Makefile commands (optional but recommended)
- **Git**: For cloning the repository

### System Requirements

- **RAM**: Minimum 8GB (16GB+ recommended for running multiple services)
- **Storage**: At least 50GB free space (more if storing media)
- **OS**: Linux, macOS, or Windows with WSL2

### Verify Installation

```bash
docker --version
docker compose version
make --version
```

## Initial Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd homelab
```

### 2. Create Docker Networks

Before starting any services, create the required external networks:

```bash
docker network create frontend
docker network create backend
```

Optional networks (created automatically by services if needed):

```bash
docker network create arr_network      # For Arr stack services
docker network create authentik_network # For Authentik authentication
```

### 3. Set Global Environment Variables

Copy the example file and configure:

```bash
cp .env.example .env
nano .env
```

Set your domain:

```
DOMAIN=yourdomain.com
```

## Environment Configuration

Each service has its own `.env.example` file. You need to create a `.env` file for each service you want to run.

### Quick Setup Script

```bash
# Create .env files for all services
for dir in */; do
    if [ -f "${dir}.env.example" ]; then
        cp "${dir}.env.example" "${dir}.env"
        echo "Created ${dir}.env"
    fi
done
```

### Common Environment Variables

Most services use these variables:

| Variable | Description | Example |
|----------|-------------|---------|
| `DOMAIN` | Your domain name | `example.com` |
| `SUBDOMAIN` | Service subdomain | `jellyfin` |
| `CONFIG_PATH` | Base path for configs | `/opt/docker-data` or `./data` |
| `MEDIA_SHARE` | Path to media storage | `/mnt/media` |
| `TZ` | Timezone | `America/New_York` |
| `PUID` | User ID (Linux) | `1000` |
| `PGID` | Group ID (Linux) | `1000` |

### Get Your User/Group IDs (Linux/macOS)

```bash
id -u  # Returns PUID
id -g  # Returns PGID
```

### Service-Specific Configuration

#### Core Services (Required for Full Setup)

**Traefik** (reverse proxy):
```bash
cd traefik
cp .env.example .env
nano .env
```

Required variables:
- `ACME_EMAIL`: Email for Let's Encrypt certificates
- `CLOUDFLARE_EMAIL`: Cloudflare account email
- `CLOUDFLARE_API_TOKEN`: Cloudflare API token
- `DOMAIN`: Your domain
- `CONFIG_PATH`: Config storage path

**Pocket ID** (authentication):
```bash
cd pocket-id
cp .env.example .env
nano .env
```

#### Media Services

**Jellyfin** (media server):
```bash
cd jellyfin
cp .env.example .env
nano .env
```

Common configuration:
- `TZ`: Your timezone
- `SUBDOMAIN`: Subdomain for access (e.g., `jellyfin`)
- `CONFIG_PATH`: Config storage path
- `PUID`/`PGID`: User/group IDs

**Arr Stack** (media management):
```bash
cd arr
cp .env.example .env
nano .env
```

**qBittorrent** (torrent client):
```bash
cd qbittorrent
cp .env.example .env
nano .env
```

Note: qBittorrent runs through Gluetun VPN. Configure VPN credentials in the `.env` file.

## Starting Services

### Using Make Commands (Recommended)

The Makefile provides convenient commands for managing services.

#### Start Individual Services

```bash
# Start a specific service
make start-traefik
make start-jellyfin
make start-arr
```

#### Start All Services

```bash
make start-all
```

This starts services in the following order:
1. Core services: traefik, pocket-id, adguard, vaultwarden, home-assistant
2. Media services: qbittorrent, arr, jellyfin, navidrome, etc.
3. Utility services: forgejo, hoarder, calibre, etc.

#### Stop Services

```bash
# Stop a specific service
make stop-jellyfin

# Stop all services
make stop-all
```

#### Check Service Status

```bash
# Verify all service directories exist
make check-services
```

### Using Docker Compose Directly

#### Start a Service

```bash
cd <service-directory>
docker compose up -d
```

#### View Logs

```bash
# Follow logs in real-time
docker compose logs -f

# View last 100 lines
docker compose logs --tail=100

# View logs for specific container
docker compose logs -f <container-name>
```

#### Stop a Service

```bash
docker compose down
```

#### Restart a Service

```bash
docker compose restart
```

#### Update and Restart

```bash
docker compose pull && docker compose up -d
```

## Managing Services

### Check Running Containers

```bash
docker ps
```

### Check All Containers (including stopped)

```bash
docker ps -a
```

### Execute Commands in Container

```bash
docker compose exec <service-name> <command>

# Example: Open shell in Jellyfin
docker compose exec jellyfin bash
```

### View Resource Usage

```bash
docker stats
```

### Clean Up

```bash
# Remove stopped containers
docker container prune

# Remove unused images
docker image prune

# Remove unused volumes (CAREFUL!)
docker volume prune

# Remove everything unused
docker system prune -a
```

## Common Operations

### Update a Service

```bash
cd <service-directory>
docker compose pull
docker compose up -d
```

### Rebuild a Service

```bash
cd <service-directory>
docker compose down
docker compose up -d --build
```

### Backup Service Data

```bash
# Backup config directory
tar -czf backup-jellyfin-$(date +%Y%m%d).tar.gz ${CONFIG_PATH}/jellyfin/

# Or use docker cp
docker cp <container-name>:/config ./backup/
```

### Restore Service Data

```bash
# Extract backup
tar -xzf backup-jellyfin-20231201.tar.gz -C ${CONFIG_PATH}/

# Or use docker cp
docker cp ./backup/config <container-name>:/config
```

### Migrate from Named Volumes to Bind Mounts

See [README.md](README.md) for the volume migration process using the volume-copier helper.

### Check Service Health

```bash
# View container health status
docker ps --format "table {{.Names}}\t{{.Status}}"

# Inspect specific container
docker inspect <container-name> | grep -A 10 Health
```

## Troubleshooting

### Container Won't Start

1. Check logs:
   ```bash
   cd <service-directory>
   docker compose logs
   ```

2. Verify environment variables:
   ```bash
   cat .env
   ```

3. Check if ports are already in use:
   ```bash
   sudo netstat -tlnp | grep <port>
   # or
   sudo lsof -i :<port>
   ```

4. Verify networks exist:
   ```bash
   docker network ls | grep -E 'frontend|backend'
   ```

### Permission Issues (Linux)

Ensure PUID/PGID match your user:

```bash
# In service .env file
PUID=1000  # Your user ID
PGID=1000  # Your group ID
```

Fix ownership of config directories:

```bash
sudo chown -R 1000:1000 ${CONFIG_PATH}/<service>
```

### Service Not Accessible

1. Check if container is running:
   ```bash
   docker ps | grep <service>
   ```

2. Verify Traefik is running:
   ```bash
   docker ps | grep traefik
   ```

3. Check Traefik dashboard:
   - Access at `https://traefik.yourdomain.com`
   - Verify service router is registered

4. Check DNS resolution:
   ```bash
   nslookup <service>.yourdomain.com
   ```

### High Resource Usage

1. Check which containers are using resources:
   ```bash
   docker stats
   ```

2. Limit container resources in docker-compose.yml:
   ```yaml
   deploy:
     resources:
       limits:
         cpus: '2'
         memory: 4G
   ```

3. Stop unused services:
   ```bash
   make stop-<service>
   ```

### Docker Network Issues

Reset networks:

```bash
# Remove all containers first
docker compose down

# Remove networks
docker network rm frontend backend

# Recreate networks
docker network create frontend
docker network create backend

# Restart services
docker compose up -d
```

### View Unmount Drive Issues

See [troubleshooting-unmount-drives.md](troubleshooting-unmount-drives.md) for specific drive unmount issues.

### Reset a Service Completely

```bash
cd <service-directory>

# Stop and remove containers, networks, volumes
docker compose down -v

# Remove config directory (CAREFUL!)
rm -rf ${CONFIG_PATH}/<service>

# Recreate .env if needed
cp .env.example .env
nano .env

# Start fresh
docker compose up -d
```

## Best Practices

### 1. Start Services in Order

For first-time setup, start services in this order:

1. **Networks**: Create Docker networks first
2. **Traefik**: Start reverse proxy
3. **Pocket ID**: Start authentication (if using)
4. **Core Services**: Start essential services
5. **Media/Other Services**: Start remaining services

### 2. Regular Maintenance

```bash
# Weekly: Update all services
for service in */; do
    cd "$service"
    docker compose pull && docker compose up -d
    cd ..
done

# Monthly: Clean up Docker
docker system prune -a --volumes
```

### 3. Backup Strategy

- Backup `.env` files
- Backup `${CONFIG_PATH}` directory regularly
- Document any custom configurations
- Test restore procedures

### 4. Security

- Use strong passwords in `.env` files
- Keep `.env` files out of version control (already in `.gitignore`)
- Regularly update containers
- Use VPN (Gluetun) for torrent clients
- Enable authentication on public-facing services

### 5. Monitoring

- Check logs regularly
- Monitor resource usage with `docker stats`
- Set up Grafana for metrics (included in setup)
- Use Watchtower for automatic updates (optional)

## Quick Reference

### Service Categories

**Core Infrastructure:**
- `traefik` - Reverse proxy
- `pocket-id` - Authentication/SSO
- `adguard` - DNS filtering
- `vaultwarden` - Password manager

**Media Management (Arr Stack):**
- `arr` - Sonarr, Radarr, Prowlarr, Bazarr
- `qbittorrent` - Torrent client
- `jellyfin` - Media server
- `navidrome` - Music streaming

**Development:**
- `forgejo` - Git hosting
- `docmost` - Documentation

**Utilities:**
- `hoarder` - Bookmark management
- `calibre` - E-book management
- `home-assistant` - Home automation

### Useful Commands

```bash
# Start core services
make start-traefik start-pocket-id start-adguard

# Start media stack
make start-qbittorrent start-arr start-jellyfin

# View all running containers
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

# Follow logs for multiple services
docker compose -f traefik/docker-compose.yml -f jellyfin/docker-compose.yml logs -f

# Restart all services
make stop-all && make start-all
```

## Additional Resources

- [CLAUDE.md](CLAUDE.md) - Instructions for Claude Code
- [README.md](README.md) - Tips & tricks
- [troubleshooting-unmount-drives.md](troubleshooting-unmount-drives.md) - Drive issues

## Getting Help

If you encounter issues:

1. Check the logs: `docker compose logs`
2. Search existing issues in the repository
3. Check service-specific documentation
4. Verify environment configuration
5. Create an issue with relevant logs and configuration (sanitize secrets!)

---

**Happy homelabbing!**
