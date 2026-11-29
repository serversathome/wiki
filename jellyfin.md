---
title: Jellyfin
description: A guide to deploying Jellyfin on TrueNAS as well as Docker, with automatic hardware transcoding
published: true
date: '2026-11-29T12:00:00.000Z'
tags: []
editor: markdown
dateCreated: '2026-01-15T15:05:36.259Z'
---

# What is Jellyfin?

Jellyfin enables you to collect, manage, and stream your media. Run the Jellyfin server on your system and gain access to the leading free-software entertainment system, bells and whistles included.

# :logos:docker-icon: 1 · Deploy Jellyfin
Everyone starts with the same basic deployment, with no GPU settings. Once Jellyfin is running, the script in section 2 below finds your GPU and sets up hardware transcoding for you.

:::block-tabs
::block-tab{label="Docker Compose" icon="simple-icons:docker"}
```yaml
services:
  jellyfin:
    container_name: jellyfin
    image: lscr.io/linuxserver/jellyfin:latest
    environment:
      - PUID=568
      - PGID=568
      - TZ=America/New_York
    ports:
      - '8096:8096'
    restart: unless-stopped
    volumes:
      - /mnt/tank/configs/jellyfin:/config
      - /mnt/tank/media:/media
```

> [!NOTE]
> Don't add any GPU lines yourself (`runtime: nvidia`, `devices:`, `group_add:`). The transcoding script reads your system and adds exactly what your GPU needs.

### Permissions & Folder Structure
- **PUID / PGID**: Ensure you use a user/group with the correct permissions for accessing media folders. TrueNAS SCALE defaults to 568:568 for apps.
- **Volumes**: The container structure follows a common-sense naming convention, storing configurations under /mnt/tank/configs/jellyfin
- 📌 Refer to the [Folder-Structure](/Folder-Structure) guide for more details.

::

::block-tab{label="TrueNAS" icon="simple-icons:truenas"}

::block-steps
1. Under **Storage Configuration**, set **Jellyfin Config Storage** and **Jellyfin Cache Storage** to **Type: Host Path** and select the correct paths as described in the [Folder-Structure](/Folder-Structure) guide.
1. Under **Additional Storage**, click **Add**, set **Type: Host Path**, set the **Mount Path** to **/media** and select your `media` directory.
1. If you have a GPU, scroll to **Resources Configuration** and select it under **GPU Configuration**. TrueNAS manages this app's settings, so this is the one GPU step you do by hand. If you have an NVIDIA GPU and don't see it, select the checkbox in **Apps → Configuration → Settings → Install NVIDIA Drivers** first.
::

> [!TIP]
> Check out [the new docs](https://apps.truenas.com/resources/deploy-jellyfin) from TrueNAS

> [!TIP]
> [Jellyfin.org official TrueNAS Documentation](https://jellyfin.org/docs/general/installation/advanced/truenas/)

::

:::

# :mdi:expansion-card: 2 · Hardware Transcoding
Transcoding converts a video on the fly when a device can't play the original, for example a 4K HEVC movie on an older TV, or lower quality when streaming away from home. Your CPU can do this, but a GPU does it much faster and with far less power. Even the graphics built into most Intel CPUs (Quick Sync) handle several streams at once.

Every GPU supports a different set of codecs, which makes Jellyfin's transcoding page hard to fill in by hand. The `jellyfin-hw-transcoding.sh` script works it out for you.

## 2.1 Run the script
Once Jellyfin has started at least once, open a shell on the machine that runs Docker (the TrueNAS shell, or SSH into your server) and run:

```bash
sudo su -c "wget -O jellyfin-hw-transcoding.sh https://raw.githubusercontent.com/serversathome/ServersatHome/refs/heads/main/jellyfin-hw-transcoding.sh && bash jellyfin-hw-transcoding.sh"
```

The script explains each step as it goes and asks before it changes anything. It takes a couple of minutes.

> [!TIP]
> When it finishes, play a video and pick a lower quality (for example 720p) in the player. **Dashboard → Activity**, or **Playback Info** in the player, should show the video transcoding with hardware acceleration.

## 2.2 What the script does
1. **Finds your Jellyfin container.** If you run more than one, it asks which one to set up.
1. **Finds your GPU.** NVIDIA, Intel or AMD, a graphics card or the graphics built into your CPU. If there's no usable GPU, it tells you why (for example a missing NVIDIA driver, or a VM without the GPU passed through) and changes nothing.
1. **Tests what your GPU can really do.** It runs Jellyfin's own ffmpeg in a temporary container and tries each codec: which ones it can decode, which it can encode, 10-bit support, low-power encoding and HDR tone mapping. Nothing is left behind afterwards.
1. **Gives Jellyfin access to the GPU.** If the container can't see the GPU yet, it shows the lines it will add to your compose file and asks first. It keeps a backup, then recreates the container. The lines come from your system, never from an example:
   - **Intel / AMD**: a `devices:` entry for `/dev/dri`, and `group_add:` with the group IDs that own your GPU's devices, each commented with the device it unlocks.
   - **NVIDIA**: `runtime: nvidia` plus `NVIDIA_VISIBLE_DEVICES=all` and `NVIDIA_DRIVER_CAPABILITIES=all` in your `environment:` list.
   - **Intel with the linuxserver image**: the OpenCL add-on for full HDR tone mapping (see [2.4](#24-full-hdr-tone-mapping-on-intel) below).
1. **Checks from inside the container** that Jellyfin can really use the GPU.
1. **Sets up Dashboard → Playback → Transcoding.** It shows your current settings next to the new ones and asks first. Then it stops Jellyfin for a few seconds, saves the settings, and starts it again. Your other settings stay as they are, and a backup of the old settings is kept.

You don't need a Jellyfin login or API key, and the script is safe to run again any time, for example after changing your GPU.

## 2.3 Where it works
| System | Notes |
| --- | --- |
| TrueNAS SCALE | Works with a Docker Compose / Dockge stack or the TrueNAS app. For the TrueNAS app, select the GPU in the app settings first (see the TrueNAS tab above). |
| Ubuntu / Debian | Any Linux machine running Jellyfin in Docker. |
| Proxmox VM | Pass the GPU through to the VM first (**Hardware → Add → PCI Device**), then run the script inside the VM. |
| Proxmox LXC | Pass `/dev/dri` into the LXC first (**Resources → Add → Device Passthrough**), then run the script inside the LXC. |

> [!WARNING] NVIDIA GPUs
> The NVIDIA driver and container toolkit must be installed before you run the script. On TrueNAS, select the checkbox in **Apps → Configuration → Settings → Install NVIDIA Drivers**. Elsewhere, install the NVIDIA driver and the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html).

> [!NOTE] Started your container with Portainer or docker run?
> The script can't edit those, so it prints the exact lines to add instead. Add them, recreate the container, and run the script again to finish.

## 2.4 Full HDR tone mapping on Intel
Tone mapping makes HDR movies look right on normal (SDR) screens. Without it they look washed out. Intel GPUs can tone map HDR10 through their driver, but HLG and Dolby Vision need Intel's OpenCL runtime. The linuxserver image leaves it out and offers it as an add-on (a "mod").

The script adds it for you: if it finds an Intel GPU and the linuxserver image without OpenCL, it adds this line to your compose file along with the GPU lines (or on its own, if Jellyfin already has the GPU):

```yaml
    environment:
      - DOCKER_MODS=linuxserver/mods:jellyfin-opencl-intel
```

The add-on installs when the container starts, so that first start takes a minute longer. The script waits for it, checks OpenCL works, and turns on full tone mapping. If you already use `DOCKER_MODS`, it adds the add-on to the end of your existing value, separated by `|`.

> [!NOTE]
> You can say no to the add-on and keep the rest of the setup. If the script can't edit your compose file (Portainer, `docker run`), it shows the line to add by hand at the end.

# 3 · Jellyfin Configuration

## 3.1 Setup Media Libraries

::block-steps
1. Click **\+ New Library**
2. Set the Content Type to match the folder (Movies for /media/movies and TV Shows for /media/tv)
1. Click on the **+** next to Folders and add the appropriate folder
1. Click the green **OK** at the bottom and leave the rest of the settings the same
1. Do the same thing for your second library for TV Shows.
::

## 3.2 Watching Content

To watch content on a device in your house on your home network, download the Jellyfin App from wherever your device gets apps from. When you start the Jellyfin app, manually add a server. Type in the IP Address of your server (for me it would look like `http://192.168.1.215`) and use the default port of `8096`. Once its connected you should see the sign-in screen with your name on it. If not, use the manual login and type the username and password you set up earlier.

# :logos:youtube-icon: 4 · Video
::block-youtube{url="https://youtu.be/VNhsR2lpntc"}
::

# 5 · Using NPM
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

# :logos:youtube-icon: 6 · Plug-ins

::block-youtube{url="https://youtu.be/6oUOi8-09E8"}
::
