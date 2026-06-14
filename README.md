# 🚀 Twenty CRM — Production Deployment on Google Cloud

[![Deploy Twenty CRM](https://github.com/BhaskarJadhav/Twenty-CRM-Deployment-/actions/workflows/deploy.yml/badge.svg)](https://github.com/BhaskarJadhav/Twenty-CRM-Deployment-/actions/workflows/deploy.yml)

**Live Instance:** [http://35.244.61.235:3600](http://35.244.61.235:3600)

Production-grade deployment of [Twenty CRM](https://twenty.com) on Google Cloud Platform using Docker Compose with automated CI/CD via GitHub Actions.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    GCE VM (e2-standard-2)                     │
│                    Ubuntu 22.04 LTS                           │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Docker Compose Orchestration              │   │
│  │                                                       │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌────────────┐   │   │
│  │  │   Server    │  │   Worker    │  │  Frontend   │   │   │
│  │  │  (NestJS)   │  │ (BG Jobs)   │  │  (React)    │   │   │
│  │  │  Port 3000  │  │  Internal   │  │  Port 3000  │   │   │
│  │  └──────┬──────┘  └──────┬──────┘  └─────┬──────┘   │   │
│  │         │                 │                │          │   │
│  │  ┌──────┴─────────────────┴────────────────┘          │   │
│  │  │                                                    │   │
│  │  ├── PostgreSQL 16 (port 5432) — Persistent Data      │   │
│  │  └── Redis 7 (port 6379) — Cache & Job Queue          │   │
│  │                                                       │   │
│  └──────────────────────────────────────────────────────┘   │
│                         │                                    │
│                    Port 3600 (exposed)                        │
└─────────────────────┬───────────────────────────────────────┘
                      │
              ┌───────┴───────┐
              │   Internet    │
              │  :3600 open   │
              └───────────────┘
```

---

## 📦 Services

| Service | Image | Port | Purpose |
|---------|-------|------|---------|
| **Server** | `twentycrm/twenty:latest` | 3600→3000 | API + Frontend + GraphQL |
| **Worker** | `twentycrm/twenty:latest` | Internal | Background job processing |
| **Database** | `postgres:16` | 5432 | Persistent data storage |
| **Redis** | `redis:7` | 6379 | Caching & job queue |

---

## 🔗 API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/` | GET | Frontend (React SPA) |
| `/healthz` | GET | Health check |
| `/graphql` | POST | Main data API |
| `/metadata` | POST | Schema/metadata API |
| `/admin-panel` | POST | Admin operations |
| `/rest/*` | CRUD | Auto-generated REST API |
| `/files` | GET/POST | File uploads/downloads |
| `/mcp` | POST | AI/MCP protocol |

---

## 🔄 CI/CD Pipeline

```
Developer pushes to main
        │
        ▼
┌─────────────────────┐
│   GitHub Actions     │
│                      │
│  1. Trigger on push  │
│  2. SSH into GCE VM  │
│  3. git pull         │
│  4. docker pull      │
│  5. docker up        │
│  6. Health check     │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   GCE VM Updated    │
│   Zero downtime     │
│   Auto-verified     │
└─────────────────────┘
```

**Workflow:** `.github/workflows/deploy.yml`

Every push to `main` automatically:
1. Connects to the production VM via SSH
2. Pulls the latest code from this repository
3. Pulls the latest Twenty CRM Docker image
4. Restarts all services with zero-downtime
5. Runs a health check to verify deployment succeeded

---

## 🚀 Quick Start (Local Development)

```bash
# Clone
git clone https://github.com/BhaskarJadhav/Twenty-CRM-Deployment-.git
cd Twenty-CRM-Deployment-

# Configure
cp .env.example .env
# Edit .env — set SERVER_URL=http://localhost:3600

# Start
docker compose up -d

# Verify
curl http://localhost:3600/healthz
# → {"status":"ok"}

# Open browser
# → http://localhost:3600
```

---

## ☁️ Production Deployment (GCP)

### Prerequisites
- Google Cloud account with billing enabled
- Docker installed on local machine
- GitHub account

### Step 1: Create GCE VM

```bash
gcloud compute instances create essora-prod \
  --machine-type=e2-standard-2 \
  --zone=us-central1-a \
  --image-family=ubuntu-2204-lts \
  --image-project=ubuntu-os-cloud \
  --boot-disk-size=30GB \
  --tags=http-server,https-server
```

### Step 2: Install Docker on VM

```bash
# SSH into VM
gcloud compute ssh essora-prod --zone=us-central1-a

# Install Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker
```

### Step 3: Deploy

```bash
mkdir ~/app && cd ~/app
git clone https://github.com/BhaskarJadhav/Twenty-CRM-Deployment-.git .
cp .env.example .env

# Set SERVER_URL to your VM's external IP
VM_IP=$(curl -s http://metadata.google.internal/computeMetadata/v1/instance/network-interfaces/0/access-configs/0/external-ip -H "Metadata-Flavor: Google")
sed -i "s|SERVER_URL=.*|SERVER_URL=http://${VM_IP}:3600|" .env

# Start all services
docker compose up -d
```

### Step 4: Open Firewall

```bash
gcloud compute firewall-rules create allow-twenty \
  --allow tcp:3600 \
  --target-tags=http-server
```

### Step 5: Verify

```bash
curl http://YOUR_VM_IP:3600/healthz
# → {"status":"ok","info":{},"error":{},"details":{}}
```

---

## 🔐 GitHub Actions Secrets

| Secret | Description | Example |
|--------|-------------|---------|
| `GCE_HOST` | VM external IP | `35.244.61.235` |
| `GCE_USER` | SSH username | `essora_contactus` |
| `GCE_PASSWORD` | SSH password | Set via `sudo passwd` on VM |

---

## 🛠️ Operations

### View logs
```bash
docker compose logs server --tail 50
docker compose logs worker --tail 50
```

### Restart services
```bash
docker compose restart server
```

### Update to latest Twenty version
```bash
docker compose pull
docker compose up -d
```

### Check disk usage
```bash
docker system df
```

### Full reset (⚠️ deletes all data)
```bash
docker compose down -v
docker compose up -d
```

---

## 📊 Infrastructure Details

| Component | Specification |
|-----------|--------------|
| **Cloud Provider** | Google Cloud Platform |
| **Compute** | GCE e2-standard-2 (2 vCPU, 8GB RAM) |
| **OS** | Ubuntu 22.04 LTS |
| **Container Runtime** | Docker Engine + Compose |
| **Database** | PostgreSQL 16 (containerized) |
| **Cache** | Redis 7 (containerized) |
| **Storage** | Local filesystem (30GB SSD) |
| **CI/CD** | GitHub Actions |
| **Deployment Method** | SSH + Docker Compose |
| **Health Monitoring** | `/healthz` endpoint |
| **Estimated Cost** | ~$50/month |

---

## 🔮 Future Improvements

- [ ] Add Nginx reverse proxy with SSL (HTTPS)
- [ ] Custom domain (crm.essora.ai)
- [ ] Automated backups for PostgreSQL
- [ ] Monitoring with Cloud Monitoring
- [ ] Auto-scaling with managed instance groups
- [ ] Migrate to Cloud Run for zero-cost idle

---

## 📄 License

This deployment configuration is part of the Essora AI platform. Twenty CRM is licensed under [AGPL-3.0](https://github.com/twentyhq/twenty/blob/main/LICENSE).
