# Kamal Deploy Guide

A simple Rails 8 blog application demonstrating deployment with Kamal.

## Table of Contents

- [About](#about)
- [Tech Stack](#tech-stack)
- [Local Development](#local-development)
- [Deployment with Kamal](#deployment-with-kamal)
  - [Prerequisites](#prerequisites)
  - [Initial Setup](#initial-setup)
  - [Common Commands](#common-commands)
  - [Configuration](#configuration)
  - [Deployment Flow](#deployment-flow)
  - [Troubleshooting](#troubleshooting)
  - [Important Notes](#important-notes)

## About

Basic blog app with posts (CRUD). Uses Ruby on Rails and PostgreSQL.

## Tech Stack

- Ruby on Rails 8.1.1
- PostgreSQL

## Local Development

### Prerequisites

- Ruby 3.3+ ([Install guide](https://gorails.com/setup))
- PostgreSQL ([Install guide](https://www.postgresql.org/download/))
- Bundler (`gem install bundler`)

### Setup

1. **Clone and install dependencies**
```bash
bundle install
```

2. **Setup environment** (for local PostgreSQL connection)
```bash
cp env.example .env
# Edit .env with your local PostgreSQL credentials if needed
```

3. **Setup database**
```bash
bin/rails db:create db:migrate
```

4. **Run server**
```bash
bin/rails server
```

5. **Visit** http://localhost:3000

## Deployment with Kamal

Kamal deploys web apps anywhere with zero downtime using Docker. From the makers of Rails.

**Official Site:** [https://kamal-deploy.org](https://kamal-deploy.org)

### Prerequisites

- Docker Hub account
- Linux server (Ubuntu/Debian) with SSH access
- Domain name (optional, for SSL)

### Initial Setup

1. **Install Kamal**
```bash
gem install kamal
```

2. **Setup environment file**
```bash
cp env.example .env
# Edit .env with your actual values (Docker Hub credentials, server IP, etc.)
```
```bash
# Docker Hub credentials
KAMAL_REGISTRY_USERNAME=your_dockerhub_username
KAMAL_REGISTRY_PASSWORD=your_dockerhub_token

# Server
SERVER_IP=your_server_ip
APP_DOMAIN=yourdomain.com

# Database
POSTGRES_USER=postgres
POSTGRES_PASSWORD=secure_random_password
POSTGRES_DB=my_project_production
```

3. **Add SSH key to server**
```bash
ssh-copy-id root@your_server_ip
```

4. **First-time setup**

**Option A - Simple (recommended for beginners):**
```bash
kamal setup          # Installs Docker, boots database, deploys app (all-in-one)
```

**Option B - Step-by-step (more control):**
```bash
kamal server bootstrap     # Install Docker only
kamal accessory boot db    # Start database
kamal deploy               # Deploy app
```

### Common Commands

#### Deployment
```bash
kamal deploy         # Deploy/update app
kamal redeploy       # Quick redeploy without building
kamal rollback       # Rollback to previous version
```

#### App Management
```bash
kamal app start      # Start stopped app containers
kamal app stop       # Stop running app containers
kamal app boot       # Start or restart app (use to reboot)
kamal app logs       # View app logs
kamal app logs -f    # Follow logs
kamal app exec -i 'bash'              # Shell into container
kamal app exec -i 'bin/rails console' # Rails console
kamal app version    # Show current deployed version
kamal app containers # Show running app containers
kamal app details    # Show detailed container info
kamal app remove     # Remove app containers
```

#### Maintenance Mode
```bash
kamal app maintenance         # Put app in maintenance mode (503)
kamal app maintenance --message "Updating..."  # Custom message
kamal app live                # Exit maintenance mode
```

#### Database (Accessory Commands)
```bash
kamal accessory boot db       # Start database
kamal accessory start db      # Start stopped database
kamal accessory stop db       # Stop database
kamal accessory restart db    # Restart database container
kamal accessory reboot db     # Stop, remove, and start fresh
kamal accessory logs db       # View database logs
kamal accessory logs db -f    # Follow database logs
kamal accessory exec db 'psql -U postgres'  # Connect to PostgreSQL
kamal accessory details db    # Show database container info
kamal accessory remove db     # Remove database (deletes data!)
```

#### Proxy (Traefik)
```bash
kamal proxy boot      # Start proxy
kamal proxy restart   # Restart proxy
kamal proxy logs      # View proxy logs
kamal proxy details   # Show proxy info
```

#### Aliases (shortcuts defined in deploy.yml)
```bash
kamal console        # Rails console
kamal shell          # Bash shell
kamal logs           # Follow app logs
kamal dbc            # Database console
```

#### System Management
```bash
kamal details        # Show all running containers
kamal audit          # Show deployment history
kamal config         # Show merged configuration
kamal prune all      # Remove old images/containers
kamal version        # Show Kamal version
```

### Configuration

- `config/deploy.yml` - Main config (uses env vars from `.env`)
- `.kamal/secrets` - Secrets loader (reads from `.env` and `config/master.key`)

### Deployment Flow

1. Builds Docker image locally
2. Pushes to Docker Hub
3. Pulls image on server
4. Runs new container
5. Stops old container (zero downtime)

### Troubleshooting

```bash
# Check server connectivity
ssh root@your_server_ip

# View all containers
kamal details

# Check proxy (Kamal uses Traefik)
kamal proxy logs

# Restart everything
kamal deploy --skip-push  # Skip build, just redeploy
```

### Important Notes

- `.env` is gitignored - never commit credentials
- `config/master.key` should exist but not be committed (for Rails credentials)
- **First deploy:** Use `kamal setup` (easiest) or `kamal server bootstrap` + manual steps (more control)
- **Subsequent deploys:** Use `kamal deploy`
- **App restart:** No `kamal app restart` command exists - use `kamal app boot` or `kamal app stop && kamal app start`
- **Server reboot:** Containers auto-restart after server reboot (unless manually stopped)
- SSL certs auto-generated via Let's Encrypt if domain configured
- `kamal server bootstrap` useful when using non-root users or needing to handle Docker permissions manually
