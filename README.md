# Homelab

Docker Compose stacks, one folder each. Manage them with `homelab` (run `homelab help` for usage).

| Stack | Apps | Ports |
|---|---|---|
| `core/` | Caddy (HTTPS for Actual Budget), cloudflared (tunnel), Portainer | 443, 9444 |
| `media/` | Gluetun (VPN), Prowlarr, Radarr, Sonarr, qBittorrent, FlareSolverr | 9696, 7878, 8989, 8090, 8191, 6881 |
| `immich/` | Immich server, machine learning, Postgres, Valkey | 2283 |
| `apps/` | Actual Budget | 5006 |

Everything in `media/` runs inside Gluetun's network, so all its ports are published by the `gluetun` service.
Caddy reaches Actual Budget over the shared `homelab_network` network.

## Configuration files

| File | Holds |
|---|---|
| `common.env` | `PUID`, `PGID`, `TZ`, `CONFIG_DIR`, shared by every stack |
| `core/.env` | Cloudflare tunnel ID and routes, Caddy domains, Cloudflare API token |
| `media/.env` | WireGuard key, `MEDIA_DIR` |
| `immich/.env` | Immich paths, version and database settings (loaded into the Immich containers) |

Each has a `.example` next to it. The real files are git-ignored. Containers only receive the variables their compose file passes them, except Immich, which loads `immich/.env` as upstream does.

## Setup

1. Install [Docker](https://www.docker.com/).
2. Copy each `.example` env file to its real name and fill it in. Use absolute paths for `CONFIG_DIR`, `MEDIA_DIR` and the Immich paths.
3. Run `homelab init` to create the config and media folders and the `homelab_network` network.
4. Copy your Cloudflare tunnel credentials to `$CONFIG_DIR/cloudflared/<TUNNEL_ID>.json`.
5. Start everything: `homelab all up -d`

## Day-to-day

```
homelab all up -d                      # start / apply changes to everything
homelab media up -d                    # one stack
homelab immich pull && homelab immich up -d   # update (read Immich release notes first)
homelab media logs -f gluetun
homelab all ps
homelab all config -q                  # validate every stack
homelab all down                       # stop everything
```

`homelab <stack> <args>` runs `docker compose <args>` for that stack with the right env files, so any compose command works.

To upgrade an app, change its pinned image tag in the stack's `compose.yml` (or `IMMICH_VERSION` in `immich/.env`), then `homelab <stack> up -d`.

## Configure the media apps

**Folder Permissions**  
Ensure the media folders have the right permissions:  
    `sudo chown -R your-docker-user-here:your-docker-group-here "$MEDIA_DIR"`  
    `sudo chmod -R a=,a+rX,u+w,g+w "$MEDIA_DIR"`

**Jellyfin**
1. Set up libraries
    - Radarr: /data/media/movies 
    - Sonarr: /data/media/tv

**Prowlarr**
1. Add Flaresolverr (Settings > Indexers)
2. Add applications (Radarr, Sonarr - get API keys from each - Settings > General). 
3. Add indexers (use flaresolverr tag when needed, set see).

**Radarr / Sonarr**  
1. Verify hardlinks are set up and set root folder
    - Radarr: /data/media/movies
    - Sonarr: /data/media/tv
2. Set up Qbittorrent (Download Clients).
3. Verify indexer settings imported from Prowlarr (including Seed Time) and set Maximum File Size in global indexer settings to reduce storage use.

**qBittorrent**
1. Set network interface to tun0
2. Set default save path (/data/torrents).
3. Check "Category paths in Manual mode"
4. Right-click Radarr / Sonarr categories in sidebar, set category paths 
    - Radarr: /data/torrents/movies
    - Sonarr: /data/torrents/tv

*During configuration, keep every hostname reference as "localhost".

## Legacy setup (being retired)

`homelab.yml` with the root `.env`, `init.sh`, `cloudflared_config.yml` and `caddy/` is the old single-file setup and is still what is running. Remove those files once every stack has moved over.

Migrating one stack: container names are the same in both setups, so remove the old containers first. Data stays where it is (`CONFIG_DIR`, `MEDIA_DIR` and the Immich paths are unchanged).

```
docker compose -f homelab.yml rm -sf gluetun prowlarr radarr sonarr qbittorrent flaresolverr
homelab media up -d
```

Old service names per stack:

- core: `caddy cloudflared portainer`
- media: `gluetun prowlarr radarr sonarr qbittorrent flaresolverr`
- immich: `immich-server immich-machine-learning redis database`
- apps: `actual-budget`

After the last stack, `docker network rm docker-homelab_homelab docker-homelab_default`.
