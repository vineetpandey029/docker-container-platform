# Docker Containerization Platform

[![Docker](https://img.shields.io/badge/Docker-Multi--Stage_Non--Root-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Compose](https://img.shields.io/badge/Docker_Compose-dev_%7C_uat_%7C_prod-10B981?style=for-the-badge)](https://docs.docker.com/compose/)

Production-ready **Docker architecture**: multi-stage Dockerfiles, optimized distroless/alpine images, non-root security, health checks, persistent volumes, and `dev|uat|prod` Compose stacks.

```mermaid
flowchart LR
    BUILD["Multi-Stage Builder"] --> IMG["Hardened Non-Root Image"]
    IMG --> NET["Isolated Bridge Network"]
    NET --> APP["App Container + Healthcheck"]
    APP --> VOL["Persistent Volume"]
```

## Quick Start
```bash
docker compose -f compose/docker-compose.prod.yml up -d
```
