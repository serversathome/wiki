---
title: Tandem
description: A guide to deploying Tandem
published: true
date: '2026-12-08T18:00:00.000Z'
tags: []
editor: markdown
dateCreated: '2026-12-08T18:00:00.000Z'
---

# What is Tandem?

**Tandem** is one friendly web interface for both **Proxmox VE** and **TrueNAS**, shipped as a single Docker container. Point it at your hypervisor and your NAS with a few environment variables and you get one place to see and manage virtual machines, LXC containers, backups, pools, datasets, shares, apps, disks and updates. It is built for people who are new to homelabs: plain language, guided wizards for creating VMs and containers, and eight complete themes.

Try it before you install it: [tandem.serversatho.me](https://tandem.serversatho.me) is a live demo with sample data that resets every 30 minutes. The source is on [GitHub](https://github.com/serversathome/tandem).

![](/_files/tandem-overview.png =100%x)

Things Tandem shows that the native interfaces do not:

- **The Proxmox community script library** built in, with icons, descriptions, most popular and newest, and one click deploys in a browser terminal
- **How the two systems depend on each other**, such as Proxmox guests whose disks live on a TrueNAS share
- **Datasets and plain folders in one tree**, so you can see what is a dataset and what is just a directory
- **Both kinds of TrueNAS apps**: catalog apps and plain Docker containers and compose stacks
- **SMART tests and results** for every disk on one page
- **A file browser** for TrueNAS, with dataset and folder creation and permissions

![](/_files/tandem-depends.png =100%x)

> [!CAUTION] Tandem has no login
> Anyone who can open the page can do whatever its API keys can do. Keep it on your LAN or VPN, or put it behind something that adds a login such as Cloudflare Access, Authentik or Pangolin. Never forward a port to it.

# :logos:docker-icon: 1 · Deploy Tandem
```yaml
services:
  tandem:
    image: ghcr.io/serversathome/tandem:latest
    container_name: tandem
    user: "568:568"
    restart: unless-stopped
    ports:
      - 3040:8080
    environment:
      PROXMOX_URL: https://192.168.1.10:8006
      PROXMOX_API_TOKEN: root@pam!tandem=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
      TRUENAS_URL: https://192.168.1.20
      TRUENAS_API_KEY: 1-xxxxxxxxxxxxxxxxxxxxxxxx
      TRUENAS_USERNAME: truenas_admin
      READ_ONLY: "true"
      ENABLE_SHELL: "false"
```

1. Create the API keys in section 2 and paste them into the compose file
1. Change the two addresses to match your Proxmox and TrueNAS servers
1. Deploy the stack and open `http://your-server-ip:3040`
1. When you are happy with what you see, set `READ_ONLY` to `"false"` to allow changes

> [!NOTE]
> Tandem stores nothing on disk, so there is no config folder to create and no volume to mount. Your theme choice is kept in the browser. You can leave out either server and Tandem will show only the other one.

> [!WARNING]
> `TRUENAS_URL` must start with `https`. TrueNAS revokes any API key it sees used over plain `http`.

# 2 · Configuration

## 2.1 Proxmox API token
1. In the Proxmox UI go to **Datacenter** > **Permissions** > **API Tokens** and click **Add**
1. Pick the user, give the token an ID such as `tandem` and click **Add**
1. Copy the secret. It is only shown once
1. Put it in `PROXMOX_API_TOKEN` in the form `user@realm!tokenid=secret`

> [!NOTE]
> A token only sees what it is allowed to see. With **Privilege Separation** checked, the token needs its own permissions under **Datacenter** > **Permissions**. If backups are missing in Tandem, the token is lacking backup rights on that storage.

## 2.2 TrueNAS API key
1. In the TrueNAS UI click the user icon in the top right and choose **My API Keys**
1. Click **Add**, name it `tandem` and click **Save**
1. Copy the key into `TRUENAS_API_KEY` and put the user it belongs to in `TRUENAS_USERNAME`

## 2.3 Settings

| Variable | What it does |
|----------|--------------|
| `PROXMOX_URL`, `PROXMOX_API_TOKEN` | Proxmox address (with `:8006`) and API token |
| `TRUENAS_URL`, `TRUENAS_API_KEY`, `TRUENAS_USERNAME` | TrueNAS https address, API key and the user the key belongs to |
| `READ_ONLY` | `true` makes Tandem a status page. Every change is refused by the server |
| `ENABLE_SHELL` | `true` allows terminals and VM screens in the browser. Off by default |
| `ALLOWED_HOSTS` | Hostnames Tandem may be reached by, comma separated. Needed behind a reverse proxy |
| `COMMUNITY_SCRIPTS` | `false` hides the Proxmox script library |
| `DEMO_MODE` | `true` shows sample data and needs no servers |

The full list is in the [README](https://github.com/serversathome/tandem#settings).

## 2.4 Docker containers on TrueNAS (optional)
TrueNAS only reports its catalog apps over the API. To also see and control plain Docker containers and compose stacks, run Tandem on the TrueNAS box and give it the Docker socket:

```yaml
    user: "0"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
```

> [!WARNING]
> The Docker socket is root level access to the host, and this is the one case where Tandem has to run as root instead of `568:568`. Tandem only uses a fixed list of operations (list, details, logs, stats, start, stop, restart and remove), but only mount it if you want the feature.

## 2.5 Terminals and the script library
With `ENABLE_SHELL: "true"` Tandem can open a terminal on the Proxmox host, in any LXC, on the TrueNAS host and in any Docker container, plus the screen of a VM. This is also what makes the community script library one click: pick a script, and Tandem opens the Proxmox shell and types the command for you.

![](/_files/tandem-scripts.png =100%x)

> [!CAUTION]
> Shell access with no login means a root terminal for anyone who can reach the page. Only turn it on where you trust everyone on the network.

## 2.6 Datasets and permissions
The **Datasets** page shows datasets and ordinary folders in the same tree. Creating a dataset always asks you for a preset (Generic, SMB, Apps, Multiprotocol) and who owns it, so you never end up with a dataset nobody can write to. A new folder simply inherits from its parent.

![](/_files/tandem-datasets.png =100%x)

## 2.7 Themes
Open the theme picker in the top bar to switch between Glass, UniFi, GNOME, macOS, XP, Terminal, Nord and High contrast, each in light and dark.
