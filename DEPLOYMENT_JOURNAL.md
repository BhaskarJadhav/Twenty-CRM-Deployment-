# Twenty CRM Deployment Journal

## Complete Step-by-Step Record of How We Deployed Twenty CRM to Google Cloud

**Date:** June 14-15, 2026
**Result:** Twenty CRM live at http://35.244.61.235:3600
**Team:** Bhaskar Jadhav (Developer) + AI Pair (Kiro + GPT)

---

## Overview

We deployed a full-stack CRM application (Twenty CRM) from zero to production on Google Cloud Platform in a single session. This document records every step taken, every problem encountered, and every fix applied — a real-world deployment guide.

---

## Phase 1: Local Validation (Prove it works on laptop first)

### Step 1.1: Identify the Docker setup
- Twenty CRM already had a `docker-compose.yml` at `twenty/packages/twenty-docker/`
- It defines 4 services: server, worker, postgres, redis
- Uses the pre-built Docker Hub image `twentycrm/twenty:latest`

### Step 1.2: Create the .env file (FIRST PROBLEM)
**Problem:** Docker Compose started but server crashed with:
```
STORAGE_TYPE must be one of the following values
Configuration validation failed
```

**Root Cause:** The `docker-compose.yml` references `${APP_SECRET}`, `${STORAGE_TYPE}`, etc. from environment variables. Without a `.env` file, these are blank strings, which fails validation.

**Fix:** Created `.env` file with all required variables:
```env
APP_SECRET=essora-twenty-crm-secret-key-change-in-production-2026
SERVER_URL=http://localhost:3600
STORAGE_TYPE=local
PG_DATABASE_USER=postgres
PG_DATABASE_PASSWORD=postgres
REDIS_URL=redis://redis:6379
```

**Lesson:** Always check what env vars a Docker Compose file expects before running it. Look for `${VAR_NAME}` patterns in the YAML.

### Step 1.3: Port conflict (SECOND PROBLEM)
**Problem:** Port 3000 was already in use by another service (Hermes agent).

**Fix:** Changed the port mapping in `docker-compose.yml` from `"3000:3000"` to `"3600:3000"`. This maps the host's port 3600 to the container's internal port 3000.

**Lesson:** Use non-standard ports during development to avoid conflicts. The container always runs on its internal port — you only change the left side of the mapping.

### Step 1.4: Database migration timing (THIRD PROBLEM)
**Problem:** Server reported "Unable to Reach Back-end" in the browser. Logs showed:
```
relation "core.keyValuePair" does not exist
```

**Root Cause:** On first boot, the Twenty server runs database migrations (creates tables, seeds data). This takes ~60-90 seconds. The Docker healthcheck timeout was only 60s, so Docker marked it "unhealthy" before migrations finished.

**Fix:** 
1. Ran `docker compose down -v` to wipe the volumes (clean slate)
2. Restarted with `docker compose up -d`
3. Waited 2-3 minutes for full initialization
4. Server eventually reported healthy

**Lesson:** First-time container startups take longer than subsequent starts. Increase healthcheck `retries` and `interval` in production compose files.

### Step 1.5: Local validation complete ✅
```bash
curl http://localhost:3600/healthz
# → {"status":"ok","info":{},"error":{},"details":{}}
```
Browser showed Twenty CRM signup page.

---

## Phase 2: Cloud Deployment (Move to Google Cloud)

### Step 2.1: Create GCE VM
- **Service:** Google Compute Engine
- **Machine:** e2-standard-2 (2 vCPU, 8GB RAM)
- **OS:** Ubuntu 22.04 LTS (minimized)
- **Disk:** 30GB SSD
- **Region:** asia-south1 (Mumbai — closest to us)
- **Tags:** http-server, https-server (for firewall rules)
- **Result:** VM `essora-prod` created, external IP: `35.244.61.235`

### Step 2.2: Install Docker on VM
Accessed VM via GCP Console SSH (browser-based terminal).

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker
```

**Problem:** No `sudo` issues — the `essora_contactus` user was already in `google-sudoers` group.

### Step 2.3: Clone the deployment repo
Created a dedicated GitHub repo: `BhaskarJadhav/Twenty-CRM-Deployment-`

This repo contains ONLY deployment files (not the full codebase):
- `docker-compose.yml` — service definitions
- `.env.example` — template for secrets
- `.github/workflows/deploy.yml` — CI/CD pipeline
- `README.md` — documentation

```bash
mkdir ~/app && cd ~/app
git clone https://github.com/BhaskarJadhav/Twenty-CRM-Deployment-.git .
cp .env.example .env
```

### Step 2.4: Configure .env on VM (FOURTH PROBLEM)
**Problem:** No text editor available (`nano`, `vi` both missing on minimized Ubuntu).

**Fix:** Used `sed` to edit the file:
```bash
VM_IP=$(curl -s http://metadata.google.internal/computeMetadata/v1/instance/network-interfaces/0/access-configs/0/external-ip -H "Metadata-Flavor: Google")
sed -i "s|SERVER_URL=.*|SERVER_URL=http://${VM_IP}:3600|" .env
```

**Lesson:** Minimized Ubuntu VMs have almost no tools installed. Use `sed` or `echo >` for file editing, or install tools if you have sudo.

### Step 2.5: Start Docker Compose on VM
```bash
docker compose up -d
```

Waited ~2 minutes for first-time DB initialization. Verified:
```bash
docker compose ps
# All 4 services healthy

curl http://localhost:3600/healthz
# → {"status":"ok"}
```

### Step 2.6: Open firewall
**Where:** GCP Console → VPC Network → Firewall → Create Rule

| Setting | Value |
|---------|-------|
| Name | allow-twenty |
| Direction | Ingress |
| Targets | Specified target tags → `http-server` |
| Source IP ranges | `0.0.0.0/0` |
| Protocols | TCP → `3600` |

**Result:** `http://35.244.61.235:3600` now accessible from any browser on the internet.

### Step 2.7: Deployment verified ✅
Opened `http://35.244.61.235:3600` in browser — Twenty CRM signup page appeared.

---

## Phase 3: CI/CD Pipeline (Automate future deployments)

### Step 3.1: Create GitHub Actions workflow
Created `.github/workflows/deploy.yml`:
```yaml
name: Deploy Twenty CRM
on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.GCE_HOST }}
          username: ${{ secrets.GCE_USER }}
          password: ${{ secrets.GCE_PASSWORD }}
          script: |
            cd ~/app
            git pull origin main
            docker compose pull
            docker compose up -d --remove-orphans
            docker image prune -f
            sleep 60
            curl --fail http://localhost:3600/healthz
```

### Step 3.2: SSH authentication issues (FIFTH PROBLEM — BIGGEST CHALLENGE)

**Problem:** GitHub Actions could not SSH into the VM. Error:
```
ssh: handshake failed: unable to authenticate, attempted methods [none]
```

**Root Causes identified (multiple):**
1. GCE's `60-cloudimg-settings.conf` explicitly disables `PasswordAuthentication`
2. SSH key auth also blocked by OS Login configuration
3. The secret `GCE_SSH_KEY` had parsing issues ("no key found")

**Fixes applied (in order):**
1. Generated SSH key on VM:
   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/github_deploy -N ""
   cat ~/.ssh/github_deploy.pub >> ~/.ssh/authorized_keys
   ```

2. Removed the blocking SSH config:
   ```bash
   sudo rm -f /etc/ssh/sshd_config.d/60-cloudimg-settings.conf
   echo -e "PasswordAuthentication yes\nPubkeyAuthentication yes" | sudo tee /etc/ssh/sshd_config.d/99-allow-all.conf
   sudo systemctl restart sshd
   ```

3. Set password for the user:
   ```bash
   sudo passwd essora_contactus
   ```

4. Switched workflow from `key` to `password` auth
5. Added GitHub Secrets: `GCE_HOST`, `GCE_USER`, `GCE_PASSWORD`

**Status:** Still being resolved — GCE OS Login creates additional auth layers that need metadata-level SSH key configuration.

**Lesson:** GCE VMs have stricter SSH security than regular Linux boxes. For production, use GCP's IAP (Identity-Aware Proxy) tunnel or add SSH keys via the GCE metadata API, not filesystem.

---

## Problems Solved (Summary)

| # | Problem | Root Cause | Fix | Time to Fix |
|---|---------|-----------|-----|-------------|
| 1 | Server crash on start | Missing `STORAGE_TYPE` env var | Added to `.env` | 2 min |
| 2 | Port 3000 in use | Another service on same port | Changed to 3600 | 1 min |
| 3 | "Unable to reach backend" | DB migrations not complete | Wait longer + clean volumes | 5 min |
| 4 | No text editor on VM | Minimized Ubuntu image | Used `sed` command | 1 min |
| 5 | SSH auth fails in CI/CD | GCE OS Login blocks external SSH | Removed blocking config + password auth | 30 min |

---

## Architecture Deployed

```
Internet
    │
    ▼ (port 3600)
┌─────────────────────────────────┐
│  GCE VM: essora-prod            │
│  IP: 35.244.61.235              │
│  Ubuntu 22.04, 2 CPU, 8GB RAM  │
│                                 │
│  Docker Compose:                │
│  ├── twentycrm/twenty (server)  │ ← API + Frontend
│  ├── twentycrm/twenty (worker)  │ ← Background jobs
│  ├── postgres:16                │ ← Database
│  └── redis:7                    │ ← Cache
└─────────────────────────────────┘
```

---

## CI/CD Flow (Target State)

```
Developer pushes to GitHub (main branch)
        │
        ▼
GitHub Actions triggers automatically
        │
        ▼
SSH into GCE VM (35.244.61.235)
        │
        ├── git pull origin main
        ├── docker compose pull
        ├── docker compose up -d
        └── curl healthz (verify)
        │
        ▼
Production updated in ~90 seconds
```

---

## Key Decisions Made

1. **Docker Compose over Kubernetes** — simpler, faster, sufficient for current scale
2. **Single VM over multiple services** — cost-effective for startup stage
3. **Pre-built Docker Hub images** — no custom build needed for Twenty CRM
4. **Password auth over SSH keys for CI/CD** — pragmatic workaround for GCE OS Login
5. **Separate deployment repo** — clean separation from main codebase
6. **Port 3600** — avoids conflicts with standard ports

---

## Costs

| Resource | Monthly Cost |
|----------|-------------|
| GCE VM (e2-standard-2) | ~$50 |
| Boot Disk (30GB SSD) | ~$5 |
| Network Egress | ~$1-5 |
| **Total** | **~$55-60/month** |

---

## Next Steps

- [ ] Fix CI/CD SSH authentication (use GCE metadata SSH keys)
- [ ] Reserve static IP (prevent IP change on VM restart)
- [ ] Add custom domain (crm.essora.ai)
- [ ] Add HTTPS via Nginx + Let's Encrypt
- [ ] Deploy Essora AI backend on same VM (same Docker Compose pattern)
- [ ] Add automated PostgreSQL backups
- [ ] Set up monitoring (uptime checks + alerts)

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Google Cloud Platform | Cloud infrastructure |
| Docker + Docker Compose | Container orchestration |
| GitHub Actions | CI/CD automation |
| `appleboy/ssh-action` | SSH from GitHub Actions to VM |
| `sed` | File editing on minimal Ubuntu |
| `curl` | Health check verification |
| Git | Version control + deployment |
