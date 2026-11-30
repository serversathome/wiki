---
title: Bield
description: A guide to deploying Bield
published: true
date: '2026-11-30T17:26:28.388Z'
tags: []
editor: markdown
dateCreated: '2026-11-30T12:00:00.000Z'
---

# What is Bield?

**Bield** is a self-hosted control plane for the machines on your [Tailscale](https://tailscale.com) (or [Headscale](https://github.com/juanfont/headscale)) tailnet. It is a single binary that joins your tailnet and shows every machine in one place: how healthy it is, what is wrong with it, and what runs on it. There is no password and no account to make, because your tailnet identity is the login.

From the same dashboard you can:

- See every device on a live map, with how traffic reaches it (direct or relayed) and the round-trip time
- Track CPU, memory, disk and network per machine, with history charts of up to 90 days
- Run website, port and DNS checks, plus a ping of every device, rolled into a health score
- Get alerts for offline machines, full disks, expiring Tailscale keys, failed checks and crashed containers through ntfy, Telegram, email, Discord, Slack or any webhook
- Manage Docker containers, logs, images, volumes and networks on any machine Bield can reach
- Open a browser terminal (kept alive in tmux), a file manager, or VS Code in the browser over SSH
- Track token usage and estimated cost for AI coding tools like Claude Code, Codex and Gemini CLI
- Split access into admins and read-only viewers by tailnet identity, with an activity log

Other machines report their metrics through a small bash agent that Bield installs for you. There is also a [live demo](https://manasseh-fikadu.github.io/bield/) on the project site.

# :logos:docker-icon: 1 · Deploy Bield

This runs Bield in **embedded mode**, where it joins your tailnet as its own machine. It works on any Docker host, whether or not the host runs Tailscale.

```yaml
services:
  bield:
    image: ghcr.io/manasseh-fikadu/bield:latest
    container_name: bield
    user: "568:568"
    restart: unless-stopped
    environment:
      TS_AUTHKEY: ""                  # optional, see below
      BIELD_ADMINS: ""                # optional, e.g. you@example.com
      BIELD_HOSTNAME: bield
      BIELD_CONTROL_URL: ""           # only for Headscale
    volumes:
      - /mnt/tank/configs/bield:/data
      # Uncomment to manage this host's containers from Bield
      # - /var/run/docker.sock:/var/run/docker.sock
    # group_add:
    #   - "999"                       # output of: stat -c %g /var/run/docker.sock
```

1. Create the config folder and give it to the app user:
   ```bash
   mkdir -p /mnt/tank/configs/bield
   chown 568:568 /mnt/tank/configs/bield
   ```
1. Deploy the compose file.
1. Check the container log for the Tailscale login link:
   ```bash
   docker logs bield
   ```
1. Open the link and approve Bield on your tailnet.
1. Browse to `https://bield.<your-tailnet>.ts.net` from any device on the tailnet.

> [!NOTE]
> There are no ports to publish. Bield only serves the app on your tailnet. Its first-run login page listens on `127.0.0.1:4700` inside the container, so the link in the log is the way in.

> [!TIP]
> To skip the login link, set `TS_AUTHKEY` to a Tailscale [auth key](https://tailscale.com/kb/1085/auth-keys). Bield only uses it the first time it starts. If the key is for a **tagged** node, Bield has no owner to make its admin, so also set `BIELD_ADMINS` to your Tailscale login.

> [!CAUTION]
> Mounting the Docker socket gives Bield's admins (and anything that takes over the container) root-equivalent access to the host, even with `:ro`. Leave it out if you do not want Bield managing Docker on this machine.

# 2 · Configuration

## 2.1 Admins and Viewers

Bield has two roles:

- **Admins** can do everything: open terminals, change files, control Docker, use SSH access, and change settings
- **Viewers** see a read-only dashboard, without logs, files, process command lines or container environment variables

The first admin is whoever logged Bield in to Tailscale, plus anyone in `BIELD_ADMINS`. After that, `BIELD_ADMINS` is ignored. Manage roles in **Settings → Access**, or from the command line:

```bash
docker exec bield bield admin list
docker exec bield bield admin add alice@example.com
docker exec bield bield admin add-viewer bob@example.com
```

## 2.2 Adding Agents

Bield measures the machine it runs on by itself. For every other Linux or macOS machine, install the agent:

1. Open **Devices → Agents** and click **Add agent** (or open a machine's page and click **Install the agent**).
1. Copy the install command Bield generates. It looks like:
   ```bash
   curl -fsSL https://bield.<your-tailnet>.ts.net/api/agent/install/<code> | bash
   ```
1. Run it on the target machine as the user that should run the agent. No root is needed.
1. The dialog tells you when the first heartbeat arrives.

> [!NOTE]
> The agent installs as a systemd user service on Linux. A user service stops when you log out unless lingering is on, so run `sudo loginctl enable-linger $USER` on the target, or run the install with `sudo bash` instead of `bash` to make it a system service.

## 2.3 Measuring the Docker Host

Inside a container, Bield only sees the container's processes, hostname and network traffic. To have it report the host instead, add these to the service:

```yaml
    hostname: my-server
    network_mode: host
    environment:
      BIELD_HOST_ROOT: /host
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /etc/os-release:/host/etc/os-release:ro
      - /etc/passwd:/host/etc/passwd:ro
```

Alternatively, leave the container as is and install the agent on the host like any other machine.

## 2.4 Host Mode

If the host already runs Tailscale, Bield can use it instead of joining as its own machine. It then shows up as the host, on port `4700` of the host's tailnet IPs:

```yaml
services:
  bield:
    image: ghcr.io/manasseh-fikadu/bield:latest
    container_name: bield
    user: "568:568"
    restart: unless-stopped
    network_mode: host
    pid: host
    environment:
      BIELD_TAILSCALE: host
      BIELD_PORT: 4700
    volumes:
      - /mnt/tank/configs/bield:/data
      - /var/run/tailscale:/var/run/tailscale
    healthcheck:
      disable: true
```

> [!WARNING]
> In host mode, a non-root container cannot fetch the host's HTTPS certificate from tailscaled, so Bield serves plain HTTP (still encrypted by WireGuard). For HTTPS, run the container with `user: "0"`.

## 2.5 Upgrading and Backups

Take a backup before upgrading, since a new version migrates the database on start:

```bash
docker exec bield bield backup - > bield-backup.tar.gz
```

Then pull the new image and recreate the container.
