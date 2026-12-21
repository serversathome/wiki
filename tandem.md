---
title: Tandem
description: A guide to deploying Tandem
published: true
date: '2026-12-21T23:03:47.817Z'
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
- **Copy, move or back up a dataset** to another pool or another TrueNAS from one form, as push or as pull so ransomware on the source cannot reach its backups
- **Update every server in one click**, TrueNAS and Proxmox, one after the other
- **Proxmox Backup Server, optional**: see whether your backups are verified, cleaned up and running out of room, and run or re-time those jobs
- **Restore a whole machine, even one you deleted**, and clean out the backups that deleted machines leave behind
- **Every Proxmox snapshot on one page**, oldest first, with an alert when one has been forgotten
- **One search bar** across the top that finds a machine, dataset, app, share or scheduled task on any server
- **Move a VM or container to another Proxmox server**
- **The Proxmox community script library** built in, with one click deploys in a browser terminal
- **How the systems depend on each other**, such as Proxmox guests whose disks live on a TrueNAS share
- **Datasets and plain folders in one tree**, and a file browser for TrueNAS with download and upload
- **A report of what has no safety net**: datasets with no snapshot schedule or no second copy, fixed from the same page
- **Both kinds of TrueNAS apps**: catalog apps and plain Docker containers and compose stacks, on every TrueNAS
- **Disk health on every server**: TrueNAS, Proxmox and the backup server, with SMART tests and every disk attribute in plain words
- **Scheduled tasks (cron jobs) on every server**, and a warning when one keeps failing
- **Notifications through Apprise** to ntfy, Gotify, Discord, Telegram, email and 100+ more, for the problems and updates you choose
- **Install it as an app** on your phone or desktop, with its own icon and window
- **AI agents**: Claude Code, Codex or any MCP client can read your servers and, only if you allow it, do a few safe things
- **Its own sign-in when you want one**: users, admin or viewer, two-factor codes, or sign-in through Authelia or Authentik

![](/_files/tandem-depends.png =100%x)

> [!CAUTION] Tandem has no login unless you turn it on
> Out of the box, anyone who can open the page can do whatever its API keys can do, and can add or remove servers. Either set `LOGIN: "true"` (section 2.19), or keep it on your LAN or VPN behind something that adds a login such as Cloudflare Access, Authentik or Pangolin. Never forward a port to it.

# :logos:docker-icon: 1 · Deploy Tandem
```yaml
services:
  tandem:
    image: ghcr.io/serversathome/tandem:latest
    container_name: tandem
    user: "568:568"
    restart: unless-stopped
    read_only: true                # Docker: Tandem's own program files cannot be changed (it only writes to /data)
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    ports:
      - 3040:8080
    environment:
      READ_ONLY: "false"           # Tandem: "true" makes it a look-only status page that refuses every change
      ENABLE_SHELL: "false"        # Tandem: "true" allows terminals in the browser (see the caution about logins)
      LOGIN: "false"               # Tandem: "true" makes everyone sign in (section 2.19)
    volumes:
      - /mnt/tank/configs/tandem:/data
```

1. Create the dataset `tank/configs/tandem` and set its owner to `apps` (568)
1. Deploy the stack and open `http://your-server-ip:3040`
1. Tandem greets you with **Add a Proxmox server** and **Add a TrueNAS server**. Follow section 2 for each

> [!NOTE]
> There are no addresses or keys in the compose file. Servers are added in the web page and remembered in `/mnt/tank/configs/tandem`. That folder holds your API keys, Tandem's SSH keys and the saved TrueNAS configuration copies, so treat it like a password file.

> [!NOTE]
> Set `READ_ONLY` to `"true"` to make Tandem a status page that cannot change anything.

# 2 · Configuration

## 2.1 Add a Proxmox server
1. In the Proxmox UI go to **Datacenter** > **Permissions** > **API Tokens** and click **Add**
1. User `root@pam`, Token ID `tandem`, untick **Privilege Separation**, click **Add**
1. Copy the **Token ID** and the **Secret**. The secret is only shown once
1. In Tandem click **Add Proxmox**, enter the address (for example `https://192.168.1.10:8006`), the Token ID and the Secret
1. Optional: enter the server's **root password** to set up shell access (see the note below)
1. Click **Test connection**, then **Add server**

> [!NOTE] Proxmox clusters
> Add a cluster once, by the address of any one node. The API token is cluster-wide, so one token is enough. Tandem then shows every node and every machine on them, and refuses a second node of the same cluster so nothing is listed twice. If the node you typed goes offline, Tandem carries on through another node, says so on **Health & updates**, and goes back when it returns.

> [!TIP] Shell access
> Proxmox API tokens cannot open a shell or install updates. Give Tandem the root password once and it installs its own SSH key on that server, then forgets the password. After that the host shell and the script library need no sign in, and Tandem can update the server for you. Skipped it? The **Servers** page has **Set up shell access** for each Proxmox server, and Tandem offers it wherever it would help.

> [!NOTE] If the server refuses the root password
> A server installed by hand on Debian, or inside a container, often refuses root passwords over SSH. In the same window click **Show me the line**: Tandem makes its key first and gives you one line to paste into that server's own shell (in Proxmox: the node, then **Shell**). It answers `Tandem key added`. Click **I pasted it, check now** and shell access is set up. Nothing about how the server accepts logins changes.

## 2.2 Add a TrueNAS server
1. In the TrueNAS UI click the user icon in the top right and choose **My API Keys**
1. Click **Add**, name it `tandem` and click **Save**. Copy the key
1. In Tandem click **Add TrueNAS**, enter the address, the key and the name of the user it belongs to
1. Leave **Keep a daily copy of this server's configuration** ticked if you want Tandem to save the TrueNAS settings file every day (the newest 14 are kept in Tandem's data folder)
1. Click **Test connection**, then **Add server**

> [!WARNING]
> The TrueNAS address must start with `https`. TrueNAS revokes any API key it sees used over plain `http`.

> [!NOTE]
> For disk health and Docker containers, the key's user must be `root` or have passwordless sudo: **Credentials** > **Users** > edit the user > **Allow all sudo commands with no password**.

> [!NOTE] Virtual machines and containers on TrueNAS
> The **Virtual machines & containers** page under TrueNAS shows live processor and memory use, the address and the disk use of each container. TrueNAS does not report these itself, so Tandem reads them through the server's shell, which needs the same `root` or passwordless sudo as above. Each row has a **⋮** button with everything you can do to that machine, including **Open a shell inside it** for a running container (section 2.13); right clicking the row opens the same list.

## 2.3 Add a Proxmox Backup Server (optional)
If you back up to Proxmox Backup Server, add it too. Proxmox itself only tells you that a backup exists. The backup server knows whether it can still be read back.

1. In the backup server's web page go to **Configuration** > **Access Control**
1. On the **API Token** tab click **Add**. User `root@pam`, Token name `tandem`. Copy the **Secret**: it is shown once
1. On the **Permissions** tab click **Add** > **API Token Permission**. Path `/`, API Token `root@pam!tandem`, Role **Datastore Admin**, leave **Propagate** ticked
1. Add a second permission the same way with Role **Audit**, so Tandem can see everything the backup server does and not only what Tandem started
1. In Tandem open **Servers**, click **Add backup server**, enter the address (for example `https://192.168.1.30:8007`), the Token ID and the Secret
1. Click **Test connection**, then **Add server**

> [!WARNING]
> Do not skip the Permissions step. A new token has no permissions, and the backup server then shows it empty lists instead of an error. Tandem refuses to add a token like that and tells you what is missing.

A **Backup server** card appears on the **Overview**, between Proxmox and TrueNAS, with space used, how much of the newest backups has been checked, and the latest backups. A **Backup server** group also appears in the sidebar, laid out like the Proxmox and TrueNAS groups:

- **Backups**: every machine's backups and whether they read back. Verify one now, protect one so pruning never removes it, or restore it to Proxmox. Right click a machine or a backup, or use its **⋮** button. At the bottom, **Left behind** lists machines that no longer exist on Proxmox but still have backups (see below)
- **Jobs**: prune, clean-up (garbage collection) and verification, with their schedules and retention in plain words. Run one now, change it, or add a missing one. The **Daily clean-up** of backups left behind is set here too
- **Activity**: what the backup server has been doing, with logs
- **Scheduled tasks**: the cron jobs on its host (section 2.12)
- **Host & updates**: the same page as for Proxmox and TrueNAS (processor, memory, charts, updates, disks, services), plus its datastores: space used, how much deduplication saves, when it will be full, and how many backups have been verified

![](/_files/tandem-pbs.png =100%x)

With more than one backup server the group gets the same **All** / one / some picker as Proxmox and TrueNAS.

Two more things appear elsewhere once a backup server is in use:

- **Restore a machine**: see section 2.17
- **Get files back from a backup**: on a machine's **Backups** tab under Proxmox, a backup stored on the backup server has a **Get files** button. Go through its folders and download a file, or a folder as a zip, without restoring the whole machine
- **Updates**: the backup server is listed on **Health & updates** with its waiting packages. To let Tandem check for and install them, and restart its services, set up shell access for it on the **Servers** page (the root password once, as for Proxmox, or the one line to paste described in section 2.1). Its API token is not allowed to do those itself

### Backups left behind
When you delete a VM or container on Proxmox, its backups stay on the backup server forever: pruning always keeps the last few of every machine. **Backups** > **Left behind** lists these machines, with why (gone from Proxmox, or its ID is now used by another machine), how many backups, and when the last one was taken. Each row can be restored to Proxmox or removed.

1. To remove one by hand, click **Remove** and type the machine's ID to confirm
1. To have Tandem do it, open **Jobs**, switch on **Daily clean-up** and set how many days a machine must have been gone. It runs every day at 8:00 PM in your own time zone, and switching it on first lists exactly what it would remove
1. The space comes back at the datastore's next clean-up (garbage collection)

> [!WARNING] Removed backups cannot be restored
> Protect a backup of any deleted machine you might still want back: Tandem never removes a machine with a protected backup. It only judges datastores that a Proxmox server added to Tandem backs up to, decides nothing while any Proxmox server does not answer, and the daily clean-up never touches an ID that another machine now uses. These are the only backups Tandem ever deletes.

> [!NOTE]
> The role **Audit** alone also works if you only want to look.

## 2.4 Several servers
Add as many servers as you have. With two or more of a kind, the sidebar shows a button for each: pick **All**, one server, or any few.

![](/_files/tandem-allservers.png =100%x)

- **VMs and containers**, **Pools & disks** and **Alerts** become one merged list with a Server column
- Most other pages show each server's own page one under the other
- Pages about one machine (**Host & updates**, and TrueNAS **Network** and **Services**) show a chip for each server at the top: choose one to switch. They open on the one you looked at last
- **Health & updates** starts with what needs attention on any server (storage that is unavailable, failed backups, unhealthy pools, a cluster node that is offline or a cluster without quorum), then lists pending updates, what a TrueNAS restart would pause, and what has no backup
- The arrow beside **Proxmox**, **TrueNAS** or **Backup server** in the sidebar folds that part of the menu away. Your browser remembers it
- Press <kbd>Ctrl</kbd>+<kbd>K</kbd> to jump to the search bar at the top and find a machine, dataset, app, share or scheduled task on any server

## 2.5 Copy, move and back up datasets
1. On **Datasets & snapshots**, right click a dataset
1. Choose **Copy to another pool or server**, **Move to another pool or server** or **Back up on a schedule**
1. Pick where it goes: another pool on the same server, or another TrueNAS. For a backup also pick how often and how long to keep versions

> [!NOTE]
> One TrueNAS with two pools is enough for a backup. Between two servers the data travels directly with TrueNAS replication: the first time, Tandem saves an SSH key named `tandem` on each side and switches on the SSH service if it is off. A move only deletes the original after the copy has been checked.

Between two servers, **Who opens the connection** decides which one logs in to the other:

- **Automatic** (the default): the sending server pushes if it can reach the other one, otherwise the receiving server pulls
- **The receiving server fetches (pull)**: the best choice for backups. The server being backed up then holds no login to the backup server, so ransomware or an intruder on it cannot reach the copies and delete them. It needs the backup server to be able to reach the source over SSH
- **The sending server sends (push)**

The last step tells you which one was set up, and **Data protection** > **Replication** shows each task's direction: *Sends to …* (push) or *Fetches from …* (pull).

> [!WARNING]
> A backup on the same pool as the original protects against mistakes, not against that pool's disks failing. Tandem warns you when you pick one.

A dataset that already has a backup gets **Change its backup** in the same menu. That opens every setting of the replication task, each with an explanation, and saves only what you change. The same editor is behind the **Change** button on **Data protection**.

## 2.6 Snapshots, scrubs and the safety report
- **Snapshot on a schedule**: right click a dataset, or use **New snapshot schedule** on **Data protection**. Existing schedules can be changed the same way
- **Scrubs**: add, change or remove a pool's scrub schedule on **Data protection**. Right click one to **Scrub now**
- **Health & updates** lists every dataset with no snapshot schedule or no second copy. Each row has **Add snapshots** and **Back up** buttons
- **Proxmox snapshots**: **Proxmox** > **Backups & snapshots** lists every snapshot of every VM and container under each server's backups, oldest first, with a **Delete** button. Ones older than the age set on **Notifications** are highlighted
- **Snapshot or back up one VM or container now**: right click it in **Virtual machines & containers** (or use its **⋮** button) and choose **Take snapshot…** or **Back up now…**. The same is on the machine's own **Snapshots** and **Backups** tabs

## 2.7 Proxmox backup schedules
**Proxmox** > **Backups & snapshots** > **Schedules** lists the backup jobs Proxmox runs on its own. **New schedule** adds one; right click a schedule (or use its **Edit** and **Delete** buttons) to change or remove it. Deleting a schedule keeps the backups it already made.

1. **What to back up**: **Everything** (new machines included), **Only some** or **All except** with a list of machines to tick, or **A pool** if the server has pools
1. **Save backups to**: any storage that takes backups, a Proxmox Backup Server included
1. **How**: keep the machines running, pause each briefly, or shut each down and start it again
1. **When**: **Every day** at a time, **Some days**, **Every hour**, or **Custom** for any Proxmox calendar event such as `mon..fri 02:30`. The next three runs are shown as Proxmox itself reads the schedule, so a mistake shows up before you save
1. **Keep**: **A set number** (newest, hourly, daily, weekly, monthly, yearly), **The storage's own rule**, or **Everything**
1. Optionally a description, the note written on each backup (`{{guestname}}` and friends), compression (not for a backup server, which compresses on its own), **Catch up on missed runs**, and **Switched on**

> [!NOTE]
> Proxmox runs these schedules itself, so they keep running while Tandem is closed or switched off.

## 2.8 Update every server
**Health & updates** shows what each server has waiting, and whether a Proxmox server still needs a restart for a new kernel.

1. Click **Update all TrueNAS** or **Update all Proxmox**, or **Update** on one row
1. For TrueNAS, choose whether virtual machines that depend on it are shut down first or left to pause
1. Tandem updates the servers one at a time and waits for each to come back before the next. The TrueNAS that Tandem itself runs on goes last
1. A Proxmox cluster is updated node by node, so the other nodes keep the cluster going

> [!NOTE]
> Updating Proxmox needs shell access (section 2.1). Before a TrueNAS update Tandem checks the pools and saves a copy of the configuration.

## 2.9 Move a VM or container to another Proxmox server
1. On **Virtual machines & containers**, right click a machine and choose **Move to another node**
1. Pick the other node or server, the storage for its disks, its network and its ID there
1. Click **Move it**

> [!WARNING]
> Between two separate Proxmox servers this uses a Proxmox feature that is still marked experimental.

> [!NOTE] Which storage is offered
> A running virtual machine can move to any storage. A stopped one can only go from ZFS to ZFS, or from non-ZFS to non-ZFS: start it first to move it anywhere. A container moving inside a cluster cannot arrive on ZFS from another kind of storage, and between separate servers it must stay on the same kind. Tandem only offers storage that works and says why.

## 2.10 Apps and Docker containers on TrueNAS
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

Updates work for both kinds:

- **Catalog apps**: click **Update available** on an app, or **Update all**
- **Compose stacks**: right click a container and choose **Update images**. Tandem runs the stack's own compose file on the server to pull newer images and recreate what changed

## 2.11 Files
The file browser on **Files** can download a file, download a whole folder as one zip (right click the folder and choose **Download as a zip**), and upload into the folder you are looking at.

- **Upload a folder** sends a folder from your computer with everything in it. Its folders are made as ordinary folders, not datasets
- Uploaded files and folders take the owner of the folder they land in, and its permissions
- If a file of that name is already there, Tandem asks first: **Replace**, **Keep both** or skip it
- If a folder of that name is already there, Tandem asks first: **Keep both**, **Add what is missing** or **Add and replace**
- Set `FILE_TRANSFER` to `"false"` to switch both off

## 2.12 Disks and scheduled tasks on every server
Every server's **Host & updates** page has the same sections, so TrueNAS, Proxmox and the backup server look alike. The top card shows the processor (model, cores, how busy it is in plain words, uptime), memory and the system disk. On any server with ZFS, memory is split into **in use**, **ZFS cache** and **free**: Linux counts the cache as used, but ZFS gives it back the moment something needs it. On a backup server, reading the cache needs shell access (section 2.1). A backup server that runs as a container (on TrueNAS, for one) shows the memory it really uses, since it shares the host's processor and memory.

- **Disks**: each drive with its health (SMART), temperature, age and, for SSDs, how much of its life is used. A drive that needs watching or is failing is highlighted, sorted to the top, and listed under **Needs attention** on **Health & updates** and the **Overview**. Click one for its full report
- **Self-tests**: right click a disk for **Run short test** or **Run long test**. On Proxmox and the backup server this needs shell access (section 2.1), which also brings the self-test history. Without it, Proxmox's own report is shown
- **Scheduled tasks**: each server has a **Scheduled tasks** tab. On TrueNAS these are its own cron jobs. On Proxmox and the backup server Tandem reads them over shell access: root's crontab, `/etc/crontab` and `/etc/cron.d`. Tasks in root's crontab and the ones you make in Tandem can be changed, switched off and deleted (Tandem keeps a copy of the crontab first). Files that come from installed packages are shown and can be run, but are left alone

> [!NOTE]
> TrueNAS raises no alert when a scheduled task fails, it only records a failed job. Tandem notices, lists it under **Needs attention**, and can send a notification (section 2.14). Failed cloud syncs, replications and rsync tasks already raise TrueNAS alerts, so they show up there.

## 2.13 Terminals and the script library
With `ENABLE_SHELL: "true"` Tandem can open a terminal on the Proxmox host, in any LXC, on the TrueNAS host, in the containers TrueNAS runs (a TrueNAS VM gets its serial console) and in any Docker container, plus the screen of a Proxmox VM. This is also what makes the community script library one click: pick a script, choose the Proxmox server, and Tandem opens its shell and types the command for you. With shell access set up (section 2.1) the shell opens already signed in as root; without it, Proxmox asks you to sign in first. In a cluster, shell access set up once covers every node.

![](/_files/tandem-scripts.png =100%x)

A VM's screen opens across the whole width of the window. **Fit** shows all of it; **100%**, **150%** and **200%** draw it larger and let you scroll around it, and **Full screen** gives it the whole monitor. The screen is a picture of the VM's monitor, so lines do not rewrap: for bigger text with nothing to scroll, use **Fit** in **Full screen**.

> [!CAUTION]
> Shell access with no login means a root terminal for anyone who can reach the page. Only turn it on where you trust everyone on the network.

## 2.14 Notifications
Tandem can tell you when something needs you, on your phone, in chat or by email, even with Tandem closed. It sends through [Apprise](https://github.com/caronc/apprise), which is built into the image and speaks to more than 100 services.

![](/_files/tandem-notify.png =100%x)

1. Open **Notifications** in the sidebar
1. Under **Where to send**, give the destination a name and paste its Apprise URL, then click **Add destination**. Apprise checks the address before it is saved
1. Click **Test** on the new row and check the message arrives
1. Under **What to send**, tick the notifications you want. Changes are saved straight away

| Service | Apprise URL |
|---------|-------------|
| ntfy | `ntfys://ntfy.sh/my-secret-topic` |
| Gotify | `gotifys://gotify.example.com/AppToken` |
| Discord | `discord://WebhookID/WebhookToken` |
| Telegram | `tgram://BotToken/ChatID` |
| Email | `mailtos://user:app-password@gmail.com` |
| Pushover | `pover://UserKey@AppToken` |
| Home Assistant | `hassios://ha.example.com/LongLivedToken` |

What you can choose:

- **Problems**: a server stops answering, a Proxmox node goes offline or a cluster loses quorum, storage is unavailable or 90% full, a TrueNAS pool is degraded, new TrueNAS alerts, a TrueNAS scheduled task that fails, failed backups or backups that fail verification, other failed Proxmox tasks (off by default), a disk on TrueNAS or a Proxmox host that looks like it is failing, and a Proxmox snapshot older than the number of days you set (7 by default)
- **Also tell me when a problem clears**: a short message when each of those goes away
- **Updates**: an update run finishes or fails, updates are waiting (off by default), a new version of Tandem is out, and the daily clean-up removed backups left behind

> [!NOTE]
> Tandem checks for problems every 5 minutes, disk health every 6 hours and waiting updates every 12 hours. Each problem is sent once when it appears, not on every check. Problems that already exist when you first set up notifications are not sent, only new ones.

> [!TIP]
> Disk health needs the TrueNAS API key's user to be `root` or to have passwordless sudo, the same as the disk health page (section 2.2).

> [!WARNING]
> An Apprise URL usually contains a password or token. Tandem keeps it in `notify.json` in its data folder and never shows it again in full, so protect that folder like the rest of it.

## 2.15 Settings

| Variable | What it does |
|----------|--------------|
| `READ_ONLY` | `true` makes Tandem a status page. Every change is refused by the server |
| `ENABLE_SHELL` | `true` allows terminals and VM screens in the browser. Off by default |
| `ALLOWED_HOSTS` | Hostnames Tandem may be reached by, comma separated. Needed behind a reverse proxy |
| `COMMUNITY_SCRIPTS` | `false` hides the Proxmox script library |
| `FILE_TRANSFER` | `false` removes download and upload from the file browser |
| `DEMO_MODE` | `true` shows sample data and needs no servers |
| `LOGIN` | `true` makes everyone sign in (section 2.19). Off by default |
| `LOGIN_PROXY_HEADER`, `LOGIN_PROXY_FROM` | Sign in through your reverse proxy instead: the header with the user name, and the proxy's addresses it is trusted from (section 2.19) |
| `TLS_CERT`, `TLS_KEY` | Paths inside the container to a certificate (full chain) and its key, in PEM. Tandem then serves HTTPS on the same port. Needed to install it as an app on Android and desktop (section 2.18) |

The full list is in the [README](https://github.com/serversathome/tandem#settings).

## 2.16 Themes
Open the theme picker to switch between Glass, Network console, Adwaita, Aqua, Luna, Terminal, Nord and High contrast, each in light and dark. The same panel has a switch to hide the built-in explanations once you know your way around.

## 2.17 Restore a machine
Proxmox does the restoring, so a restore always makes a machine on a Proxmox node. There are three ways in:

- **A machine that still exists**: open it, go to its **Backups** tab and click **Restore**. You can restore it as a new machine next to the original, or over it
- **Any machine, deleted ones included**: **Proxmox** > **Backups & snapshots** > **Restore a machine** lists every machine with backups that server can read. **No longer here** shows only the ones that are gone
- **From the backup server**: right click a machine or one of its backups on **Backups** (or use its **⋮** button) and choose **Restore to Proxmox**. Rows under **Left behind** have a **Restore** button

1. If more than one Proxmox server or node can reach the backup, choose where it goes
1. Pick the backup (the newest is chosen for you), the ID (the one it had, if that is free) and where its disks go
1. Leave **Give it new network addresses (MAC)** off to bring a deleted machine back as it was, so DHCP reservations and firewall rules still match. Turn it on if the original or another copy may still be running
1. Click **Restore** and follow it under **Activity**

## 2.18 Install it as an app
Tandem can be installed like an app, with its own icon and its own window.

- **iPhone and iPad**: open Tandem in Safari, tap **Share**, then **Add to Home Screen**. This works over plain HTTP too
- **Android and desktop (Chrome, Edge)**: the browser menu offers **Install app**, but only when Tandem comes over HTTPS with a certificate your devices trust

For HTTPS, either point a reverse proxy you already run (Nginx Proxy Manager, Caddy, Traefik) at Tandem and add its name to `ALLOWED_HOSTS`, or mount a certificate and key into the container and set `TLS_CERT` and `TLS_KEY` (section 2.15). A Let's Encrypt certificate made with the DNS challenge works even for a name that points at a private address.

> [!CAUTION]
> HTTPS does not add a login. Turn on `LOGIN` (section 2.19), and keep Tandem reachable only from your own network or VPN.

## 2.19 Sign-in
Tandem can ask everyone to sign in. It is off by default, so installs already behind a VPN or a login proxy keep working as they are. To see the pages first, open **demo** in the sidebar of the [live demo](https://tandem.serversatho.me): it is signed in for you.

1. Set `LOGIN: "true"` in the compose file and redeploy
1. Open Tandem within 15 minutes and create the first admin (user name and a password of at least 10 characters)
1. Click your name in the sidebar, under **AI agents**, to reach **Account**: change your password, and turn on **two-factor codes** by scanning the QR code with an authenticator app (Google Authenticator, Aegis, 1Password, Bitwarden)
1. Admins add people under **Users**: an **admin** can do everything, a **viewer** sees everything and changes nothing, with no terminals

> [!NOTE]
> The first admin can only be created in the first 15 minutes after the container starts, so nobody else can claim an install that has been running for a while. If you miss it, restart the container. Five wrong passwords lock an account for 15 minutes. Sessions last 30 days.

**Sign in through your reverse proxy instead.** If Authelia, Authentik or another login proxy sits in front of Tandem, let it do the signing in:

| Variable | Example | What it does |
|----------|---------|--------------|
| `LOGIN_PROXY_HEADER` | `Remote-User` (Authelia), `X-authentik-username` (Authentik) | The header that holds the signed-in user name |
| `LOGIN_PROXY_FROM` | `172.18.0.0/16` | The proxy's addresses. The header is only believed from these, so nobody can fake it by talking to Tandem directly |
| `LOGIN_PROXY_VIEWERS` | `kids,guest` | User names that only get to look |

## 2.20 AI agents (MCP)
Claude Code, Codex and any other AI agent that speaks MCP can use Tandem: look at every server, find problems, and, only if you allow it, start and stop machines, take snapshots, run backups, restart containers or install updates.

1. Open **AI agents** in the sidebar and click **New token**
1. Name it after the agent and where it runs, and tick what it may change: **Power**, **Snapshots**, **Docker** or **Updates**. With nothing ticked it can only read. The **What an agent can do** table on the same page shows which of these each tool needs
1. Copy the token straight away (Tandem keeps only a fingerprint of it) and paste the line shown for your agent:

```bash
# Claude Code
claude mcp add --transport http tandem http://your-server-ip:3040/mcp --header "Authorization: Bearer YOUR_TOKEN"
```

```toml
# Codex: ~/.codex/config.toml, with TANDEM_TOKEN set to the token in your shell
[mcp_servers.tandem]
url = "http://your-server-ip:3040/mcp"
bearer_token_env_var = "TANDEM_TOKEN"
```

| Permission | What the agent may do |
|------------|-----------------------|
| (nothing ticked) | Read everything: servers, problems, machines and their settings, snapshots, backups, tasks, pools, datasets, data protection, containers and their logs, waiting updates |
| **Power** | Start, shut down, restart or force-stop VMs and containers |
| **Snapshots** | Take snapshots of machines and datasets, back up a machine now, run a replication |
| **Docker** | Start, stop or restart Docker containers |
| **Updates** | Install the waiting updates on a server (a TrueNAS restarts) |

> [!NOTE]
> Whatever you tick, an agent can never delete anything, open a terminal, add or remove servers or users, or pass its own commands through. `READ_ONLY` turns every change off. Every change an agent makes is in the container log under `agent:` and the token's name (`docker logs tandem | grep agent:`). Remove a token on the same page to lock its agent out at once.

# :logos:youtube-icon: 3 · Video 
::block-youtube{url="https://youtu.be/q4CwX9-QRIE"}
::

