# Twenty CRM — GCP Deployment

Production deployment of Twenty CRM on Google Cloud (GCE VM + Docker Compose).

## Services

| Service | Image | Port | Role |
|---------|-------|------|------|
| server | twentycrm/twenty:latest | 3600 | API + Frontend |
| worker | twentycrm/twenty:latest | — | Background jobs |
| db | postgres:16 | 5432 | Database |
| redis | redis:7 | 6379 | Cache/Queue |

## Quick Start (Local)

```bash
cp .env.example .env
# Edit .env with your values
docker compose up -d
# Visit http://localhost:3600
```

## Deploy to GCE VM

### 1. Create VM
```bash
gcloud compute instances create essora-prod \
  --machine-type=e2-standard-2 \
  --zone=us-central1-a \
  --image-family=ubuntu-2204-lts \
  --image-project=ubuntu-os-cloud \
  --boot-disk-size=30GB \
  --tags=http-server,https-server
```

### 2. Install Docker on VM
```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
```

### 3. Clone and start
```bash
mkdir ~/app && cd ~/app
git clone https://github.com/BhaskarJadhav/Twenty-CRM-Deployment-.git .
cp .env.example .env
# Edit .env — set SERVER_URL to http://YOUR_VM_IP:3600
docker compose up -d
```

### 4. Open firewall
```bash
gcloud compute firewall-rules create allow-twenty \
  --allow tcp:3600 \
  --target-tags=http-server
```

## CI/CD (GitHub Actions)

On push to `main`, the workflow SSHs into the VM and redeploys.

### Required Secrets (repo → Settings → Secrets → Actions):

| Secret | Value |
|--------|-------|
| GCE_HOST | VM external IP |
| GCE_USER | SSH username |
| GCE_SSH_KEY | Private SSH key |

## Endpoints

| URL | Purpose |
|-----|---------|
| /healthz | Health check |
| /graphql | Main data API |
| /metadata | Schema API |
| /rest/* | REST API |
| / | Frontend |
