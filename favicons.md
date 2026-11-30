---
title: Favicons
description: A guide to deploying Favicons
published: true
date: '2026-11-30T12:00:00.000Z'
tags: []
editor: markdown
dateCreated: '2026-11-30T12:00:00.000Z'
---

# What is Favicons?

**Favicons** (the engine behind [favicons.page](https://favicons.page)) is a small, self-hostable API that returns any website's icon as a clean, sanitized SVG with colours that fit both light and dark themes. Ask for `/color/github.com` and you get an edge-to-edge vector icon, with response headers carrying the badge, text and mask colours to put around it.

It tries the site owner's BIMI mail logo first, then the site's own icons and manifests, and traces bitmaps into smooth vectors so even a 32 px `favicon.ico` scales to any size. It can draw ready-made badges (rounded square or iOS-style superellipse) that follow the viewer's theme, serve monochrome masks you tint with CSS, and optionally serve icons of self-hosted apps by name from catalogs like selfh.st, Simple Icons and Dashboard Icons. That makes it a great icon source for dashboards like Homepage and Glance. Every image is decoded in a throw-away sandbox with no files, network or exec, and the whole thing runs in about 50 MB of RAM from a 9 MB image.

- **GitHub:** [peleda-app/favicons](https://github.com/peleda-app/favicons)
- **Docs:** [favicons.page/docs](https://favicons.page/docs/)

# :logos:docker-icon: 1 · Deploy Favicons

Favicons runs as two containers from the same image: the `api`, and an isolated `renderer` with no network, a read-only root and no capabilities. They talk over a shared socket folder.

```yaml
x-hardening: &hardening
  read_only: true
  cap_drop: [ALL]
  security_opt: ["no-new-privileges:true"]
  user: "568:568"
  restart: unless-stopped

services:
  api:
    <<: *hardening
    image: favicons/favicons:latest
    container_name: favicons
    ports:
      - 8080:8080
    environment:
      FAVICONS_RENDER__SANDBOX: socket
      FAVICONS_RENDER__SOCKET_PATH: /run/favicons/render.sock
      FAVICONS_CACHE__STORAGE: /var/cache/favicons
    volumes:
      - /mnt/tank/configs/favicons/socket:/run/favicons
      - /mnt/tank/configs/favicons/cache:/var/cache/favicons
    pids_limit: 256
    mem_limit: 512m
    depends_on:
      - renderer

  renderer:
    <<: *hardening
    image: favicons/favicons:latest
    container_name: favicons-renderer
    command: ["render-server"]
    network_mode: none
    environment:
      FAVICONS_RENDER__SOCKET_PATH: /run/favicons/render.sock
    volumes:
      - /mnt/tank/configs/favicons/socket:/run/favicons
    pids_limit: 32
    mem_limit: 512m
    cpus: 1
```

1. Create the folders and give them to the app user:
   ```bash
   mkdir -p /mnt/tank/configs/favicons/{cache,socket}
   chown -R 568:568 /mnt/tank/configs/favicons
   ```
1. Deploy the compose file
1. Test it with `curl -sI http://<your-server-ip>:8080/color/github.com`. You should get `HTTP/1.1 200 OK` with `content-type: image/svg+xml` and a set of `x-icon-*` headers

> [!NOTE]
> The image is also published as `ghcr.io/peleda-app/favicons:latest`. There is also a bigger `ghcr.io/peleda-app/favicons.page` image that is what runs the public site: the same API with every catalog and the icons of the top 100 000 sites prerendered.

> [!NOTE]
> There is no web UI. The server is the API only, and `/` answers with a small JSON pointer.

# 2 · Configuration

## 2.1 Using Icons

Every icon is one URL. No key, no query parameters, and CORS is open:

| URL | Returns |
|-----|---------|
| `/color/{domain}` | The site's icon as a full-colour SVG |
| `/mono/{domain}` | A single-colour mask to tint with CSS |
| `/color/{domain}/superellipse` | The icon on an iOS-style badge that follows the viewer's light or dark theme |
| `/color/{domain}/superellipse/dark` | The same badge pinned to one theme (`/light` or `/dark`) |
| `/color/{catalog}/{slug}` | An app icon by name from a catalog (see 2.2) |

```html
<img src="http://<your-server-ip>:8080/color/github.com/superellipse" width="40" height="40" alt="">
```

For a monochrome toolbar icon, use the mask and tint it:

```css
.icon {
  background: currentColor;
  mask: url(http://<your-server-ip>:8080/mono/github.com) center / contain no-repeat;
}
```

> [!TIP]
> Any dashboard that takes an icon URL works. Point [Homepage](https://gethomepage.dev) or [Glance](/glance) at your instance and every service gets a matching, theme-aware icon.

## 2.2 Custom Config and App Catalogs

Out of the box only domains are served. To serve self-hosted app icons by name (for example `/color/selfhst/jellyfin`), you need a config file with catalogs enabled.

1. Download the example config into your config folder:
   ```bash
   curl -o /mnt/tank/configs/favicons/config.toml https://raw.githubusercontent.com/peleda-app/favicons/main/config.example.toml
   chown 568:568 /mnt/tank/configs/favicons/config.toml
   ```
1. Open `config.toml` and uncomment the `[[catalogs]]` blocks you want (`selfhst`, `simple-icons`, `dashboard-icons`, `devicon`, `fluent-emoji`, `thesvg`)
1. Add this line under the `volumes:` of the `api` service:
   ```yaml
      - /mnt/tank/configs/favicons/config.toml:/etc/favicons/config.toml:ro
   ```
1. Redeploy the stack
1. Visit `http://<your-server-ip>:8080/catalogs.json` to confirm your catalogs are loaded

Every key in `config.toml` can also be set as an environment variable in the form `FAVICONS_<SECTION>__<KEY>`, for example `FAVICONS_FETCH__WORKERS=4`.

## 2.3 Useful Settings

| Setting | What it does |
|---------|--------------|
| `cache.max_disk_bytes` / `cache.max_disk_entries` | Caps the local disk cache; least recently used domains are deleted first |
| `server.public_url` | The public origin used in `llms.txt`, `openapi.json` and the `/` pointer |
| `client_ip.source` | Set to `x-forwarded-for`, `x-real-ip` or `cf-connecting-ip` when behind a trusted reverse proxy |
| `policy.blocklists` | Hosts, adblock or plain-domain lists of sites to refuse |
| `fetch.workers` | Outbound fetch workers; keep it at 4 to 8 on small boxes |
| `upstream.providers` | Optional fallback icon services, off by default |

> [!WARNING]
> If you put Favicons behind a reverse proxy, set `client_ip.source` to match the header your proxy sets. Otherwise every request looks like it comes from the proxy and the per-subnet rate limit applies to everyone at once.
