---
title: Emby
description: A guide to installing Emby in TrueNAS as well as docker via compose, with automatic hardware transcoding
published: true
date: '2026-11-30T12:00:00.000Z'
tags: []
editor: markdown
dateCreated: '2026-01-15T15:02:25.173Z'
---

# What is Emby?

Emby is a personal media server that lets you access and enjoy your videos, music, and photos on any device. You can also stream live TV, manage your DVR, and control your content with parental controls and DLNA.

# :logos:docker-icon: 1 · Deploy Emby
Everyone starts with the same basic deployment, with no GPU settings. Once Emby is running, the script in section 2 below finds your GPU and sets up hardware transcoding for you.

:::block-tabs
::block-tab{label="Docker Compose" icon="simple-icons:docker"}
```yaml
services:
  emby:
    image: lscr.io/linuxserver/emby:latest
    container_name: emby
    network_mode: host # Enable DLNA and Wake-on-Lan
    environment:
      - PUID=568
      - PGID=568
      - TZ=America/New_York
    volumes:
      - /mnt/tank/configs/emby:/config
      - /mnt/tank/media:/media
    # ports are ignored with network_mode: host; Emby listens on 8096 (HTTP) and 8920 (HTTPS) directly
    # ports:
    #   - 8096:8096 # HTTP port
    #   - 8920:8920 # HTTPS port

    restart: unless-stopped
```

> [!NOTE]
> Don't add any GPU lines yourself (`runtime: nvidia`, `devices:`, `group_add:`). The transcoding script reads your system and adds exactly what your GPU needs. It also works with Emby's official `emby/embyserver` image.

### Permissions & Folder Structure
- **PUID / PGID**: Ensure you use a user/group with the correct permissions for accessing media folders. TrueNAS SCALE defaults to 568:568 for apps.
- **Volumes**: The container structure follows a common-sense naming convention, storing configurations under /mnt/tank/configs/emby
- 📌 Refer to the [Folder-Structure](/Folder-Structure) guide for more details.

::

::block-tab{label="TrueNAS" icon="simple-icons:truenas"}
![](https://wiki.hydrology.cc/screenshot_from_2023-12-11_08-39-08.png)


1. Check the **Emby Server Storage** box to **Enable Host Path for Emby Server Config Volume** and select the correct path as described in the [Folder-Structure](/Folder-Structure) guide. 
1. Click the **Add** button for **Emby Server Extra Host Path Volumes** to pass the `media` directory into the container as **/media**.
1. If you have a GPU, scroll to the **Resource Configuration** section and select it. TrueNAS manages this app's settings, so this is the one GPU step you do by hand. If you have an NVIDIA GPU and don't see it, select the checkbox in **Apps → Configuration → Settings → Install NVIDIA Drivers** first.

> [!WARNING]
> TrueNAS 25.10+ uses NVIDIA's open kernel modules, which only support Turing and newer GPUs (GTX 16xx / RTX 20xx and newer). Older Maxwell, Pascal and Volta cards (GTX 9xx/10xx, Quadro/Tesla M and P) are no longer supported and will not transcode.

> [!TIP]
> Check out [the new docs](https://apps.truenas.com/resources/deploy-emby) from TrueNAS

::

:::

# :mdi:expansion-card: 2 · Hardware Transcoding
Transcoding converts a video on the fly when a device can't play the original, for example a 4K HEVC movie on an older TV, or lower quality when streaming away from home. Your CPU can do this, but a GPU does it much faster and with far less power. Even the graphics built into most Intel CPUs (Quick Sync) handle several streams at once.

The `emby-hw-transcoding.sh` script gives Emby your GPU and switches hardware transcoding on.

> [!IMPORTANT] Emby Premiere required
> Emby only uses the GPU for transcoding with an [Emby Premiere](https://emby.media/premiere.html) subscription. Without one, the script still sets everything up, but Emby keeps transcoding on the CPU.

## 2.1 Run the script
Once Emby has started at least once, open a shell on the machine that runs Docker (the TrueNAS shell, or SSH into your server) and run:

```bash
sudo su -c "wget -O emby-hw-transcoding.sh https://raw.githubusercontent.com/serversathome/ServersatHome/refs/heads/main/emby-hw-transcoding.sh && bash emby-hw-transcoding.sh"
```

The script explains each step as it goes and asks before it changes anything.

> [!TIP]
> When it finishes, play a video and pick a lower quality (for example 720p): Emby's dashboard should show the stream transcoding with a hardware codec. To see which hardware decoders and encoders Emby found on your GPU, open **Transcoding** in Emby's server settings and select **Advanced** under **Enable hardware acceleration when available**. Leave the page without saving if you want to keep **Yes**.

## 2.2 What the script does
1. **Finds your Emby container.** It works with both the official `emby/embyserver` image and `linuxserver/emby`. If you run more than one, it asks which one to set up.
1. **Finds your GPU.** NVIDIA, Intel or AMD, a graphics card or the graphics built into your CPU. If there's no usable GPU, it tells you why (for example a missing NVIDIA driver, or a VM without the GPU passed through) and changes nothing.
1. **Leaves the codecs to Emby.** Emby tests your GPU itself every time it starts and turns on every hardware codec it finds, in its own default order, so there's nothing for the script to measure.
1. **Gives Emby access to the GPU.** If the container can't use the GPU yet, it shows the lines it will add to your compose file and asks first. It keeps a backup, then recreates the container. The lines come from your system, never from an example:
   - **Intel / AMD, linuxserver image**: a `devices:` entry for `/dev/dri`, and `group_add:` with the group IDs that own your GPU's devices, each commented with the device it unlocks.
   - **Intel / AMD, official image**: the same `devices:` entry, with the group IDs added to the image's `GIDLIST` variable instead (that image runs Emby with the groups listed there). If you already give them through `group_add:`, nothing is added.
   - **NVIDIA**: `runtime: nvidia` plus `NVIDIA_VISIBLE_DEVICES=all` and `NVIDIA_DRIVER_CAPABILITIES=all` in your `environment:` list.
1. **Switches hardware transcoding on.** It shows your current settings next to the new ones and asks first. Then it stops Emby for a few seconds, saves the settings, and starts it again:
   - **Enable hardware acceleration when available**: **Yes**, so Emby uses the codecs it detected. If you already chose **Advanced** with your own codec list, it's kept.
   - **Hardware encoding**: on.
   - **Hardware accelerated tone mapping**: on, so HDR videos look right on normal screens.

   Emby 4.10 and later keep these settings in their database (`data/library.db` in Emby's config folder), so that's where the script changes them; older versions use `config/encoding.xml`. Your other settings stay as they are, and a backup is kept next to the database (or file).

> [!NOTE] An old encoding.xml on Emby 4.10+
> Since Emby 4.10, `config/encoding.xml` is a leftover from before the upgrade and Emby no longer reads it, so it may not match what the Transcoding page shows. That's expected. Change settings on the Transcoding page (or with the script), not in that file.

At the end, the script reads the hardware detection log Emby writes every time it starts (`logs/hardware_detection-*.txt` in Emby's config folder) and shows what Emby found: the hardware codecs for each type (for example Intel QuickSync and VAAPI), which of them can tone map HDR in the GPU driver, whether OpenCL tone mapping works, and whether Emby started with the settings the script saved. If Emby found no way to tone map HDR, it warns you, because HDR videos would then look washed out on normal screens. That report shows what's possible. To see what Emby actually used for a video, play it at a lower quality and check its transcoding details in Emby's dashboard.

You don't need an Emby login or API key, and the script is safe to run again any time, for example after changing your GPU.

## 2.3 Where it works
| System | Notes |
| --- | --- |
| TrueNAS SCALE | Works with a Docker Compose / Dockge stack or the TrueNAS app. For the TrueNAS app, select the GPU in the app settings first (see the TrueNAS tab above). |
| Ubuntu / Debian | Any Linux machine running Emby in Docker. |
| Proxmox VM | Pass the GPU through to the VM first (**Hardware → Add → PCI Device**), then run the script inside the VM. |
| Proxmox LXC | Pass `/dev/dri` into the LXC first (**Resources → Add → Device Passthrough**), then run the script inside the LXC. |

> [!WARNING] NVIDIA GPUs
> The NVIDIA driver and container toolkit must be installed before you run the script. On TrueNAS, select the checkbox in **Apps → Configuration → Settings → Install NVIDIA Drivers**. Elsewhere, install the NVIDIA driver and the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html).

> [!NOTE] Started your container with Portainer or docker run?
> The script can't edit those, so it prints the exact lines to add instead. Add them, recreate the container, and run the script again to finish.

# 3 · Emby Configuration

## 3.1 Setup Media Libraries

1. Click **\+ New Library**
2. Set the Content Type to match the folder (Movies for /media/movies and TV Shows for /media/tv)
1. Click on the **+** next to Folders and add the appropriate folder
1. Click the green **OK** at the bottom and leave the rest of the settings the same
1. Do the same thing for your second library for TV Shows.

> [!NOTE]
> **Spinning Blue Circle?**
> When you arrive at the home screen, you will probably see a spinning blue circle in the middle of the page. To stop this from happening in the future, click the **cog wheel** in the top right corner, then **Home Screen** in the left pane, and on **Section 4** change **Live TV** to **None**.


## 3.2 Watching Content

To watch content on a device in your house on your home network, download the Emby App from wherever your device gets apps from. When you start the Emby app, manually add a server; don't click Emby Connect. Type in the IP Address of your server (for me it would look like http://192.168.1.215/) and use the default port of 8096. Once its connected you should see the sign-in screen with your name on it. If not, use the manual login and type the username and password you set up earlier.

# 4 · Using NPM
If you are using [Nginx Proxy Manager](/nginx) to route your traffic use these settings to be sure you're not caching media:

![screenshot_from_2025-03-28_07-39-15.png](/screenshot-from-2025-03-28-07-39-15.png)

| Field | Value |
| --- | --- |
| location | `/` |
| Cog Icon | click this to expand the box at the bottom |
| scheme | http |
| Forward Hostname / IP | private IPv4 of your media server |
| Forward Port | port media server is running on | 
| expandable box | `add_header Cache-Control "no-store, no-cache, must-revalidate, proxy-revalidate"; add_header Pragma "no-cache"; add_header Expires "0";` | 

