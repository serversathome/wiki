---
title: OdoDash
description: A guide to deploying OdoDash
published: true
date: '2026-11-30T12:00:00.000Z'
tags: []
editor: markdown
dateCreated: '2026-11-30T12:00:00.000Z'
---

# What is OdoDash?

**OdoDash** is a self-hosted vehicle management dashboard for tracking fuel, expenses, maintenance, trips and reminders across every car, van, motorbike or scooter in the household. It is a designer-led fork of [May](https://github.com/dannymcc/may) that keeps May's data model, REST API and import format (so May backups restore directly) and adds a redesigned, mobile-friendly interface with light and dark themes and a custom accent colour.

Features include:

- **Fuel and EV charging** logs with automatic consumption (L/100km, MPG) and favourite stations
- **Expenses** by category, plus recurring payments such as insurance and tax
- **Maintenance and tires** scheduled by mileage, hours or date, with tire set history
- **Reminders** by email, ntfy, Pushover or webhook
- **Documents and receipts** attached to vehicles, fuel logs and expenses
- **Analytics and PDF reports** with spending trends and consumption charts
- **Integrations** with Home Assistant, Telegram fuel logging, calendar subscriptions and a REST API
- **Import and export** from May backups and Fuelly CSV, export to JSON and CSV
- Per-user units, currency, date format and 20 languages, installable as a PWA

A public demo is at [ododashdemo.moshiur.space](https://ododashdemo.moshiur.space/) (login `demo` / `demo`). Source is on [GitHub](https://github.com/moshiur-hridoy/OdoDash) and the project site is [moshiur-hridoy.github.io/OdoDash](https://moshiur-hridoy.github.io/OdoDash/).

# :logos:docker-icon: 1 · Deploy OdoDash

```yaml
services:
  ododash:
    image: ghcr.io/moshiur-hridoy/ododash:latest
    container_name: ododash
    restart: unless-stopped
    ports:
      - 5050:5050
    environment:
      - PUID=568
      - PGID=568
      - SECRET_KEY=your-long-random-string
      - DATABASE_URL=sqlite:////app/data/may.db
      - UPLOAD_FOLDER=/app/data/uploads
      # - ADMIN_PASSWORD=your-secure-password
    volumes:
      - /mnt/tank/configs/ododash:/app/data
```

1. Create the config folder and set its owner:
   ```bash
   mkdir -p /mnt/tank/configs/ododash
   chown 568:568 /mnt/tank/configs/ododash
   ```
1. Generate a secret key with `openssl rand -hex 32` and paste it into `SECRET_KEY`
1. Deploy the stack
1. Open `http://<your-server-ip>:5050`

> [!WARNING]
> Do not add `user: "568:568"` to this container. The entrypoint starts as root, remaps its internal user to `PUID`/`PGID`, fixes ownership of `/app/data`, runs database migrations and then drops privileges. Set `PUID` and `PGID` instead, as above.

> [!NOTE]
> `SECRET_KEY` is optional. Leave it empty and OdoDash generates one on first start and saves it to `.secret_key` in the data folder. Example values such as `change-me-in-production` are ignored and replaced with a generated key.

# 2 · Configuration

## 2.1 First Login

1. Sign in with the username `admin`
1. Unless you set `ADMIN_PASSWORD`, the generated password is printed once in the container logs:
   ```bash
   docker logs ododash
   ```
1. Change the password straight after your first login
1. Add your first vehicle, then log fuel, trips, expenses and reminders from its page

> [!TIP]
> Units, currency, date format and language are per user, so one person can use miles and gallons while another uses kilometres and litres.

## 2.2 PostgreSQL

SQLite is the default and works well for a household. To use PostgreSQL instead, point `DATABASE_URL` at your database, for example `postgresql://user:password@host:5432/may`.

## 2.3 HTTPS and Reverse Proxy

If you only reach OdoDash through HTTPS (for example behind a reverse proxy or a Cloudflare Tunnel), add `COOKIE_SECURE=true` so login cookies are only sent over HTTPS. Leave it off if you open OdoDash over plain HTTP, or you will not stay signed in.

To stop the sidebar from checking GitHub for new releases, add `CHECK_FOR_UPDATES=false`.

## 2.4 Home Assistant

Every vehicle can become a Home Assistant device with odometer, consumption, cost and last-fill sensors.

1. In OdoDash, go to **Settings → Integrations → Home Assistant** and click **Create Home Assistant key**
1. Install the [OdoDash integration](https://github.com/moshiur-hridoy/ododash-homeassistant) through HACS and restart Home Assistant
1. Add the OdoDash integration and paste the server address and key shown in the same Settings panel

## 2.5 Migrating from May

OdoDash keeps May's data model and import format. Go to **Settings → Integrations → Import Data** and use **Restore May Backup** to bring data across from May or another OdoDash instance. The restore merges into the account you are signed in as. Imports from Hammond and Fuelly live in the same place.
