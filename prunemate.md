---
title: PruneMate
description: A guide to deploying PruneMate
published: true
date: '2026-12-23T17:05:00.000Z'
tags: []
editor: markdown
dateCreated: '2026-01-15T15:07:33.318Z'
---

# What is PruneMate?
A sleek, lightweight web interface to automatically clean up Docker resources on a schedule.

# :logos:docker-icon: 1 · Deploy PruneMate
```yaml
services:
  prunemate:
    image: anoniemerd/prunemate:latest
    container_name: prunemate
    ports:
      - "7676:8080"
    volumes:
      - /mnt/tank/configs/prunemate/logs:/var/log
      - /mnt/tank/configs/prunemate:/config
    environment:
      - PRUNEMATE_TZ=America/New_York # Change this to your desired timezone
      - PRUNEMATE_DOCKER_HOST=tcp://socket-proxy:2375
      - PRUNEMATE_TIME_24H=true #false for 12-Hour format (AM/PM)
      # Optional: Enable authentication (generate hash with: docker run --rm anoniemerd/prunemate:latest python prunemate.py --gen-hash "password")
      # - PRUNEMATE_AUTH_USER=admin
      # - PRUNEMATE_AUTH_PASSWORD_HASH=your_base64_encoded_hash_here
    depends_on:
      - socket-proxy
    networks:
      - default
      - docker-api
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped

  socket-proxy:
    image: ghcr.io/tecnativa/docker-socket-proxy:latest
    container_name: prunemate-socket-proxy
    environment:
      - CONTAINERS=1
      - IMAGES=1
      - NETWORKS=1
      - VOLUMES=1
      - BUILD=1 # Build cache prune
      - SYSTEM=1 # Build cache preview
      - POST=1 # Required to prune anything
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks:
      - docker-api
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped

networks:
  docker-api:
    internal: true
```

> [!WARNING]
> PruneMate reaches Docker through the socket proxy, but it can still delete images, containers, volumes and networks. Turn on authentication by generating a password hash with the command in the compose comment and uncommenting the two `PRUNEMATE_AUTH_*` lines.

> [!TIP]
> Add the label `prunemate.keep` to any container, image, network or volume that PruneMate should never remove.

> [!NOTE]
> **Upgrading from v1?** Your old compose keeps working, but v2 recommends the socket proxy above. V1.4.0 could write tokens to its logs, so delete the old `prunemate.log*` files in `/mnt/tank/configs/prunemate/logs`.
