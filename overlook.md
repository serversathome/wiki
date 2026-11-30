---
title: Overlook
description: A guide to deploying Overlook
published: true
date: '2026-11-30T17:27:17.253Z'
tags: []
editor: markdown
dateCreated: '2026-11-30T12:00:00.000Z'
---

# What is Overlook?

**Overlook** is a read-only status page for your whole homelab. It reads the tools you already run (check engines like Gatus and Uptime Kuma, Proxmox VE, Docker, AdGuard Home, Pi-hole, Immich, Jellyfin, the \*arr apps and many more) and lays them out on one fixed page: what is wrong right now, how each area (Servers, Network, Storage, Apps) is doing, a figure from each source for today, what happened this week, your apps and tools as links, and your chores.

It is deliberately hands-off. Overlook only sends GET requests, never runs a check or sends an alert of its own, keeps no database, and calls nothing you did not name in its config. There are no widgets to arrange: your config says which sources fill the page, never where things go. An optional MCP endpoint lets an AI agent read what the page shows. Try the [live demo](https://bnlqn.github.io/overlook/) or browse the [GitHub repo](https://github.com/bnlqn/overlook).

# :logos:docker-icon: 1 · Deploy Overlook

```yaml
services:
  overlook:
    image: ghcr.io/bnlqn/overlook:latest
    container_name: overlook
    user: "568:568"
    restart: unless-stopped
    ports:
      - 8080:8080
    environment:
      TZ: America/New_York
    volumes:
      - /mnt/tank/configs/overlook:/etc/overlook:ro
    read_only: true
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
```

1. Create the config folder and give it to the app user:
   ```bash
   mkdir -p /mnt/tank/configs/overlook
   chown 568:568 /mnt/tank/configs/overlook
   ```
1. Set `TZ` to your time zone. Overlook uses it to decide when "today" starts for its daily figures.
1. Deploy the stack and open `http://<your-host>:8080`. With no config yet, Overlook shows its setup page.

> [!NOTE]
> The config folder is mounted **read-only** on purpose. Overlook writes nothing and has no volume of its own, so `read_only`, `cap_drop` and `no-new-privileges` all come straight from the project's own compose example. You save the config files into `/mnt/tank/configs/overlook` yourself, from the host.

> [!CAUTION]
> Overlook has **no accounts and no login**. Anyone who can open the page sees your hosts, names and problems (never your keys). Keep it on your LAN or VPN, or put it behind your reverse proxy's own authentication. If you do, let `/apple-touch-icon.png` through so iPhones can fetch the home screen icon.

# 2 · Configuration

## 2.1 Initial Setup

1. The setup page first asks for a one-time code that Overlook writes to its log when it starts. Grab it with:
   ```bash
   docker logs overlook
   ```
1. Pick the tools your homelab runs, give each its address and key, and click to try them.
1. From the sources that answered, the setup page builds two files: `overlook.yaml` and a `.env` holding the keys. Download both.
1. Copy them into `/mnt/tank/configs/overlook`. Browsers drop the leading dot when saving, so rename `env` back to `.env`.
1. Lock down the keys file, then restart the container:
   ```bash
   chown 568:568 /mnt/tank/configs/overlook/.env
   chmod 600 /mnt/tank/configs/overlook/.env
   docker restart overlook
   ```
1. The setup page, if still open, turns into the overview.

> [!NOTE]
> The setup page only exists while there is no `overlook.yaml`. A config that exists but is wrong (even an empty one) stops Overlook and the log says why. Overlook also refuses keys it does not recognise, so a typo fails loudly instead of being ignored.

## 2.2 Writing the Config by Hand

You can skip the setup page and write the files yourself. The full list of sources with comments is in [`overlook.example.yaml`](https://github.com/bnlqn/overlook/blob/main/overlook.example.yaml).

```yaml
# /mnt/tank/configs/overlook/overlook.yaml
sources:
  gatus:
    - url: http://gatus.example.com:8080
  proxmox:
    - url: https://pve.example.com:8006
      token: overlook@pve!overlook
      secret: ${PROXMOX_SECRET}
      ca: /etc/overlook/pve-root-ca.pem

apps:
  - name: Photos
    url: https://photos.example.com
    icon: immich.svg
    check: Photos
```

```bash
# /mnt/tank/configs/overlook/.env
PROXMOX_SECRET=00000000-0000-0000-0000-000000000000
```

- Any `${VAR}` in the config is read from `.env` or from the container's environment (the environment wins), so `overlook.yaml` itself holds no secrets.
- Each adapter takes a list, so two Pi-hole servers are two entries under `pihole:`, each with its own `name`.
- `apps:` and `tools:` become the links in the sidebar. `check` is the name of a check in your check engine and lights the link's status dot.
- Custom icons go in an `icons/` folder next to the config, and a `custom.css` beside it overrides the page's colours, sizes and fonts.

The README lists what each adapter reads and the least-privileged key it needs, so give Overlook read-only users wherever the source supports them.

> [!WARNING] TrueNAS cannot be a source
> Overlook cannot read TrueNAS itself, since TrueNAS 27 removes the REST API and leaves only a WebSocket. You can still run Overlook on TrueNAS and add your TrueNAS UI as a link under `tools:`.

## 2.3 Reading Docker

Docker's API has no read-only access, so Overlook only reads it through a socket proxy that lets container reads through and refuses everything else:

```yaml
services:
  socket-proxy:
    image: lscr.io/linuxserver/socket-proxy:latest
    container_name: socket-proxy
    restart: unless-stopped
    environment:
      CONTAINERS: "1"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    read_only: true
    tmpfs:
      - /run
    ports:
      - 2375:2375
```

Then point Overlook at it:

```yaml
sources:
  docker:
    - url: http://socket-proxy:2375
      name: Media
```

> [!CAUTION]
> Do not expose port `2375` beyond the hosts that need it. Keep the proxy on a private network with Overlook.

## 2.4 AI Agents through MCP

Overlook can answer the Model Context Protocol at `/mcp` with six read-only tools (`problems`, `area`, `today`, `this_week`, `chores` and `apps_and_tools`). It is off by default because the model behind your agent will see your hostnames and problems. To turn it on, add this to `overlook.yaml` and restart:

```yaml
mcp: true
```

Then add it to your agent, for example in Claude Code:

```bash
claude mcp add --transport http overlook http://<your-host>:8080/mcp
```
