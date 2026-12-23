---
title: Cinephage
description: A guide to deploying Cinephage
published: true
date: '2026-12-23T16:00:04.000Z'
tags: []
editor: markdown
dateCreated: '2026-01-15T15:03:39.889Z'
---

# What is Cinephage?

**Cinephage** is an all-in-one, self-hosted media management application that consolidates the functionality of Radarr, Sonarr, Lidarr, Prowlarr, Bazarr, and Overseerr into a single unified platform. The name comes from the Greek *cine* (film) + *phage* (to devour) — a film devourer.

Instead of juggling multiple *arr apps with their own databases and configurations, Cinephage gives you one database, one interface, and one configuration to manage your entire media workflow. It features built-in indexer support, smart quality scoring, music library management, media requests, live TV, and automated subtitle fetching from 13 providers.

Key highlights include `.strm` file support for streaming without downloading, Torznab/Newznab support for external indexer integration, support for multiple download clients (qBittorrent, Transmission, Deluge, SABnzbd, NZBGet, and more), and automated monitoring for missing content and quality upgrades.

> [!WARNING]
> Cinephage is currently a **work in progress**. Early adopters are welcome, but expect some rough edges. Check the [GitHub repo](https://github.com/Cinephage/Cinephage) for the latest status.

# :logos:docker-icon: 1 · Deploy Cinephage

```yaml
services:
  cinephage:
    image: ghcr.io/cinephage/cinephage:latest
    container_name: cinephage
    restart: unless-stopped
    init: true
    shm_size: 256m
    security_opt:
      - no-new-privileges:true
    ports:
      - "3000:3000"
    environment:
      - PUID=568
      - PGID=568
      - TZ=America/New_York
      - ORIGIN=http://10.99.0.242:3000
      - BETTER_AUTH_SECRET=CHANGEME
    volumes:
      - /mnt/tank/configs/cinephage:/config
      - /mnt/tank/media:/media
```

::block-steps
1. Replace `CHANGEME` with the output of `openssl rand -hex 32` (required)
2. Replace `10.99.0.242` in `ORIGIN` with your server's IP, or your public URL if you use a reverse proxy
3. Deploy the stack
::

> [!NOTE]
> The project moved to `ghcr.io/cinephage/cinephage`. The old `ghcr.io/moldytaint/cinephage` image no longer gets updates, so change the image name if you deployed it before. Back up `/mnt/tank/configs/cinephage` first.
>
> `shm_size` gives the built-in captcha-solving browser enough shared memory. Without it, the browser can crash.

> [!WARNING]
> Both Cinephage and your download client must mount the **same download directory** for imports to work correctly. This compose expects your downloads to live under `/mnt/tank/media`, so hardlinks work too.


# 2 · Configuration

## 2.1 Initial Setup (Setup Wizard)

On first launch, Cinephage will walk you through a setup wizard:

::block-steps
1. **TMDB API Key** — Get a free API key at [themoviedb.org/settings/api](https://www.themoviedb.org/settings/api). This is used for all metadata, artwork, and content discovery.
2. **Download Client** — Configure your download client connection (qBittorrent, SABnzbd, NZBGet, etc.). Make sure the download directory matches what you mounted in the compose file.
3. **Root Folders** — Set up your root folders for movies and TV shows (e.g., `/media/movies` and `/media/tv`).
4. **Indexers** — Enable the built-in indexers you want to use, or add Torznab/Newznab endpoints for Prowlarr/Jackett integration.
::

## 2.2 Quality Profiles

Cinephage includes 4 built-in quality profiles that score releases across 100+ format attributes:

| Profile | Description |
|---------|-------------|
| **Best** | Highest quality — prefers remuxes, lossless audio, HDR |
| **Efficient** | Good balance of quality and file size |
| **Micro** | Smallest file sizes while maintaining watchable quality |
| **Streaming** | Optimized for streaming-friendly formats |
{.dense}

Custom quality profiles are currently a work in progress.

## 2.3 Subtitles

Cinephage supports 13 subtitle providers. Subtitles can be configured to auto-search on import with language profile preferences. Navigate to **Settings → Subtitles** to configure your preferred providers and languages.

## 2.4 Monitoring

Cinephage can automatically search for missing content, quality upgrades, new episodes, and items not meeting your quality cutoff. Configure monitoring schedules under **Settings → Monitoring**.

> [!NOTE]
> Monitoring is currently marked as **experimental** and may have bugs. Keep an eye on logs if you enable automated tasks.



# ![](/_files/patreon-light.png =28x) 4 · Video
[![](/2026-02-25-cinephage-the-all-in-one-app-promo-card.png)](https://www.patreon.com/posts/cinephage-all-in-150415696)
