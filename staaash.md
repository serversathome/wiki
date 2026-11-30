---
title: Staaash
description: A guide to deploying Staaash
published: true
date: '2026-11-30T12:00:00.000Z'
tags: []
editor: markdown
dateCreated: '2026-11-30T12:00:00.000Z'
---

# What is Staaash?

**Staaash** is a free, open-source drive for your homelab. Your photos, documents and music live as plain files on your own disk, and you reach them from a browser, a desktop sync app, or a share link. It is AGPL-3.0 licensed, needs no cloud account, and runs as three containers: the web app, a background worker, and PostgreSQL.

Highlights:

- **Open everything in the browser**: photos (HEIC too), videos, music, PDFs and text preview right away on a laptop or a phone
- **Share links**: share a folder in two clicks with an end date, a password, or downloads turned off. Visitors need no account, and a photo folder opens as a gallery
- **Multi-user**: invite family and friends, each with a private space and an optional storage limit. Even the owner cannot browse someone else's files in the app
- **Desktop sync**: apps for Windows, macOS and Linux keep a local folder and your drive in sync (two-way, download-only or upload-only)
- **Search with OCR**: text, PDFs, Office files and books are indexed, and scanned PDFs or pictures can be read with Tesseract
- **Single sign-on** with Pocket ID, Authentik, Authelia, Keycloak or any OIDC provider
- **Built not to lose files**: uploads and moves never end half done, and files on disk are normal files you can copy out

Website and docs: [staaash.org](https://staaash.org/) · Source: [github.com/itsmeares/staaash](https://github.com/itsmeares/staaash) · Demo: [demo.staaash.org](https://demo.staaash.org/)

# :logos:docker-icon: 1 · Deploy Staaash

```yaml
services:
  staaash:
    image: ghcr.io/itsmeares/staaash:latest
    container_name: staaash_server
    user: "568:568"
    restart: unless-stopped
    ports:
      - 2113:2113
    environment:
      NODE_ENV: production
      PORT: "2113"
      DATABASE_URL: postgresql://postgres:changeme@db:5432/staaash
      UPLOAD_LOCATION: /data/files
      # STAAASH_PUBLIC_URL: https://drive.example.com
    volumes:
      - /mnt/tank/configs/staaash/library:/data/files
    depends_on:
      db:
        condition: service_healthy

  worker:
    image: ghcr.io/itsmeares/staaash:latest
    container_name: staaash_worker
    user: "568:568"
    restart: unless-stopped
    command: node /worker/dist/index.js
    environment:
      NODE_ENV: production
      DATABASE_URL: postgresql://postgres:changeme@db:5432/staaash
      UPLOAD_LOCATION: /data/files
    volumes:
      - /mnt/tank/configs/staaash/library:/data/files
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:18-alpine
    container_name: staaash_postgres
    user: "568:568"
    restart: unless-stopped
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: changeme
      POSTGRES_DB: staaash
    volumes:
      - /mnt/tank/configs/staaash/postgres:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d staaash"]
      interval: 5s
      timeout: 5s
      retries: 10
      start_period: 10s
```

1. Create the folders and give them to the apps user:
   ```bash
   mkdir -p /mnt/tank/configs/staaash/library /mnt/tank/configs/staaash/postgres
   chown -R 568:568 /mnt/tank/configs/staaash
   ```
1. Replace `changeme` with a strong password in **all three places** (both `DATABASE_URL` lines and `POSTGRES_PASSWORD`). Use letters and numbers only. You can make one with `openssl rand -hex 24`.
1. Deploy the stack. The server runs the database migrations on start, and the worker waits for them.
1. Open `http://<your-server-ip>:2113` and **create your account immediately**.

> [!CAUTION] Create the owner account right away
> The first account created becomes the **owner**. Until you create it, anyone who can reach port 2113 can take the owner account. Do not forward the port to the internet before that step.

> [!WARNING] Set the database password once
> PostgreSQL keeps the password it was first created with. Changing it after the first start stops Staaash from connecting to the database.

> [!NOTE]
> Staaash is a drive, not a backup. It protects against crashes and interrupted moves, but a dead disk can still take your files. Back up `library` and `postgres` together; they must always stay a matching pair.

> [!TIP]
> Point `library` at an existing dataset (for example `/mnt/tank/staaash`) if you want your files outside the configs folder. Decide this **before** the first start, since moving it later means stopping the stack and moving both folders.

# 2 · Configuration

## 2.1 First Steps

1. Sign in with the owner account you just created.
1. Open **Admin** → **Settings** to adjust uploads (largest file, upload time limits), media previews, sessions, downloads, search, updates, scheduling and the worker. Changes apply right away.
1. Open **Admin** → **Users** → **Invite** to add people:
   1. Enter their email and pick **Member** or **Admin**
   1. Optionally set a **Storage limit**
   1. Type a password or leave it empty to generate one, and keep **Change it at first sign-in** on
   1. Press **Invite** and send them the sign-in details yourself (Staaash does not send email; details are shown only once)

## 2.2 Search and OCR

Under **Admin** → **Settings** → **Search** you can choose whether to read scans: **Off**, **Scanned PDFs**, or **PDFs and pictures**, plus which languages to read.

> [!WARNING]
> OCR takes 3 to 7 seconds per page on one CPU core, and each extra language makes every page slower. **PDFs and pictures** scans every photo in every drive, which can take days on a large library. Pick only the languages your papers are written in.

## 2.3 Remote Access and Share Links

To use Staaash outside your home, put it behind a reverse proxy (such as [Cloudflare Tunnels](/CloudflareTunnels)) and set `STAAASH_PUBLIC_URL` on the `staaash` service to your public address, for example `https://drive.example.com`. Share links use this address. Without it, links use whatever address the person created them from.

## 2.4 Single Sign-On (OIDC)

Staaash works with any OpenID Connect provider. In your provider, create a client with the callback URL `https://<your-domain>/api/auth/oidc/callback`, then add these to the `staaash` service environment (`STAAASH_PUBLIC_URL` is required):

```yaml
      STAAASH_PUBLIC_URL: https://drive.example.com
      OIDC_ISSUER_URL: https://id.example.com
      OIDC_CLIENT_ID: paste-the-client-id
      OIDC_CLIENT_SECRET: paste-the-client-secret
      OIDC_PROVIDER_NAME: Pocket ID
```

Optional settings: `OIDC_AUTO_REGISTER`, `OIDC_DEFAULT_STORAGE_LIMIT_GB`, `OIDC_ADMIN_GROUP` and `OIDC_PASSWORD_LOGIN`. See the [Single Sign-On guide](https://staaash.org/docs/single-sign-on/) for details.

## 2.5 Desktop App

The desktop sync app keeps a folder on your computer in sync with your drive and lives in the tray. Download it for Windows, macOS or Linux (AppImage, DEB, RPM) from the [latest release](https://github.com/itsmeares/staaash/releases/latest). It needs a Staaash 2.0 server.

> [!NOTE]
> The installers are not code signed yet. The [desktop app guide](https://staaash.org/docs/desktop-app/) shows how to open them the first time.
