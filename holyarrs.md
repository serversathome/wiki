---
title: HolyArrs
description: A guide to deploying HolyArrs
published: true
date: '2026-12-21T18:41:32.075Z'
tags: []
editor: markdown
dateCreated: '2026-11-30T12:00:00.000Z'
---

# What is HolyArrs?

**HolyArrs** is one self-hosted app for your shows, movies and music. It takes the jobs normally spread across Sonarr, Radarr, Lidarr, Bazarr, Prowlarr and Seerr and puts them behind a single login and a single port. You browse like a streaming app, ask for a title, and HolyArrs searches your sources, picks the best release with your Pick rules, sends it to your downloader and files it in your library.

Highlights:

- **Explore** with trailers that play on hover, plus a **Calendar** of what is airing next
- **Requests** for a whole show or one season, with approval or trusted users who skip the queue. Plex and Pulsarr watchlists can become requests
- **Pick rules** for size, quality and language, and **subtitles** in the languages you pick
- **Alerts** to Discord, email, Telegram, ntfy, Gotify, Pushover or a webhook
- **Import** from Sonarr, Radarr, Lidarr, Prowlarr, Bazarr, Seerr, Overseerr, qBittorrent and SABnzbd, read-only, so you can run both side by side
- **No API keys needed** for metadata, which comes from the HolyArrs metadata server
- A tiny image (about 16 MB) for amd64, arm64 and armv7

HolyArrs does not download by itself. It connects to qBittorrent, Transmission, Deluge, rTorrent, aria2, SABnzbd or NZBGet, searches any Torznab or Newznab indexer (or Prowlarr and Jackett), and notifies Plex, Jellyfin or Emby when a title lands.

# :logos:docker-icon: 1 · Deploy HolyArrs
:::block-tabs
::block-tab{label="Docker Compose" icon="simple-icons:docker"}
```yaml
services:
  holyarrs:
    image: holyarrs/holyarrs:latest
    container_name: holyarrs
    user: "568:568"
    restart: unless-stopped
    environment:
      - TZ=America/New_York
    ports:
      - 6262:6262
    volumes:
      - /mnt/tank/configs/holyarrs:/config
      - /mnt/tank/media:/media
```

1. Create the config folder and give it to the app user:
   ```bash
   mkdir -p /mnt/tank/configs/holyarrs
   chown -R 568:568 /mnt/tank/configs/holyarrs
   ```
1. Make sure user `568` can write to `/mnt/tank/media`. HolyArrs never changes the owner of your media or download folders, and read access is not enough because it makes folders and moves files.
1. Deploy the stack and open `http://your-server:6262`.

> [!NOTE]
> The image normally starts as root and drops to `PUID:PGID`. With `user: "568:568"` set, it changes no owners and ignores `PUID` and `PGID`, so the config folder must already be writable by `568`. If you prefer the image's own handling, remove the `user:` line and add `PUID=568` and `PGID=568` to `environment`.

> [!TIP]
> Mount your media and downloads as **one** folder (`/mnt/tank/media:/data`) and give your downloader the **same** mount at the same path. Imports are then hardlinks or moves: instant and no extra space. Separate mounts like `/movies` and `/downloads` force a full copy of every file.

::

::block-tab{label="TrueNAS" icon="simple-icons:truenas"}
1. Navigate to **Apps** in the TrueNAS UI
1. Search for "HolyArrs" (Community train) and click **Install**
1. Under storage, set the config **Host Path** to `/mnt/tank/configs/holyarrs`
1. Add your media dataset `/mnt/tank/media` as additional storage, mounted at `/data`
1. Click **Save**, then open the **Web UI** on port `6262`

> [!NOTE]
> Give the app user (`568`) write access to `/mnt/tank/media` in the dataset ACL. Keep `downloads`, `movies`, `tv` and `music` as plain folders inside one dataset, not separate datasets, or hardlinks will not work.

::

:::

# 2 · Configuration

## 2.1 First Run
1. Open `http://your-server:6262` and create the owner account (password of at least 8 characters), then sign in.
1. **Coming from other apps?** Pick **Start fresh**, or **Bring my apps** to copy titles, folders and settings from Sonarr, Radarr, Lidarr, Overseerr and others.
1. **Where's your media?** Turn on what you collect and set each folder as HolyArrs sees it inside the container: `/data/movies`, `/data/tv` and `/data/music`.
1. **Which app downloads?** Connect your downloader, or press **Skip for now**.
1. **Where should we search?** Link Prowlarr or Jackett, or skip and add a source later in **Settings > Sources**.
1. Press **Open Home**, or **Invite family** to turn on Requests and add users.

> [!TIP]
> You can change these answers at any time by opening `/welcome`.

## 2.2 Connecting a Downloader
Give your downloader the same `/mnt/tank/media:/data` mount and set its save folder inside `/data/downloads` (for example `/data/downloads/torrents`). Then connect it in HolyArrs. Check **Settings > Library folders** afterwards: there should be no **No hardlink** warning.

## 2.3 Moving From the \*arr Apps
1. Open **Settings > Import from other apps**.
1. Add each old app's address and API key, or upload a backup zip.
1. Pick what should come over and select **Import**.

| From | What comes over |
|---|---|
| Sonarr, Radarr, Lidarr | Library folders, titles, quality profiles as Pick rules, exclusions, naming, indexers and download clients |
| Prowlarr | Indexers as Sources |
| Bazarr | Default subtitle languages |
| Seerr, Overseerr | People and their waiting or approved requests |
| qBittorrent, SABnzbd | Downloaders |

> [!NOTE]
> HolyArrs only reads your old apps and changes nothing in them. Keys and passwords stay behind, and custom formats, tags and history do not come over. Media files never move, and you can undo an import later.

## 2.4 Useful Commands
The image has no shell, so `docker exec -it holyarrs sh` will not work. Read logs with `docker logs holyarrs` or from `logs/holyarrs.log` in the config folder. HolyArrs' own commands still work:

```bash
docker exec holyarrs /holyarrs doctor
docker exec -it holyarrs /holyarrs reset-owner
docker exec holyarrs /holyarrs restore --pre-update
```

> [!WARNING]
> The config folder holds the master key that encrypts every stored password and API key. Back it up with the rest of `/mnt/tank/configs/holyarrs` and keep it on local disk.

# :simple-icons:patreon: 3 · Video
[![](/holyarrs-thumbnail.png)](https://www.patreon.com/serversathome/posts/holyarrs-one-app-178966415)
