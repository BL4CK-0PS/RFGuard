# Deployment Guide

## Version

1.0

---

# Overview

ChronicleX MVP is designed for local deployment.

The entire platform runs on a single machine using Docker Compose.

No cloud infrastructure is required.

No Kubernetes is required.

No external services are required.

The objective is to provide a reproducible environment for demonstrations, testing, and development.

---

# Deployment Philosophy

## Goals

* Simple setup
* Fast startup
* Reproducible environment
* Offline capable
* Demo reliable

---

## Non-Goals

The MVP does not target:

* High availability
* Multi-region deployment
* Horizontal scaling
* Cloud-native infrastructure
* Distributed microservices

---

# Deployment Architecture

```text
┌───────────────────────────────────────┐
│          Local Workstation            │
│                                       │
│ ┌──────────────┐                      │
│ │ React UI     │                      │
│ └──────┬───────┘                      │
│        │                              │
│ ┌──────▼───────┐                      │
│ │ FastAPI      │                      │
│ │ Backend      │                      │
│ └──────┬───────┘                      │
│        │                              │
│ ┌──────▼───────┐                      │
│ │ PostgreSQL   │                      │
│ └──────────────┘                      │
│                                       │
│ ┌──────────────┐                      │
│ │ Wazuh        │                      │
│ └──────────────┘                      │
│                                       │
│ ┌──────────────┐                      │
│ │ Suricata     │                      │
│ └──────────────┘                      │
└───────────────────────────────────────┘
```

---

# Hardware Requirements

## Minimum

```text
CPU: 4 Cores
RAM: 8 GB
Storage: 20 GB
```

---

## Recommended

```text
CPU: 8 Cores
RAM: 16 GB
Storage: 50 GB SSD
```

---

# Software Requirements

## Host OS

Supported:

* Ubuntu 22.04+
* Debian 12+
* Windows 11 (WSL2)
* macOS

Recommended:

```text
Ubuntu 22.04
```

---

# Required Software

## Docker

Required for container execution.

---

## Docker Compose

Required for service orchestration.

---

## Git

Required for repository management.

---

# Service Architecture

## Frontend

### Container

```text
chroniclex-frontend
```

### Technology

```text
React
TypeScript
```

### Port

```text
3000
```

### URL

```text
http://localhost:3000
```

---

# Backend

## Container

```text
chroniclex-backend
```

### Technology

```text
FastAPI
```

### Port

```text
8000
```

### URL

```text
http://localhost:8000
```

---

# Database

## Container

```text
chroniclex-postgres
```

### Technology

```text
PostgreSQL
```

### Port

```text
5432
```

---

# Wazuh

## Container

```text
chroniclex-wazuh
```

### Responsibilities

* Event collection
* Alert processing
* ATT&CK tagging

---

# Suricata

## Container

```text
chroniclex-suricata
```

### Responsibilities

* Network monitoring
* Alert generation

---

# Directory Structure

```text
chroniclex/

├── frontend/
├── backend/
├── telemetry/
├── sample-data/
├── reports/
├── docker/
├── docs/
├── docker-compose.yml
└── .env
```

---

# Environment Variables

## Backend

```env
DATABASE_URL=postgresql://chroniclex:password@postgres:5432/chroniclex

JWT_SECRET=changeme

ATTACK_DATA_PATH=/data/attack

REPORT_PATH=/reports
```

---

# Docker Compose

## Services

```yaml
version: "3.9"

services:

  frontend:
    build: ./frontend
    ports:
      - "3000:3000"

  backend:
    build: ./backend
    ports:
      - "8000:8000"

  postgres:
    image: postgres:16
    ports:
      - "5432:5432"

  wazuh:
    image: wazuh/wazuh

  suricata:
    image: jasonish/suricata
```

---

# Startup Procedure

## Step 1

Clone repository.

```bash
git clone https://github.com/team/chroniclex.git

cd chroniclex
```

---

## Step 2

Create environment file.

```bash
cp .env.example .env
```

---

## Step 3

Start platform.

```bash
docker compose up -d
```

---

## Step 4

Verify containers.

```bash
docker ps
```

Expected:

```text
chroniclex-frontend
chroniclex-backend
chroniclex-postgres
chroniclex-wazuh
chroniclex-suricata
```

---

# Shutdown Procedure

Stop services.

```bash
docker compose down
```

---

# Data Persistence

## Persistent Volumes

### PostgreSQL

Stores:

* Incidents
* Events
* Genomes
* Similarity Results

---

### Reports

Stores:

* Generated PDFs

---

### Sample Data

Stores:

* Demo Incidents
* Historical Cases

---

# Development Workflow

## Frontend

```bash
cd frontend

npm install

npm run dev
```

---

## Backend

```bash
cd backend

pip install -r requirements.txt

uvicorn app.main:app --reload
```

---

# Demo Mode

ChronicleX supports demo mode.

Purpose:

Provide reliable demonstrations without live telemetry.

---

## Demo Data

Stored under:

```text
sample-data/incidents/
```

---

## Demo Startup

Load pre-generated incidents.

```bash
python scripts/load_demo_data.py
```

---

# Telemetry Sources

## Live Mode

Data generated from:

* Sysmon
* Suricata
* Wazuh

---

## Demo Mode

Data loaded from:

```text
sample-data/
```

---

# Backup Strategy

Export PostgreSQL database.

```bash
pg_dump chroniclex > backup.sql
```

---

# Restore Strategy

```bash
psql chroniclex < backup.sql
```

---

# Security Notes

## Local Deployment Only

Current version is intended for:

* Development
* Testing
* Demonstration

---

## Not Intended For

* Internet exposure
* Production deployment
* Multi-tenant environments

---

# Troubleshooting

## Backend Unavailable

Check:

```bash
docker logs chroniclex-backend
```

---

## Database Connection Failure

Check:

```bash
docker logs chroniclex-postgres
```

---

## Frontend Not Loading

Verify:

```bash
http://localhost:3000
```

---

# Future Deployment Roadmap

## V2

* VPS Deployment
* Reverse Proxy
* TLS

---

## V3

* Cloud Deployment
* Multi-user Support
* Role-Based Access Control

---

# MVP Deployment Goal

A new user should be able to:

```bash
git clone
docker compose up
```

and access:

```text
http://localhost:3000
```

within five minutes.

If deployment requires more than that, the architecture is already becoming more complicated than the problem it is supposed to solve. 
