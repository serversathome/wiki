---
title: Inkvoice
description: A guide to deploying Inkvoice
published: true
date: '2026-11-30T17:32:52.403Z'
tags: []
editor: markdown
dateCreated: '2026-11-30T12:00:00.000Z'
---

# What is Inkvoice?

**Inkvoice** is an open-source invoicing app for freelancers and small teams. It handles invoices, quotes, recurring invoices and credit notes with customizable PDF templates, takes online payments through Stripe and PayPal, and tracks expenses with multi-currency support and CSV-exportable reports.

It also supports German and French e-invoicing (XRechnung, ZUGFeRD, Factur-X) and PEPPOL, multiple users with roles, OIDC single sign-on and five languages. Everything lives in a single SQLite file and the container uses around 50 MB of RAM. There are companion [iOS](https://apps.apple.com/app/id6821815185) and [Android](https://play.google.com/store/apps/details?id=com.pigontech.inkvoice) apps, and you can try the [live demo](https://demo.inkvoice.app) with `demo` / `demo`.

# :logos:docker-icon: 1 · Deploy Inkvoice

```yaml
services:
  inkvoice:
    image: ghcr.io/pigontech/inkvoice:latest
    container_name: inkvoice
    user: "568:568"
    restart: unless-stopped
    pull_policy: always
    mem_limit: 512m
    ports:
      - 3000:3000
    environment:
      ADMIN_USER: admin
      ADMIN_PASS: change-me-please
      JWT_SECRET: paste-a-random-string-of-32-plus-characters
      DATABASE_PATH: /app/data/invoice.db
      COOKIE_SECURE: "false"
      # PUBLIC_BASE_URL: https://invoices.example.com
    volumes:
      - /mnt/tank/configs/inkvoice:/app/data
```

1. Create the config folder and give it to the app user:
   ```bash
   mkdir -p /mnt/tank/configs/inkvoice
   chown 568:568 /mnt/tank/configs/inkvoice
   ```
1. Generate a signing secret with `openssl rand -base64 48` and paste it into `JWT_SECRET`
1. Set `ADMIN_PASS` to a strong password of your own
1. Deploy the stack and open `http://<your-server-ip>:3000`
1. Sign in as `admin` with the password you set

> [!WARNING]
> Inkvoice refuses to start without a `JWT_SECRET` of at least 32 characters, and it will not create the first admin account without an `ADMIN_PASS`. Both admin variables are only read on the very first start. Change the password later inside the app.

> [!NOTE]
> Keep the `mem_limit: 512m` line. Bun sizes its heap to the memory it can see, so the cap keeps it in check.

# 2 · Configuration

## 2.1 HTTPS and Cookies

`COOKIE_SECURE` defaults to `true`, which marks the session cookie Secure. Browsers drop that cookie on any plain http address other than `localhost`, so logins silently fail. That is why the compose above sets it to `false` for LAN access.

When you put Inkvoice behind a reverse proxy with HTTPS:

1. Set `COOKIE_SECURE: "true"` and `ENABLE_HSTS: "true"`
1. Set `PUBLIC_BASE_URL` to the public https address so e-mailed invoice, quote, portal and password-reset links, payment return URLs and the SSO redirect point at it
1. Leave `TRUST_PROXY` at its default of `private` if the proxy runs on the same host or Docker network. Use `true` for a proxy on another public host, or `cloudflare` if only Cloudflare can reach the server

> [!TIP]
> If you do not set `PUBLIC_BASE_URL`, you can set the public address in the app under **Settings → Public URL** instead.

## 2.2 Email

Add these variables to send invoices and quotes by email:

| Variable | Default | Description |
|----------|---------|-------------|
| `SMTP_HOST` | | SMTP server hostname |
| `SMTP_PORT` | `587` | SMTP server port |
| `SMTP_USER` | | SMTP username |
| `SMTP_PASS` | | SMTP password |
| `SMTP_FROM` | | Sender email address |
| `SMTP_SECURE` | `false` | Use TLS (set to `true` for port 465) |

## 2.3 Online Payments

Stripe and PayPal let customers pay straight from the public invoice link. Configure either gateway or both, then enable it per workspace under **Settings → Payments**.

| Variable | Description |
|----------|-------------|
| `STRIPE_SECRET_KEY` | Stripe secret key (`sk_...`) |
| `STRIPE_PUBLISHABLE_KEY` | Stripe publishable key (`pk_...`) |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook signing secret (`whsec_...`) |
| `PAYPAL_CLIENT_ID` | PayPal REST app client ID |
| `PAYPAL_SECRET` | PayPal REST app secret |
| `PAYPAL_WEBHOOK_ID` | PayPal webhook ID |
| `PAYPAL_ENV` | `sandbox` (default) or `live` |

> [!NOTE]
> Payments are confirmed server-side through webhooks, so a gateway without its webhook secret or ID will not show up as an option. Webhooks also need Inkvoice reachable from the internet over HTTPS.

## 2.4 Single Sign-On

Any standard OIDC provider (Authentik, Authelia, Keycloak, Entra ID, Google Workspace and others) can be the sign-in source. Setting `OIDC_ISSUER_URL` (must be https), `OIDC_CLIENT_ID` and `OIDC_CLIENT_SECRET` turns it on, and everything else is discovered from the provider. See the [configuration docs](https://docs.inkvoice.app/guide/configuration) for the remaining options.

## 2.5 Backups and Updates

All of Inkvoice's state lives in one SQLite file, `/mnt/tank/configs/inkvoice/invoice.db`. Back up that file (or snapshot the dataset) and you have everything. SQLite allows safe reads while the app is running.

Database migrations run automatically on startup, so updating is just pulling the new image and redeploying.

> [!TIP]
> `latest` tracks the `main` branch. For a steadier setup, pin a release tag such as `ghcr.io/pigontech/inkvoice:0.4.0`.
