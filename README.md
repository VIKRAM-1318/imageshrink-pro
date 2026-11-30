# ImageShrink Pro V2 — Image Optimization Platform

[![CI/CD Pipeline](https://github.com/VIKRAM-1318/imageshrink-pro/actions/workflows/ci.yml/badge.svg)](https://github.com/VIKRAM-1318/imageshrink-pro/actions/workflows/ci.yml)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688.svg)](https://fastapi.tiangolo.com)
[![License](https://img.shields.io/badge/License-Proprietary-indigo.svg)](#license)

> Intelligent image compression and format conversion SaaS — lossless quality, maximum file size reduction.

---

## Overview

ImageShrink Pro V2 is a production-grade image optimization platform built on FastAPI, Pillow, and Celery. It supports batch processing of up to 1,000 images, format conversion (JPEG, PNG, WebP, AVIF, GIF), and subscription billing via Razorpay/Stripe — with OAuth authentication and async job queuing.

---

## System Architecture

```mermaid
flowchart TD
    Browser["Browser / API Client"]
    subgraph App["FastAPI Application"]
        API["REST API\n/api/v2/*"]
        Auth["OAuth + JWT\n(Google Sign-In)"]
        Queue["Celery Task Queue"]
    end
    subgraph Workers["Compression Workers"]
        Pillow["Pillow + mozjpeg\nCompression Engine"]
        AVIF["AVIF Encoder"]
        WebP["WebP Encoder"]
    end
    DB[(PostgreSQL)]
    Cache[(Redis)]
    Storage["File Storage\n(Local / S3 / R2)"]
    Billing["Razorpay / Stripe\nWebhooks"]

    Browser --> API
    API --> Auth
    API --> DB
    API --> Queue
    Queue --> Cache
    Queue --> Workers
    Workers --> Storage
    Workers --> DB
    Billing --> API
```

---

## Request Lifecycle

```mermaid
sequenceDiagram
    participant Client
    participant API as FastAPI
    participant Queue as Celery/Redis
    participant Worker as Compression Worker
    participant Storage

    Client->>API: POST /api/v2/jobs (images[])
    API->>Queue: enqueue compress_batch(job_id, files[])
    API-->>Client: 202 {job_id}

    Queue->>Worker: dispatch task
    Worker->>Storage: read source images
    Worker->>Worker: Pillow compress + convert
    Worker->>Storage: write optimized images
    Worker->>Queue: update job status=complete

    Client->>API: GET /api/v2/jobs/{job_id}
    API-->>Client: {status, download_url, savings_percent}
```

---

## UI Layout — Web App

```
╔═══════════════════════════════════════════════════════════════╗
║  🗜 ImageShrink Pro               [Sign In] [Dashboard]       ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  Upload Zone                                                  ║
║  ┌────────────────────────────────────────────┐              ║
║  │                                            │              ║
║  │   📂  Drop images here or click to browse  │              ║
║  │       JPEG · PNG · WebP · AVIF · GIF       │              ║
║  │       Max 35 MB per file · 1,000 per batch │              ║
║  │                                            │              ║
║  └────────────────────────────────────────────┘              ║
║                                                               ║
║  Format: [WebP ▼]  Quality: [85]  Mode: [Lossless ○ Lossy ●] ║
║  [Optimize Now]                                               ║
║                                                               ║
║  RESULTS:                                                     ║
║  photo.jpg  2.4 MB → 0.3 MB  (-87%)  [Download] [Preview]   ║
║  banner.png 1.1 MB → 0.2 MB  (-82%)  [Download] [Preview]   ║
╚═══════════════════════════════════════════════════════════════╝
```

---

## API Reference

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/api/v2/auth/google` | Google OAuth login | — |
| POST | `/api/v2/auth/token/refresh` | Refresh JWT | auth |
| POST | `/api/v2/jobs` | Submit batch compression job | auth |
| GET | `/api/v2/jobs/{job_id}` | Poll job status | auth |
| GET | `/api/v2/jobs/{job_id}/download` | Download optimized zip | auth |
| GET | `/api/v2/admin/stats` | Usage and revenue stats | admin |
| POST | `/api/v2/webhooks/razorpay` | Razorpay payment webhook | hmac |
| POST | `/api/v2/webhooks/stripe` | Stripe payment webhook | hmac |

---

## Supported Formats

| Format | Mode | Notes |
|--------|------|-------|
| JPEG | Lossy | Progressive scans, trellis quantization, EXIF preservation |
| PNG | Lossless | Zlib level 9, adaptive filtering, alpha channel |
| WebP | Lossy / Lossless | Animated WebP frame preservation |
| AVIF | Lossy | AV1 image format, configurable effort |
| GIF | Lossless | Frame-by-frame optimization, timing retention |

---

## Project Structure

```
imageshrink-pro/
├── app/                    # FastAPI application
│   ├── api/                # Route handlers (jobs, auth, admin, webhooks)
│   ├── core/               # Config, security, rate limiting
│   ├── models/             # SQLAlchemy ORM models
│   ├── schemas/            # Pydantic request/response schemas
│   └── services/           # Compression engine, billing, storage
├── backend/                # Celery worker tasks
├── tests/                  # pytest test suite (18 tests)
│   ├── test_compression.py
│   ├── test_auth.py
│   └── test_billing.py
├── .env.example            # All required env vars documented
├── Dockerfile
├── docker-compose.yml      # API + Worker + PostgreSQL + Redis
├── nginx.conf              # Reverse proxy config
└── requirements.txt
```

---

## Setup

```bash
# 1. Clone and configure
git clone https://github.com/VIKRAM-1318/imageshrink-pro.git
cd imageshrink-pro
cp .env.example .env
# Edit .env — set SECRET_KEY, DATABASE_URL, REDIS_URL, payment keys

# 2. Run with Docker
docker compose up --build
# API → http://localhost:8000
# Docs → http://localhost:8000/docs (enable ENABLE_API_DOCS=true in .env)

# 3. Run tests
docker compose exec api pytest tests/ -v
```

---

## Security Checklist

- [x] JWT signing key set via `SECRET_KEY` env var — never hardcoded
- [x] Razorpay/Stripe webhook signatures verified before processing
- [x] Gmail OAuth refresh tokens encrypted at rest via Fernet (`GMAIL_TOKEN_ENCRYPTION_KEY`)
- [x] File upload type validated (MIME + magic bytes) before processing
- [x] Rate limiting on upload and auth endpoints
- [x] Admin routes protected by separate `ADMIN_SECRET_KEY`
- [x] `COOKIE_SECURE=true` enforced in production

---

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `SECRET_KEY` | 32-byte hex for JWT signing | Yes |
| `DATABASE_URL` | PostgreSQL connection string | Yes |
| `REDIS_URL` | Redis connection string | Yes |
| `RAZORPAY_KEY_ID` / `_SECRET` | Payment keys | Optional |
| `STRIPE_SECRET_KEY` | Stripe key | Optional |
| `GMAIL_CLIENT_ID` / `_SECRET` | OAuth email client | Optional |
| `GOOGLE_AUTH_CLIENT_ID` | Google Sign-In | Optional |
| `USE_S3_STORAGE` | Enable S3/R2 storage | No (default: local) |
