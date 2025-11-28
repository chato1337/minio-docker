# MinIO Docker Setup

MinIO object storage server running in Docker with persistent data storage.

## Prerequisites

- Docker
- Docker Compose

## Quick Start

1. Copy the environment file:
```bash
cp .env.example .env
```

2. Edit `.env` and set secure credentials:
```bash
MINIO_ROOT_USER=your_username
MINIO_ROOT_PASSWORD=your_secure_password
```

3. Start MinIO:
```bash
docker-compose up -d
```

4. Access MinIO:
   - Console: http://localhost:9001
   - API: http://localhost:9000

## Configuration

Environment variables in `.env`:

- `MINIO_ROOT_USER` - Admin username
- `MINIO_ROOT_PASSWORD` - Admin password (min 8 characters)
- `MINIO_API_PORT` - API port (default: 9000)
- `MINIO_CONSOLE_PORT` - Web console port (default: 9001)
- `MINIO_DATA_DIR` - Local data directory (default: ./minio_data)

## Commands

```bash
# Start
docker-compose up -d

# Stop
docker-compose down

# View logs
docker-compose logs -f

# Restart
docker-compose restart
```

## Data Persistence

Data is stored in the directory specified by `MINIO_DATA_DIR` (default: `./minio_data`).
