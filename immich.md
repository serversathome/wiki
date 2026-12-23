---
title: Immich
description: A guide to deploying Immich on TrueNAS and via docker
published: true
date: '2026-12-23T16:00:01.000Z'
tags: []
editor: markdown
dateCreated: '2026-01-15T15:05:25.101Z'
---

# What is Immich?
Easily back up, organize, and manage your photos on your own server. Immich helps you browse, search and organize your photos and videos with ease, without sacrificing your privacy.

# 1 · Deploy Immich

> [!CAUTION]
> Already running Immich with Docker Compose? Don't paste the new database image over your existing one. The compose files below use Postgres 19, which can't open a Postgres 14 `db` folder. Follow [Upgrading from v3 to v4](#h-2-upgrading-from-v3-to-v4) first.

> [!WARNING]
> Upgrading from before v1.133? Do the VectorChord migration first (see the [v3.0.0 release notes](https://github.com/immich-app/immich/releases/tag/v3.0.0)).

:::block-tabs
::block-tab{label="Custom Builder"}
Immich has a custom yaml compose builder you can try [here!](https://immich.app/docker-compose-builder)

![screenshot_from_2026-09-11_08-40-01.png](/screenshot-from-2026-09-11-08-40-01.png)

::

::block-tab{label="TrueNAS" icon="simple-icons:truenas"}
![screenshot_from_2025-04-30_08-01-41.png](/screenshot-from-2025-04-30-08-01-41.png)

::block-steps
1. Set a database and redis password
1. If you have an nVidia GPU, select the **Cuda Machine Learning Image** for the **Machine Learning Image Type**
1. Set **Host Path Storage** for **Data** and **Postgres Storage** options

   > [!NOTE]
   > Since Immich runs as `root` **Generic permissions** are fine for all of these datasets

   > [!WARNING]
   > The **Postgres Data Storage** needs the **☑ Automatic Permissions** checkbox checked!

1. If you can, increase limits on the **Resources Configuration**
::

> [!TIP]
> Check out [the new docs](https://apps.truenas.com/resources/deploy-immich) from TrueNAS

::

::block-tab{label="Docker Compose - CPU" icon="simple-icons:docker"}
```yaml
services:
  immich-server:
    container_name: immich_server
    image: ghcr.io/immich-app/immich-server:${IMMICH_VERSION:-release}
    volumes:
      - ${UPLOAD_LOCATION}:/data
      - ${CACHE_LOCATION}:/cache
      - /etc/localtime:/etc/localtime:ro
    env_file:
      - .env
    ports:
      - '2283:2283'
    depends_on:
      - redis
      - database
    restart: unless-stopped
    healthcheck:
      disable: false

  immich-machine-learning:
    container_name: immich_machine_learning
    image: ghcr.io/immich-app/immich-machine-learning:${IMMICH_VERSION:-release}
    volumes:
      - model-cache:/cache
    env_file:
      - .env
    restart: unless-stopped
    healthcheck:
      disable: false

  redis:
    container_name: immich_redis
    image: docker.io/valkey/valkey:9@sha256:3add1a336a920ea54770a001ab6feb3da5fceea96a40373a3a2cd469b815f0b7
    healthcheck:
      test: redis-cli ping | grep -q PONG || exit 1
    restart: unless-stopped

  database:
    container_name: immich_postgres
    image: ghcr.io/immich-app/postgres:19-vectorchord1.5.0
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_USER: ${DB_USERNAME}
      POSTGRES_DB: ${DB_DATABASE_NAME}
      POSTGRES_INITDB_ARGS: '--data-checksums'
      # Uncomment the DB_STORAGE_TYPE: 'HDD' var if your database isn't stored on SSDs
      # DB_STORAGE_TYPE: 'HDD'
    volumes:
      - ${DB_DATA_LOCATION}:/var/lib/postgresql/data
    shm_size: 128mb
    restart: unless-stopped
    healthcheck:
      disable: false

volumes:
  model-cache:
```

### env Variables

 ```yaml
UPLOAD_LOCATION=/mnt/tank/configs/immich/uploads
CACHE_LOCATION=/mnt/tank/configs/immich/cache
IMMICH_VERSION=v4
DB_DATA_LOCATION=/mnt/tank/configs/immich/db
DB_PASSWORD=postgres
DB_USERNAME=postgres
DB_DATABASE_NAME=immich
 ```

> [!CAUTION]
> Make sure to change the `DB_PASSWORD` to something random! Use only the characters `A-Za-z0-9` (no special characters or spaces), e.g. generate one with `openssl rand -hex 24`.

Set the `IMMICH_VERSION` based on the releases [here](https://github.com/immich-app/immich/releases/). `v4` follows the current major version; pin a specific version like `v4.0.1` if you prefer.

### Folder Structure
```xml
tank
 └── configs
   └── immich
        ├── uploads
        ├── cache
        └── db
```

- The `uploads` directory will be where all photos are stored in individual folders per user
- The `cache` directory holds data Immich can download again, so it doesn't need a backup. Keep it on fast storage, ideally an SSD

> [!NOTE]
> Since Immich runs as `root` **Generic permissions** are fine for all of these datasets

::

::block-tab{label="Docker Compose - Nvidia GPU" icon="simple-icons:docker"}
```yaml
services:
  immich-server:
    container_name: immich_server
    image: ghcr.io/immich-app/immich-server:${IMMICH_VERSION:-release}
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities:
                - gpu
                - compute
                - video
    volumes:
      - ${UPLOAD_LOCATION}:/data
      - ${CACHE_LOCATION}:/cache
      - /etc/localtime:/etc/localtime:ro
    env_file:
      - .env
    ports:
      - '2283:2283'
    depends_on:
      - redis
      - database
    restart: unless-stopped
    healthcheck:
      disable: false

  immich-machine-learning:
    container_name: immich_machine_learning
    image: ghcr.io/immich-app/immich-machine-learning:${IMMICH_VERSION:-release}-cuda
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities:
                - gpu
    volumes:
      - model-cache:/cache
    env_file:
      - .env
    restart: unless-stopped
    healthcheck:
      disable: false

  redis:
    container_name: immich_redis
    image: docker.io/valkey/valkey:9@sha256:3add1a336a920ea54770a001ab6feb3da5fceea96a40373a3a2cd469b815f0b7
    healthcheck:
      test: redis-cli ping | grep -q PONG || exit 1
    restart: unless-stopped

  database:
    container_name: immich_postgres
    image: ghcr.io/immich-app/postgres:19-vectorchord1.5.0
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_USER: ${DB_USERNAME}
      POSTGRES_DB: ${DB_DATABASE_NAME}
      POSTGRES_INITDB_ARGS: '--data-checksums'
      # Uncomment the DB_STORAGE_TYPE: 'HDD' var if your database isn't stored on SSDs
      # DB_STORAGE_TYPE: 'HDD'
    volumes:
      - ${DB_DATA_LOCATION}:/var/lib/postgresql/data
    shm_size: 128mb
    restart: unless-stopped
    healthcheck:
      disable: false

volumes:
  model-cache:
```

### env Variables

 ```yaml
UPLOAD_LOCATION=/mnt/tank/configs/immich/uploads
CACHE_LOCATION=/mnt/tank/configs/immich/cache
IMMICH_VERSION=v4
DB_DATA_LOCATION=/mnt/tank/configs/immich/db
DB_PASSWORD=postgres
DB_USERNAME=postgres
DB_DATABASE_NAME=immich
MACHINE_LEARNING_MODEL_TTL=0
MACHINE_LEARNING_MODEL_TTL_POLL_S=0
 ```

> [!CAUTION]
> Make sure to change the `DB_PASSWORD` to something random! Use only the characters `A-Za-z0-9` (no special characters or spaces), e.g. generate one with `openssl rand -hex 24`.

Set the `IMMICH_VERSION` based on the releases [here](https://github.com/immich-app/immich/releases/). `v4` follows the current major version; pin a specific version like `v4.0.1` if you prefer.

> [!NOTE]
> In case you want to use multiple gpus see: [https://docs.immich.app/features/ml-hardware-acceleration#multi-gpu](https://docs.immich.app/features/ml-hardware-acceleration#multi-gpu)
> The GPU must have compute capability 5.2 or greater.
> The server must have the official NVIDIA driver installed.
> The installed driver must be >= 545 (it must support CUDA 12.3).

### Folder Structure

```xml
tank
 └── configs
   └── immich
        ├── uploads
        ├── cache
        └── db
```

- The `uploads` directory will be where all photos are stored in individual folders per user
- The `cache` directory holds data Immich can download again, so it doesn't need a backup. Keep it on fast storage, ideally an SSD

> [!NOTE]
> Since Immich runs as `root` **Generic permissions** are fine for all of these datasets

### Confirming GPU Utilization

To confirm you are actually using your GPU, you should do the following:

::block-steps
1. On TrueNAS go to System > Shell
2. Run `watch -d -n 1 nvidia-smi` inside the terminal
3. You should be able to see a python process running if there is a job running for Smart Search, Facial Detection or Facial Recognition
::

This is under assumption that you have some content in your library.

::

::block-tab{label="Docker Compose - AMD GPU" icon="simple-icons:docker"}
```yaml
services:
  immich-server:
    container_name: immich_server
    image: ghcr.io/immich-app/immich-server:${IMMICH_VERSION:-release}
    devices:
      - /dev/dri:/dev/dri
    volumes:
      - ${UPLOAD_LOCATION}:/data
      - ${CACHE_LOCATION}:/cache
      - /etc/localtime:/etc/localtime:ro
    env_file:
      - .env
    ports:
      - '2283:2283'
    depends_on:
      - redis
      - database
    restart: unless-stopped
    healthcheck:
      disable: false

  immich-machine-learning:
    container_name: immich_machine_learning
    image: ghcr.io/immich-app/immich-machine-learning:${IMMICH_VERSION:-release}-rocm
    group_add:
      - video
    devices:
      - /dev/dri:/dev/dri
      - /dev/kfd:/dev/kfd
    volumes:
      - model-cache:/cache
    env_file:
      - .env
    restart: unless-stopped
    healthcheck:
      disable: false

  redis:
    container_name: immich_redis
    image: docker.io/valkey/valkey:9@sha256:3add1a336a920ea54770a001ab6feb3da5fceea96a40373a3a2cd469b815f0b7
    healthcheck:
      test: redis-cli ping | grep -q PONG || exit 1
    restart: unless-stopped

  database:
    container_name: immich_postgres
    image: ghcr.io/immich-app/postgres:19-vectorchord1.5.0
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_USER: ${DB_USERNAME}
      POSTGRES_DB: ${DB_DATABASE_NAME}
      POSTGRES_INITDB_ARGS: '--data-checksums'
      # Uncomment the DB_STORAGE_TYPE: 'HDD' var if your database isn't stored on SSDs
      # DB_STORAGE_TYPE: 'HDD'
    volumes:
      - ${DB_DATA_LOCATION}:/var/lib/postgresql/data
    shm_size: 128mb
    restart: unless-stopped
    healthcheck:
      disable: false

volumes:
  model-cache:
```

> [!NOTE]
> The GPU must be supported by ROCm. If it isn't officially supported, you can attempt to use the `HSA_OVERRIDE_GFX_VERSION` environmental variable: `HSA_OVERRIDE_GFX_VERSION=<a supported version, e.g. 10.3.0>`. If this doesn't work, you might need to also set `HSA_USE_SVM=0`.
> The ROCm image is quite large and requires at least 35GiB of free disk space. However, pulling later updates to the service through Docker will generally only amount to a few hundred megabytes as the rest will be cached.
> This backend is new and may experience some issues. For example, GPU power consumption can be higher than usual after running inference, even if the machine learning service is idle. In this case, it will only go back to normal after being idle for 5 minutes (configurable with the [MACHINE_LEARNING_MODEL_TTL](https://docs.immich.app/install/environment-variables) setting).

### env Variables

 ```yaml
UPLOAD_LOCATION=/mnt/tank/configs/immich/uploads
CACHE_LOCATION=/mnt/tank/configs/immich/cache
IMMICH_VERSION=v4
DB_DATA_LOCATION=/mnt/tank/configs/immich/db
DB_PASSWORD=postgres
DB_USERNAME=postgres
DB_DATABASE_NAME=immich
MACHINE_LEARNING_MODEL_TTL=0
MACHINE_LEARNING_MODEL_TTL_POLL_S=0
 ```

> [!CAUTION]
> Make sure to change the `DB_PASSWORD` to something random! Use only the characters `A-Za-z0-9` (no special characters or spaces), e.g. generate one with `openssl rand -hex 24`.

Set the `IMMICH_VERSION` based on the releases [here](https://github.com/immich-app/immich/releases/). `v4` follows the current major version; pin a specific version like `v4.0.1` if you prefer.


### Folder Structure

```xml
tank
 └── configs
   └── immich
        ├── uploads
        ├── cache
        └── db
```

- The `uploads` directory will be where all photos are stored in individual folders per user
- The `cache` directory holds data Immich can download again, so it doesn't need a backup. Keep it on fast storage, ideally an SSD

> [!NOTE]
> Since Immich runs as `root` **Generic permissions** are fine for all of these datasets

### Confirming GPU Utilization

To confirm you are actually using your GPU, you should do the following:

::block-steps
1. On TrueNAS go to System > Shell
2. Run `docker exec -it immich_machine_learning bash` to enter the container
3. First you will have to update the repositories and install radeontop package by running

   ```sh
   apt update && apt install radeontop
   ```

4. Run `radeontop` inside the terminal
5. You should be able to see usage increasing if there is a job running for Smart Search, Facial Detection or Facial Recognition
::

This is under assumption that you have some content in your library.

::

::block-tab{label="Docker Compose - Intel GPU/iGPU" icon="simple-icons:docker"}
```yaml
services:
  immich-server:
    container_name: immich_server
    image: ghcr.io/immich-app/immich-server:${IMMICH_VERSION:-release}
    devices:
      - /dev/dri:/dev/dri
    volumes:
      - ${UPLOAD_LOCATION}:/data
      - ${CACHE_LOCATION}:/cache
      - /etc/localtime:/etc/localtime:ro
    env_file:
      - .env
    ports:
      - '2283:2283'
    depends_on:
      - redis
      - database
    restart: unless-stopped
    healthcheck:
      disable: false

  immich-machine-learning:
    container_name: immich_machine_learning
    image: ghcr.io/immich-app/immich-machine-learning:${IMMICH_VERSION:-release}-openvino
    devices:
      - /dev/dri:/dev/dri
    volumes:
      - model-cache:/cache
    env_file:
      - .env
    restart: unless-stopped
    healthcheck:
      disable: false

  redis:
    container_name: immich_redis
    image: docker.io/valkey/valkey:9@sha256:3add1a336a920ea54770a001ab6feb3da5fceea96a40373a3a2cd469b815f0b7
    healthcheck:
      test: redis-cli ping | grep -q PONG || exit 1
    restart: unless-stopped

  database:
    container_name: immich_postgres
    image: ghcr.io/immich-app/postgres:19-vectorchord1.5.0
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_USER: ${DB_USERNAME}
      POSTGRES_DB: ${DB_DATABASE_NAME}
      POSTGRES_INITDB_ARGS: '--data-checksums'
      # Uncomment the DB_STORAGE_TYPE: 'HDD' var if your database isn't stored on SSDs
      # DB_STORAGE_TYPE: 'HDD'
    volumes:
      - ${DB_DATA_LOCATION}:/var/lib/postgresql/data
    shm_size: 128mb
    restart: unless-stopped
    healthcheck:
      disable: false

volumes:
  model-cache:
```

> [!NOTE]
> Integrated GPUs are more likely to experience issues than discrete GPUs, especially for older processors or servers with low RAM.
> Ensure the server's kernel version is new enough to use the device for hardware accceleration.
> Expect higher RAM usage when using OpenVINO compared to CPU processing.

### env Variables

 ```yaml
UPLOAD_LOCATION=/mnt/tank/configs/immich/uploads
CACHE_LOCATION=/mnt/tank/configs/immich/cache
IMMICH_VERSION=v4
DB_DATA_LOCATION=/mnt/tank/configs/immich/db
DB_PASSWORD=postgres
DB_USERNAME=postgres
DB_DATABASE_NAME=immich
MACHINE_LEARNING_MODEL_TTL=0
MACHINE_LEARNING_MODEL_TTL_POLL_S=0
 ```

> [!CAUTION]
> Make sure to change the `DB_PASSWORD` to something random! Use only the characters `A-Za-z0-9` (no special characters or spaces), e.g. generate one with `openssl rand -hex 24`.

Set the `IMMICH_VERSION` based on the releases [here](https://github.com/immich-app/immich/releases/). `v4` follows the current major version; pin a specific version like `v4.0.1` if you prefer.


### Folder Structure

```xml
tank
 └── configs
   └── immich
        ├── uploads
        ├── cache
        └── db
```

- The `uploads` directory will be where all photos are stored in individual folders per user
- The `cache` directory holds data Immich can download again, so it doesn't need a backup. Keep it on fast storage, ideally an SSD

> [!NOTE]
> Since Immich runs as `root` **Generic permissions** are fine for all of these datasets

### Confirming GPU Utilization

To confirm you are actually using your GPU, you should do the following:

::block-steps
1. On TrueNAS go to System > Shell
2. Run `intel_gpu_top` inside the terminal
3. You should be able to see a python process running if there is a job running for Smart Search, Facial Detection or Facial Recognition
::

This is under assumption that you have some content in your library.

::

::block-tab{label="Docker Compose - VAAPI (Intel/AMD/Nvidia)" icon="simple-icons:docker"}
```yaml
services:
  immich-server:
    container_name: immich_server
    image: ghcr.io/immich-app/immich-server:${IMMICH_VERSION:-release}
    devices:
      - /dev/dri:/dev/dri
    volumes:
      - ${UPLOAD_LOCATION}:/data
      - ${CACHE_LOCATION}:/cache
      - /etc/localtime:/etc/localtime:ro
    env_file:
      - .env
    ports:
      - '2283:2283'
    depends_on:
      - redis
      - database
    restart: unless-stopped
    healthcheck:
      disable: false

  immich-machine-learning:
    container_name: immich_machine_learning
    image: ghcr.io/immich-app/immich-machine-learning:${IMMICH_VERSION:-release}
    volumes:
      - model-cache:/cache
    env_file:
      - .env
    restart: unless-stopped
    healthcheck:
      disable: false

  redis:
    container_name: immich_redis
    image: docker.io/valkey/valkey:9@sha256:3add1a336a920ea54770a001ab6feb3da5fceea96a40373a3a2cd469b815f0b7
    healthcheck:
      test: redis-cli ping | grep -q PONG || exit 1
    restart: unless-stopped

  database:
    container_name: immich_postgres
    image: ghcr.io/immich-app/postgres:19-vectorchord1.5.0
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_USER: ${DB_USERNAME}
      POSTGRES_DB: ${DB_DATABASE_NAME}
      POSTGRES_INITDB_ARGS: '--data-checksums'
      # Uncomment the DB_STORAGE_TYPE: 'HDD' var if your database isn't stored on SSDs
      # DB_STORAGE_TYPE: 'HDD'
    volumes:
      - ${DB_DATA_LOCATION}:/var/lib/postgresql/data
    shm_size: 128mb
    restart: unless-stopped
    healthcheck:
      disable: false

volumes:
  model-cache:
```

> [!NOTE]
> In case your graphics card, dedicated or integrated, doesn't support machine learning, you can still accelerate transcoding!
>
> You may want to choose a slower preset than for software transcoding to maintain quality and efficiency
> While you can use VAAPI with NVIDIA and Intel devices, prefer the more specific APIs since they're more optimized for their respective devices

### env Variables

 ```yaml
UPLOAD_LOCATION=/mnt/tank/configs/immich/uploads
CACHE_LOCATION=/mnt/tank/configs/immich/cache
IMMICH_VERSION=v4
DB_DATA_LOCATION=/mnt/tank/configs/immich/db
DB_PASSWORD=postgres
DB_USERNAME=postgres
DB_DATABASE_NAME=immich
 ```

> [!CAUTION]
> Make sure to change the `DB_PASSWORD` to something random! Use only the characters `A-Za-z0-9` (no special characters or spaces), e.g. generate one with `openssl rand -hex 24`.

Set the `IMMICH_VERSION` based on the releases [here](https://github.com/immich-app/immich/releases/). `v4` follows the current major version; pin a specific version like `v4.0.1` if you prefer.

### Folder Structure
```xml
tank
 └── configs
   └── immich
        ├── uploads
        ├── cache
        └── db
```

- The `uploads` directory will be where all photos are stored in individual folders per user
- The `cache` directory holds data Immich can download again, so it doesn't need a backup. Keep it on fast storage, ideally an SSD

> [!NOTE]
> Since Immich runs as `root` **Generic permissions** are fine for all of these datasets

::

:::

# 2 · Upgrading from v3 to v4

These steps are for Docker Compose installs. The TrueNAS app manages its own Postgres image, so there you only need to update the app.

::block-steps
1. [Back up your database](https://docs.immich.app/administration/backup-and-restore) and update the mobile apps. A v4 server doesn't support v2 of the mobile app
1. Stop the whole stack, including Postgres
1. Set `IMMICH_VERSION=v4` and add `CACHE_LOCATION` to your env variables, then add the `${CACHE_LOCATION}:/cache` line to `immich-server`
1. Change the `database` image to the **upgrade** version. It converts a Postgres 14 to 18 folder to Postgres 19 in place:

   ```yaml
   image: ghcr.io/immich-app/postgres:19-vectorchord1.5.0-upgrade
   ```

1. Start the stack. Postgres restarts during the upgrade, so a few connection errors in the Immich logs are normal
1. Once everything works, you can switch to `ghcr.io/immich-app/postgres:19-vectorchord1.5.0`. This only saves disk space, staying on the `-upgrade` image is fine
::

> [!NOTE]
> The Postgres upgrade is optional in v4. To put it off, keep your current `database` image as long as it has VectorChord 0.4 or newer (`14-vectorchord0.4.3-pgvectors0.2.0` does). Immich plans to deprecate Postgres versions older than 18 in v5.

Other changes in v4 to know about:

- The optimized `v2` machine learning models are now the default, so you can remove `MACHINE_LEARNING_MODEL_REVISION=v2`. If you never set it, the new models download on first use. Set it to `main` to keep the old models
- Immich now sends stricter security headers. If you use a custom map style or embed Immich in another site (such as a dashboard iframe), set `IMMICH_HELMET_FILE=false` or supply your own helmet file

See Immich's [v4 migration guide](https://immich.app/blog/v4-migration) for the full list.

# 3 · Adding External Libraries

::block-steps
1. If installing from the TrueNAS apps catalog, under **Storage Configuration →  Additional Storage**, add a host path pointed to where your photos are stored
1. If installing via docker compose, add an additional line in the `immich_server` section pointed to where your photos are stored
1. Click the circle with the letter in the top right and select **Administration**
1. Select **External Libraries** in the left panel
1. Select an external library owner
1. Click the 3 dots at the end of the row which was just created
1. Select **Edit Import Paths**
1. Select **Add Path**
1. Add the path you mounted earlier and click **Add**
1. Click **Save**
::

# 4 · Migrating to New Dataset Structure
Assuming you have the following legacy datasets:
```xml
tank
 └── configs
   └── immich
        ├── backups [dataset]
        ├── library [dataset]
        ├── profile [dataset]
        ├── thumbs [dataset]
        ├── video [dataset]
        ├── uploads [dataset]
        └── db [dataset]
```
You need to migrate to the new datasets, where `data` has the sub-directories `{backups, library, profile, thumbs, encoded-video, upload}`. **Sub-directory naming is important**, and will break the app if not done correctly. I am calling the new parent dataset `immich1` for clarity.
```xml
tank
 └── configs
   └── immich1
        ├── data [dataset]
             ├── backups [directory]
             ├── library [directory]
             ├── profile [directory]
             ├── thumbs [directory]
             ├── encoded-video [directory]
             └── upload [directory]
        └── db [dataset]
```

::block-steps
1. Create new parent dataset (I am calling this `immich1` for simplicity & clarity) with **apps** permission preset
1. Create two sub-datasets: `data` and `db` with **apps** permission preset
1. Use `rsync` to copy data from the old datasets to the new ones (assuming this is how your old dataset structure is named). `rsync` will create the new sub-directories when it completes the sync task. Run the following command in the TrueNAS shell as `root`:
    ```bash
    rsync -avhz --progress /mnt/tank/configs/immich/backups/ /mnt/tank/configs/immich1/data/backups/ && \
    rsync -avhz --progress /mnt/tank/configs/immich/library/ /mnt/tank/configs/immich1/data/library/ && \
    rsync -avhz --progress /mnt/tank/configs/immich/profile/ /mnt/tank/configs/immich1/data/profile/ && \
    rsync -avhz --progress /mnt/tank/configs/immich/thumbs/ /mnt/tank/configs/immich1/data/thumbs/ && \
    rsync -avhz --progress /mnt/tank/configs/immich/video/ /mnt/tank/configs/immich1/data/encoded-video/ && \
    rsync -avhz --progress /mnt/tank/configs/immich/uploads/ /mnt/tank/configs/immich1/data/upload/ && \
    rsync -avhz --progress /mnt/tank/configs/immich/db/ /mnt/tank/configs/immich1/db/
    ```
1. Edit Immich app
a. Scroll down to **Storage Configuration**. Older versions of the app had a **Use Old Storage Configuration (Deprecated)** checkbox; if you still see it, uncheck it (current versions of the app no longer have this option)
b. Set the **Data Storage** to the new dataset `/mnt/tank/configs/immich1/data`
c. Set the **Postgres Data Storage** to the new dataset `/mnt/tank/configs/immich1/db` and be sure to check the **Automatic Permissions** checkbox
d. Click the blue **Update** button
1. Once all running, you can remove the old dataset `immich`
::

# 5 · Picking the right CLIP model

[Immich's documentation](https://docs.immich.app/features/searching#clip-models) is very thorough regarding this so you should just read from there.
Many users don't even know that they can change the model and that it will impact their users significantly, especially if they are not English speakers.

Main things you want to pay attention to is if you need Multilingual model and model size so you are sure it will fit inside your GPU.
Immich team also provided a list of languages that are supported by the Multilingual models and how well they perform.

* `nllb` models expect the search query to be in the language specified in the user settings
* `xlm` and `siglip2` models understand search text regardless of the current language setting

# :logos:youtube-icon: 6 · Video
::block-youtube{url="https://youtu.be/Kxg0JpWTDNQ"}
::
