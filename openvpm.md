---
title: OpenVPM
description: A guide to deploying OpenVPM
published: true
date: '2026-11-30T12:00:00.000Z'
tags: []
editor: markdown
dateCreated: '2026-11-30T12:00:00.000Z'
---

# What is OpenVPM?

**OpenVPM** is an open-source veterinary practice management system (PIMS) that brings appointments, patient records, clinical notes, and billing into one workspace. It is licensed AGPLv3 with no per-provider pricing, and every clinic's data can be exported at any time.

It covers the full day of a clinic: a column-per-doctor appointment calendar, patient and client records with weight history and allergy alerts, SOAP notes, vaccination records and certificates, lab results, prescriptions, invoicing and estimates, inventory with lot and expiration tracking, controlled substance logs, a practice whiteboard, reporting, and a client portal for pet owners. There is also a versioned REST API with scoped keys and signed webhooks, plus an optional AI agent when a model provider is configured.

Under the hood it is a Next.js app backed by PostgreSQL 16 and S3-compatible object storage (PGSTY Silo, a maintained MinIO-compatible server, in the self-hosted stack).

- Website: [openvpm.com](https://openvpm.com/)
- Live demo: [demo.openvpm.com](https://demo.openvpm.com/login)
- Staff guides: [docs.openvpm.com](https://docs.openvpm.com)
- Source: [github.com/evangauer/openvpm](https://github.com/evangauer/openvpm)

> [!WARNING]
> OpenVPM does not publish a prebuilt image. The web container is built from the source repo on your server, and the build needs at least **4 GiB of memory** available to Docker.

# :logos:docker-icon: 1 · Deploy OpenVPM

## 1.1 Prepare the folders

Open a shell on your server and clone the repo into the config folder, then create the data folders:

```bash
mkdir -p /mnt/tank/configs/openvpm/postgres /mnt/tank/configs/openvpm/minio
git clone https://github.com/evangauer/openvpm.git /mnt/tank/configs/openvpm/src
chown -R 568:568 /mnt/tank/configs/openvpm/postgres /mnt/tank/configs/openvpm/minio
```

Generate a session secret and keep it handy for the compose file:

```bash
openssl rand -base64 32
```

## 1.2 Compose file

```yaml
services:
  postgres:
    image: postgres:16-alpine
    container_name: openvpm-postgres
    user: "568:568"
    restart: unless-stopped
    environment:
      POSTGRES_USER: openpims
      POSTGRES_PASSWORD: openpims
      POSTGRES_DB: openpims
    volumes:
      - /mnt/tank/configs/openvpm/postgres:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U openpims"]
      interval: 5s
      timeout: 5s
      retries: 5

  minio:
    image: pgsty/silo:RELEASE.2026-10-26T00-00-00Z
    container_name: openvpm-minio
    user: "568:568"
    restart: unless-stopped
    environment:
      MINIO_ROOT_USER: openpims
      MINIO_ROOT_PASSWORD: openpims123
    volumes:
      - /mnt/tank/configs/openvpm/minio:/data
    command: server /data --console-address ":9001"

  minio-bootstrap:
    image: pgsty/silo:RELEASE.2026-10-26T00-00-00Z
    container_name: openvpm-minio-bootstrap
    depends_on:
      minio:
        condition: service_started
    entrypoint:
      - /bin/sh
      - -ec
      - |
        for attempt in $$(seq 1 60); do
          if mcli alias set local http://minio:9000 openpims openpims123; then
            exec mcli mb --ignore-existing local/openpims
          fi
          sleep 1
        done
        echo "Object storage was not ready after 60 attempts" >&2
        exit 1

  web:
    build:
      context: /mnt/tank/configs/openvpm/src
      dockerfile: apps/web/Dockerfile
    image: openvpm-web:latest
    container_name: openvpm
    restart: unless-stopped
    ports:
      - 3000:3000
    environment:
      DATABASE_URL: "postgresql://openpims:openpims@postgres:5432/openpims"
      NEXTAUTH_SECRET: "paste-your-openssl-secret-here"
      NEXTAUTH_URL: "http://YOUR-SERVER-IP:3000"
      OPENVPM_TRUSTED_PROXY_HOPS: ""
      S3_ENDPOINT: "http://minio:9000"
      S3_ACCESS_KEY: "openpims"
      S3_SECRET_KEY: "openpims123"
      S3_BUCKET: "openpims"
      S3_REGION: "us-east-1"
    depends_on:
      postgres:
        condition: service_healthy
      minio-bootstrap:
        condition: service_completed_successfully

networks:
  default:
    name: openvpm
```

1. Replace `NEXTAUTH_SECRET` with the value from `openssl rand -base64 32`. It must be unique and at least 32 characters, or OpenVPM refuses to sign anyone in.
1. Set `NEXTAUTH_URL` to the address you will open OpenVPM on (your server IP, or your domain if it sits behind a reverse proxy).
1. Deploy the stack. The first start builds the web image, which takes several minutes.

> [!NOTE]
> The `web` container keeps no data of its own, so it runs as the user baked into the image. Everything persistent lives in the `postgres` and `minio` folders. PostgreSQL is pinned to major version 16 and Silo is pinned to the release the project ships with. Do not swap them to `:latest`.

> [!CAUTION]
> The Postgres and Silo credentials above are the project's defaults. They are only safe because neither service publishes a port. Keep it that way, or change the passwords in every place they appear.

## 1.3 Run the database migrations

The image does not migrate the database on its own. With the stack running, run the migrations once from a throwaway Node container on the same network:

```bash
docker run --rm --network openvpm \
  -v /mnt/tank/configs/openvpm/src:/app -w /app \
  -e DATABASE_URL="postgresql://openpims:openpims@postgres:5432/openpims" \
  node:24-alpine sh -c "corepack enable && pnpm install --frozen-lockfile && pnpm db:migrate"
```

Run the same command again after every update (see section 3).

# 2 · Configuration

## 2.1 First sign-in

1. Browse to `http://YOUR-SERVER-IP:3000/register`
1. Create your practice and the first admin account
1. OpenVPM adds a few sample pets so you can look around. Remove them any time under **Settings → Data → Remove sample data**
1. Invite the rest of your team and give each person a role: Admin, Veterinarian, Technician, Front Desk, or Viewer
1. Open **Settings → Guides** for step-by-step walkthroughs inside the app

> [!TIP]
> Self-hosted installs get every feature with no billing. Email reminders, SMS, online payments (Stripe), and the AI agent each need their own provider keys before they do anything. The project's self-hosting guides live in [docs/help](https://github.com/evangauer/openvpm/tree/main/docs/help).

## 2.2 Least-privilege database role

For real clinic data, the project recommends that the app connect as a restricted `openpims_app` role that cannot alter the schema or bypass row-level security. Pick a strong password and run:

```bash
docker run --rm --network openvpm \
  -v /mnt/tank/configs/openvpm/src:/app -w /app \
  -e DATABASE_URL="postgresql://openpims:openpims@postgres:5432/openpims" \
  -e OPENPIMS_APP_DB_PASSWORD="your-strong-password" \
  node:24-alpine sh -c "corepack enable && pnpm install --frozen-lockfile && pnpm db:rls && pnpm db:rls:test"
```

Then change the `web` service's `DATABASE_URL` to `postgresql://openpims_app:your-strong-password@postgres:5432/openpims` and redeploy. Keep using the `openpims` owner account for migrations.

> [!IMPORTANT]
> Before putting a live clinic on it, read the project's [Clinic Pilot Readiness Guide](https://github.com/evangauer/openvpm/blob/main/docs/clinic-pilot-readiness.md) and [open-source release checklist](https://github.com/evangauer/openvpm/blob/main/docs/open-source-release-checklist.md). A working install is not a production-readiness assessment.

## 2.3 Reverse proxy

If OpenVPM sits behind a reverse proxy, set `OPENVPM_TRUSTED_PROXY_HOPS` to the number of proxies in front of it (`1` for a single Nginx Proxy Manager, Caddy, or Traefik; add one more for Cloudflare in front of that). This lets per-IP sign-in limits see real client addresses. When you do this, the app must only be reachable through the proxy: remove the `ports:` entry from `web` and put the proxy on the `openvpm` network, pointing it at `http://openvpm:3000`. Each proxy must also send `X-Forwarded-For`.

## 2.4 Backups

Under **Settings → Data** you can export CSVs or a full JSON database backup of your practice. Uploaded documents and images are not inside that JSON file, so back up the whole `/mnt/tank/configs/openvpm` folder (with snapshots or a backup tool) as well.

# 3 · Updating

```bash
cd /mnt/tank/configs/openvpm/src && git pull
```

1. Rebuild and redeploy the stack so the `web` image picks up the new code
1. Rerun the migration command from section 1.3
