# Muse 360 — Unraid Community Applications Templates

Official Unraid Community Applications (CA) template repository for **[Muse 360](https://muse360.tv)** (`ghcr.io/adamtaylor152/muse`).

> **Movies, TV, and Music. One living-room home.**
> One self-hosted TypeScript platform (Node + React 19 + PostgreSQL 17) unifying Movies, TV, lossless Music, plain-language Quality Targets, household requests, watch analytics, Smart Collections, and automated retention.

## Templates Included

| Template | Image | Description |
| :--- | :--- | :--- |
| [Muse360](templates/muse360.xml) | `ghcr.io/adamtaylor152/muse:latest` | Unified Movies, TV, and Music media manager, requests portal, analytics, and Smart Collections (`amd64` + `arm64`) |

## Prerequisites on Unraid

1. **PostgreSQL 17**: Install a PostgreSQL 17 container (such as `postgres:17-alpine` from Community Applications) and create a `muse` database and user. Pass the connection string via `DATABASE_URL` (e.g. `postgres://muse:muse@192.168.1.100:5432/muse`). Migrations run automatically on startup.
2. **Atomic Hardlinks (Recommended)**: Map a single unified root share (such as `/mnt/user/data` -> `/media`) that contains both your downloads and media folders, matching your download clients and Plex/Jellyfin/Emby mounts.
3. **Permissions**: The template includes `--user 99:100` (`nobody:users`) so config, cache, and imported media files have native Unraid share permissions out of the box.

## Installing on Unraid

### Via Community Applications (Recommended)
Search for **Muse360** in the Unraid **Apps** tab, configure `DATABASE_URL` and your `/media` path, and click **Apply**.

### Manual Template Install (Before CA Indexing)
In Unraid, navigate to **Docker → Template Repositories** (or download [`templates/muse360.xml`](https://raw.githubusercontent.com/adamtaylor152/unraid-templates/main/templates/muse360.xml) into `/boot/config/plugins/dockerMan/templates-user/my-Muse360.xml`) and add:

```text
https://github.com/adamtaylor152/unraid-templates
```

## Links & Support

- **Website:** https://muse360.tv
- **Application Source:** https://github.com/adamtaylor152/muse
- **Docker Registry (GHCR):** https://github.com/adamtaylor152/muse/pkgs/container/muse
- **Support & Issue Tracker:** https://github.com/adamtaylor152/muse/issues

## Licensing

- **This template repository (`unraid-templates`)** is licensed under the **[MIT License](LICENSE)** (OSI-approved).
- **Muse 360 (`adamtaylor152/muse`)** is licensed under the **[PolyForm Noncommercial License 1.0.0](https://github.com/adamtaylor152/muse/blob/main/LICENSE)** (free for personal and non-commercial self-hosting).
