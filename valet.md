---
title: Valet
description: A guide to deploying Valet
published: true
date: '2026-11-30T17:28:08.439Z'
tags: []
editor: markdown
dateCreated: '2026-11-30T12:00:00.000Z'
---

# What is Valet?

**Valet** is a self-hosted, open-source, AI-native homepage for your homelab. Instead of a page of links with status dots, it shows what is happening across your services live (downloads, what's playing, CPU, weather, calendar) and lets you act on it right there. The whole thing is driven by a single `config.yaml`, ships with 185 integrations, and runs as one Node process using about 45 MB of RAM.

The optional assistant can answer questions about your homelab using any OpenAI-compatible server (Ollama, llama.cpp, vLLM, LM Studio, OpenRouter, OpenAI) or Anthropic. Anything it wants to change waits for your approval, it can edit its own config to add cards, and Valet works fine with the AI switched off. There is also a `/wall` display mode for tablets and spare monitors, voice input and output, Telegram chat, and an installable phone app.

- GitHub: [askvalet/valet](https://github.com/askvalet/valet)
- Docs: [askvalet.dev](https://askvalet.dev)
- Live demo: [demo.askvalet.dev](https://demo.askvalet.dev)

# :logos:docker-icon: 1 · Deploy Valet

```yaml
services:
  valet:
    image: ghcr.io/askvalet/valet:latest
    container_name: valet
    user: "568:568"
    restart: unless-stopped
    mem_limit: 512m
    environment:
      TZ: America/New_York
    env_file: /mnt/tank/configs/valet/.env
    volumes:
      - /mnt/tank/configs/valet/config:/config
      - /mnt/tank/configs/valet/data:/app/data
    ports:
      - 7575:7575
    read_only: true
    tmpfs:
      - /tmp
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
```

1. Create the folders and an empty `.env` file, then set ownership:
   ```bash
   mkdir -p /mnt/tank/configs/valet/config /mnt/tank/configs/valet/data
   touch /mnt/tank/configs/valet/.env
   chown -R 568:568 /mnt/tank/configs/valet
   ```
1. Change `TZ` to your time zone.
1. Deploy the stack.
1. Open `http://<your-server-ip>:7575`. On first start Valet writes a starter `config.yaml` and shows a getting-started card.

> [!NOTE]
> The `.env` file must exist even if it is empty. Secrets (API keys, tokens) go in there and are referenced in `config.yaml` as `${NAME}`, so they never sit in the config file itself.

> [!WARNING]
> The upstream Compose file publishes the port as `127.0.0.1:7575:7575` (this machine only). The example above opens it to your whole network. With no sign-in configured anyone who can reach the page can read it, so keep it on a private network or set up sign-in (see 2.2).

# 2 · Configuration

## 2.1 The config file

Everything lives in `/mnt/tank/configs/valet/config/config.yaml`. It has three main parts:

- `integrations` lists what you run. Each block has a name you choose and a `type`.
- `links` holds bookmarks. Each group becomes a widget.
- `layout` decides what is on the page. A widget is written `<name>.<widget>`, so `news.stories` is the `stories` widget of the integration you called `news`.

Edits apply live: save the file and open pages update. A broken edit is reported in the log and the last good config keeps running. Only `auth` and `plugins` need a container restart.

Check the file at any time:

```bash
docker exec valet node dist/server.js config check
docker exec valet node dist/server.js doctor
```

> [!TIP]
> Coming from Homepage, Homarr, Dashy or Heimdall? Valet can import your existing dashboard. See [Bring your dashboard](https://askvalet.dev/start/import/).

## 2.2 Sign-in and read-only mode

By default (`auth: { mode: none }`) Valet is **read-only**: no buttons, and the assistant gets no tools that change anything. To use the controls, pick one of these in `config.yaml`:

| Mode | Use it for |
|------|------------|
| `none` + `trustNetwork: true` | Only your VPN, tailnet or a sign-in proxy can reach Valet |
| `local` | Built-in accounts, kept in `data/users.json` |
| `proxy` | Authelia, Authentik or Tailscale Serve already in front |
| `oidc` | Sign in with an OpenID Connect provider |

For local accounts:

```yaml
auth: { mode: local, secureCookie: false }
```

1. Restart the container after changing `auth`.
1. Find the one-time setup code in the log with `docker logs valet`, or create the account directly:
   ```bash
   docker exec -it valet node dist/server.js user add yourname
   ```

> [!WARNING]
> Session cookies are `Secure` by default, and browsers will not send them over plain `http` to anything other than localhost. If you open Valet over `http://<your-server-ip>:7575`, set `secureCookie: false` as above or sign-in will appear to do nothing.

## 2.3 Allowed hosts

`localhost` and IP addresses always work. If you put Valet behind a domain name, list it or requests get a 421:

```yaml
allowedHosts: [valet.example.com]
```

## 2.4 The assistant

Point the assistant at your model server in `config.yaml`. For a local Ollama:

```yaml
assistant:
  name: Valet
  provider: openai-compatible
  baseURL: http://<ollama-ip>:11434/v1
  model: qwen3:8b
  access: { default: read }
```

`access` sets what the assistant may do per integration: `none`, `read`, `write` or `control`. Write and control actions always ask you first.

## 2.5 Docker containers

To show your containers, Valet reads through a read-only socket proxy. Never mount the Docker socket into Valet itself. Add this service to the same stack and point a `type: docker` integration at `http://valet-dockerproxy:2375`:

```yaml
  valet-dockerproxy:
    image: tecnativa/docker-socket-proxy:latest
    container_name: valet-dockerproxy
    restart: unless-stopped
    environment:
      CONTAINERS: 1
      POST: 0
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    read_only: true
    tmpfs:
      - /run
      - /tmp
      - /var/lib/haproxy
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
```

> [!NOTE]
> With the proxy running, you can have Valet build a config from what is already running. It replaces the untouched starter config, never one you have changed:
> ```bash
> docker compose run --rm valet node dist/server.js init
> ```
