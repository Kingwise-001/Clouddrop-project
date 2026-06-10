# CloudDrop

A secure file storage service built with React, Node.js/Express, PostgreSQL (RDS), and AWS S3. Deployed on EC2 using Docker Compose and Nginx.

---

## Tech Stack

- **Frontend** — React, served via Nginx on port 3001
- **Backend** — Node.js/Express API on port 5000
- **Database** — PostgreSQL on AWS RDS
- **File Storage** — AWS S3 with presigned URLs
- **Container Registry** — Docker Hub
- **Deployment** — Docker Compose on AWS EC2

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/uploads/single` | Upload a single file to S3 |
| `POST` | `/api/uploads/bulk` | Upload up to 20 files |
| `GET` | `/api/files` | List files with pagination and search |
| `GET` | `/api/files/:id` | Get single file details |
| `GET` | `/api/files/:id/download` | Increment counter + get presigned download URL |
| `PATCH` | `/api/files/:id` | Update tags, folder, visibility |
| `DELETE` | `/api/files/:id` | Delete from S3 + PostgreSQL |
| `GET` | `/api/files/stats/summary` | Storage analytics |
| `GET` | `/health` | Health check (DB connection) |

---

## Features

- ✅ Drag-and-drop single & bulk upload
- ✅ File type filtering (images, video, audio, docs)
- ✅ Presigned S3 URLs for secure private downloads
- ✅ Public/private file visibility toggle
- ✅ Folder organization
- ✅ Download count tracking
- ✅ SHA-256 checksum integrity
- ✅ Paginated file browser with search
- ✅ Storage analytics dashboard
- ✅ Light/dark mode toggle
- ✅ 500MB per-file limit
- ✅ Automatic DB schema migration on startup

---

## CI/CD Pipeline

```
Push to main (or manual trigger)
    │
    ├── test-backend (Jest)
    │
    ├── build-and-push (Docker → Docker Hub)
    │
    └── deploy (SSH to EC2 → docker compose up)
```

### Trigger options
- **Auto** — push any commit to `main`
- **Empty commit** — `git commit --allow-empty -m "trigger deploy" && git push origin main`
- **Manual** — GitHub → Actions tab → CI/CD Pipeline → Run workflow

---

## AWS Resources Required

- **S3 Bucket** — file storage
- **RDS PostgreSQL** — file metadata (`files` table auto-created on startup)
- **EC2** — runs Docker Compose stack
- **IAM User** — S3 read/write permissions

See `infrastructure/AWS_SETUP.md` for full provisioning steps.

---

## Setup for Team Members

> ⚠️ This repo uses Docker Hub for container images. Each team member must use their own Docker Hub account.

### 1. Fork or clone the repo
```bash
git clone https://github.com/adimokolo/clouddrop_v2.git
cd clouddrop_v2
```

### 2. Replace Docker Hub username
Find and replace `abua03` with your own Docker Hub username in:
- `docker-compose.yml` — image names
- `.github/workflows/deploy.yml` — build and push tags

### 3. Create backend `.env` on your EC2
```bash
nano /var/www/clouddrop_v2/backend/.env
```
Fill in your own values — see `backend/.env.example` for reference.

### 4. Add GitHub Secrets
Go to your repo → Settings → Secrets and variables → Actions:

| Secret | Description |
|--------|-------------|
| `DOCKER_USERNAME` | Your Docker Hub username |
| `DOCKER_PASSWORD` | Your Docker Hub password or access token |
| `EC2_HOST` | Your EC2 public IP |
| `EC2_USER` | EC2 username (e.g. `ubuntu` or `clouddropuser`) |
| `EC2_SSH_KEY` | Your EC2 private key (contents of `.pem` file) |

### 5. Build and push your images
```bash
docker build -t your-dockerhub-username/clouddrop-backend:latest ./backend
docker build --build-arg REACT_APP_API_URL=http://your-ec2-ip -t your-dockerhub-username/clouddrop-ui:latest ./frontend
docker push your-dockerhub-username/clouddrop-backend:latest
docker push your-dockerhub-username/clouddrop-ui:latest
```

### 6. Deploy
```bash
cd /var/www/clouddrop_v2
docker compose up -d
```

---

## Project Structure

```
clouddrop_v2/
├── backend/                  # Express API
│   ├── server.js
│   ├── config/
│   │   ├── database.js       # PostgreSQL pool + schema
│   │   └── s3.js             # AWS S3 client + presigned URLs
│   ├── routes/
│   │   ├── uploads.js        # POST /api/uploads
│   │   └── files.js          # GET/PATCH/DELETE /api/files
│   └── Dockerfile
├── frontend/                 # React app
│   ├── src/
│   │   ├── App.js
│   │   ├── App.css
│   │   └── components/
│   └── Dockerfile
├── infrastructure/
│   ├── nginx.conf            # Reverse proxy config
│   ├── ec2-setup.sh          # EC2 bootstrap script
│   └── AWS_SETUP.md          # AWS resource setup guide
├── docker-compose.yml        # Container orchestration
└── .github/workflows/
    └── deploy.yml            # CI/CD pipeline
```

