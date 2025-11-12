# Docker Compose Setup

This is a docker-compose setup for a few services I use on my homelab machine.

## Getting Started

**New to this setup?** Check out the [Local Setup Guide](LOCAL_SETUP.md) for comprehensive instructions on:
- Prerequisites and installation
- Environment configuration
- Starting and managing services
- Troubleshooting common issues

## Quick Start

```bash
# Create required networks
docker network create frontend
docker network create backend

# Start a specific service
make start-<service-name>

# Start all services
make start-all
```

## Tips & Tricks

### Migrate from named to bind volume

```sh
docker-compose down
```

```yml
# Add to docker-compose
volume-copier:
  image: alpine
  volumes:
    # Named volume
    - data:/source
    # Bind volume path
    - ${CONFIG_PATH}/data:/destination
  command: sh -c "cp -av /source/. /destination/ && echo 'Config copy complete'"
```

Then run this on the directory

```sh
docker-compose run --rm volume-copier
```

You can now update the volume paths in the services that need it.
