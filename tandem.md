---
title: Tandem
description: A guide to deploying Tandem
published: true
date: '2026-12-08T16:06:37.811Z'
tags: []
editor: markdown
dateCreated: '2026-12-08T18:00:00.000Z'
---

# What is Tandem?

**Tandem** is one friendly web interface for **Proxmox VE** and **TrueNAS**, shipped as a single Docker container. Add your servers in the web page, as many of each as you have, and you get one place to see and manage virtual machines, LXC containers, backups, pools, datasets, shares, apps, disks and updates. It is built for people who are new to homelabs: plain language, guided wizards, built-in explanations, and eight complete themes.

Try it before you install it: [tandem.serversatho.me](https://tandem.serversatho.me) is a live demo with sample data that resets every 30 minutes. The source is on [GitHub](https://github.com/serversathome/tandem).

![](/_files/tandem-overview.png =100%x)

Things Tandem does that the native interfaces do not:

- **Every server in one place**, with one merged list of VMs and containers, pools and disks, and alerts
- **Copy, move or back up a dataset to another TrueNAS** from one form
- **Move a VM or container to another Proxmox server**
- **The Proxmox community script library** built in, with one click deploys in a browser terminal
- **How the systems depend on each other**, such as Proxmox guests whose disks live on a TrueNAS share
- **Datasets and plain folders in one tree**, and a file browser for TrueNAS
- **Both kinds of TrueNAS apps**: catalog apps and plain Docker containers and compose stacks, on every TrueNAS
- **SMART tests and every disk attribute** in plain words

![](/_files/tandem-depends.png =100%x)

> [!CAUTION] Tandem has no login
> Anyone who can open the page can do whatever its API keys can do, and can add or remove servers. Keep it on your LAN or VPN, or put it behind something that adds a login such as Cloudflare Access, Authentik or Pangolin. Never forward a port to it.

# :logos:docker-icon: 1 · Deploy Tandem
```yaml
services:
  tandem:
    image: ghcr.io/serversathome/tandem:latest
    container_name: tandem
    user: "568:568"
    restart: unless-stopped
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    ports:
      - 3040:8080
    environment:
      READ_ONLY: "false"
      ENABLE_SHELL: "false"
    volumes:
      - /mnt/tank/configs/tandem:/data
```

1. Create the dataset `tank/configs/tandem` and set its owner to `apps` (568)
1. Deploy the stack and open `http://your-server-ip:3040`
1. Tandem greets you with **Add a Proxmox server** and **Add a TrueNAS server**. Follow section 2 for each

> [!NOTE]
> There are no addresses or keys in the compose file. Servers are added in the web page and remembered in `/mnt/tank/configs/tandem`. That folder holds your API keys, so treat it like a password file.

> [!NOTE]
> Set `READ_ONLY` to `"true"` to make Tandem a status page that cannot change anything.

# 2 · Configuration

## 2.1 Add a Proxmox server
1. In the Proxmox UI go to **Datacenter** > **Permissions** > **API Tokens** and click **Add**
1. User `root@pam`, Token ID `tandem`, untick **Privilege Separation**, click **Add**
1. Copy the **Token ID** and the **Secret**. The secret is only shown once
1. In Tandem click **Add Proxmox**, enter the address (for example `https://192.168.1.10:8006`), the Token ID and the Secret
1. Click **Test connection**, then **Add server**

> [!NOTE]
> A Proxmox cluster is added once, by the address of any node.

## 2.2 Add a TrueNAS server
1. In the TrueNAS UI click the user icon in the top right and choose **My API Keys**
1. Click **Add**, name it `tandem` and click **Save**. Copy the key
1. In Tandem click **Add TrueNAS**, enter the address, the key and the name of the user it belongs to
1. Click **Test connection**, then **Add server**

> [!WARNING]
> The TrueNAS address must start with `https`. TrueNAS revokes any API key it sees used over plain `http`.

> [!NOTE]
> For disk health and Docker containers, the key's user must be `root` or have passwordless sudo: **Credentials** > **Users** > edit the user > **Allow all sudo commands with no password**.

## 2.3 Several servers
Add as many servers as you have. With two or more of a kind, the sidebar shows a button for each: pick **All**, one server, or any few.

![](/_files/tandem-allservers.png =100%x)

- **VMs and containers**, **Pools & disks** and **Alerts** become one merged list with a Server column
- Most other pages show each server's own page one under the other
- Pages that only make sense for one server ask which one first
- **Health & updates** lists pending updates on every server, what a TrueNAS restart would pause, and what has no backup
- Press <kbd>Ctrl</kbd>+<kbd>K</kbd> to find a machine, dataset, app or share on any server

## 2.4 Copy, move and back up between TrueNAS servers
1. On **Datasets & snapshots**, right click a dataset
1. Choose **Copy to another server**, **Move to another server** or **Back up to another server on a schedule**
1. Pick the other server, where to put it, and for a backup how often and how long to keep versions

> [!NOTE]
> The two servers send the data directly to each other with TrueNAS replication. The first time, Tandem saves an SSH key named `tandem` on each side and switches on the SSH service if it is off. A move only deletes the original after the copy has been checked.

## 2.5 Move a VM or container to another Proxmox server
1. On **Virtual machines & containers**, right click a machine and choose **Move to another node**
1. Pick the other node or server, the storage for its disks, its network and its ID there
1. Click **Move it**

> [!WARNING]
> Between two separate Proxmox servers this uses a Proxmox feature that is still marked experimental. A container cannot move between ZFS storage and other kinds of storage; Tandem only offers storage that works.

## 2.6 Docker containers on TrueNAS
TrueNAS only reports its catalog apps over the API. Tandem also shows plain Docker containers and compose stacks:

- **On other TrueNAS servers** it reads them through that server's own shell. Nothing to install
- **On the server Tandem runs on** you can mount the Docker socket for live usage numbers:

```yaml
    user: "0"
    volumes:
      - /mnt/tank/configs/tandem:/data
      - /var/run/docker.sock:/var/run/docker.sock
```

> [!WARNING]
> The Docker socket is root level access to the host, and this is the one case where Tandem has to run as root instead of `568:568`. Tandem only uses a fixed list of operations (list, details, logs, stats, start, stop, restart and remove).

## 2.7 Terminals and the script library
With `ENABLE_SHELL: "true"` Tandem can open a terminal on the Proxmox host, in any LXC, on the TrueNAS host and in any Docker container, plus the screen of a VM. This is also what makes the community script library one click: pick a script, choose the Proxmox server, and Tandem opens its shell and types the command for you.

![](/_files/tandem-scripts.png =100%x)

> [!CAUTION]
> Shell access with no login means a root terminal for anyone who can reach the page. Only turn it on where you trust everyone on the network.

## 2.8 Settings

| Variable | What it does |
|----------|--------------|
| `READ_ONLY` | `true` makes Tandem a status page. Every change is refused by the server |
| `ENABLE_SHELL` | `true` allows terminals and VM screens in the browser. Off by default |
| `ALLOWED_HOSTS` | Hostnames Tandem may be reached by, comma separated. Needed behind a reverse proxy |
| `COMMUNITY_SCRIPTS` | `false` hides the Proxmox script library |
| `DEMO_MODE` | `true` shows sample data and needs no servers |

The full list is in the [README](https://github.com/serversathome/tandem#settings).

## 2.9 Themes
Open the theme picker to switch between Glass, Network console, Adwaita, Aqua, Luna, Terminal, Nord and High contrast, each in light and dark. The same panel has a switch to hide the built-in explanations once you know your way around.
