# Synthia WP4 Toolkit

Development environment for Synthia Work Package 4. **Not for production use.**

## Prerequisites

- Docker & Docker Compose
- NVIDIA GPU with drivers installed
- NVIDIA Container Toolkit (for WSL2 on Windows or Linux)

### GPU Support Setup

Ollama requires GPU acceleration. Install NVIDIA Container Toolkit:

**WSL2 (Windows):**

```bash
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list
sudo apt-get update && sudo apt-get install -y nvidia-container-toolkit
sudo systemctl restart docker
```

**Linux:**

```bash
sudo apt-get install -y nvidia-container-toolkit
sudo systemctl restart docker
```

## Installation

```bash
docker-compose up -d
```

**Note:** Wait 1-2 minutes for all services to fully initialize before accessing them.

## Services

All services are accessible through nginx on localhost:

| Service    | URL                       | Direct Port |
| ---------- | ------------------------- | ----------- |
| NocoDB     | http://localhost/nocodb   | :8080       |
| n8n        | http://localhost/n8n      | :5678       |
| Metabase   | http://localhost/metabase | :3000       |
| Open WebUI | http://localhost          | :8081       |
| Ollama API | http://localhost/ollama   | :11434      |

### Configuration

### NocoDB API Token in n8n

1. Generate API token in NocoDB: http://localhost/nocodb → Account Settings → Tokens → Create Token
2. In n8n, add NocoDB credentials:
   - Host: `http://nocodb:8080`
   - API Token: `<your-token>`

### Ollama in n8n

Add Ollama credentials in n8n:

- Base URL: `http://ollama:11434`
- API Key: (leave empty)

## Database

PostgreSQL runs on port 5432 with the following databases:

- `nocodb` - NocoDB data
- `n8n` - n8n workflows
- `metabase` - Metabase metadata

**Credentials:**

- User: `admin`
- Password: `adminpassword`

## Stopping Services

```bash
docker-compose down
```

## Developer

**Adrián Galiana** - GIBI230 - IISLAFE
