---
title: Dash.
description: A guide to deploying Dash.
published: true
date: '2026-12-23T16:00:02.000Z'
tags: []
editor: markdown
dateCreated: '2026-01-26T14:16:20.520Z'
---

# What is Dash.?

A simple, modern server dashboard, primarily used by smaller private servers.

# 1 · Deploy Dash.
> [!NOTE]
> Dash. needs `privileged: true` and `pid: host` to read all of the host's data. It no longer needs `/` mounted at `/mnt/host`.

> [!WARNING]
> Upgrading from before v8? Settings moved from individual `DASHDOT_*` variables to a YAML config file. Add the `/app/config` mount, then move your old settings into that file or into `DASHDOT_CONFIG`.

:::block-tabs
::block-tab{label="Without GPU" icon="simple-icons:docker"}
```yaml
services:
  dash:
    image: mauricenino/dashdot:latest
    restart: unless-stopped
    container_name: dash
    privileged: true
    pid: host
    ports:
      - '3001:3001'
    volumes:
      - /mnt/tank/configs/dash:/app/config
```

::

::block-tab{label="With GPU" icon="simple-icons:docker"}
```yaml
services:
  dash:
    image: mauricenino/dashdot:nvidia
    restart: unless-stopped
    privileged: true
    pid: host
    deploy:
      resources:
        reservations:
          devices:
            - capabilities:
                - gpu
    ports:
      - '3001:3001'
    volumes:
      - /mnt/tank/configs/dash:/app/config
    environment:
      DASHDOT_CONFIG: |
        general:
          widgets:
            gpu: true
```

::

:::

# 2 · Configuration

On first start, Dash. creates `/mnt/tank/configs/dash/dashdot.yaml` with every option and its default value. Edit the file and restart the container to apply changes. For example, to hide a widget:

```yaml
general:
  widgets:
    network: false
```

You can also pass the same YAML in the `DASHDOT_CONFIG` environment variable, as the GPU tab does. It takes precedence over the file.

> [!NOTE]
> Dash. won't start if the config contains an unknown option or an invalid value. Check the container logs if it keeps restarting.

See the list of all options [here](https://getdashdot.com/docs/configuration).
