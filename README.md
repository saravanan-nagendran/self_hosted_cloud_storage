# Nextcloud on Windows with Docker and Tailscale

This repository runs Nextcloud and MariaDB in Docker Desktop on Windows. The recommended private access path is Tailscale Serve, which gives the iPhone a valid HTTPS certificate and keeps the Nextcloud HTTP port bound to localhost.

## Important Before Applying Changes

The installation is now running Nextcloud 35.0.4. The upgrade was performed one major version at a time, with verified backups before each major transition. The Compose file pins this version by default.

Do not run `docker compose down -v`, delete Docker volumes, remove `D:\Cloud`, or change the `nextcloud_html` volume name. The current installation directory is an anonymous Docker volume; Compose now references its existing ID explicitly. If you are moving this project to another machine, set `NEXTCLOUD_HTML_VOLUME` in `.env` to that machine's existing Nextcloud installation volume name instead of using this host's ID.

## Prerequisites

- Docker Desktop for Windows, using Linux containers
- Tailscale installed and signed into the same tailnet on the server and iPhone
- A Tailscale HTTPS certificate enabled for the tailnet
- `.env` containing `MYSQL_ROOT_PASSWORD`, `MYSQL_PASSWORD`, `NEXTCLOUD_ADMIN_PASSWORD`, and `TAILSCALE_HOSTNAME`

Set `TAILSCALE_HOSTNAME` to the server's exact MagicDNS name, for example `cloud-pc.tail6dff75.ts.net`. Keep `.env` private; it is ignored by Git.

## Apply the Configuration

1. Make a restorable backup of the Nextcloud database, `D:\Cloud`, and the Docker volume referenced by `NEXTCLOUD_HTML_VOLUME` (or its documented default). Keep the database and files from the same point in time. Do not proceed if you cannot restore all three.
2. From this directory, validate the Compose configuration:

   ```powershell
   docker compose config --quiet
   ```

3. Recreate the services with the updated configuration:

   ```powershell
   docker compose up -d
   docker compose ps
   ```

   Nextcloud is available on the host at `http://127.0.0.1:8080` only. MariaDB is not published to the host. Redis provides Nextcloud's file-locking cache.

4. Configure Tailscale Serve:

   ```powershell
   tailscale serve --bg 8080
   tailscale serve status
   ```

   Use `tailscale serve`, not `tailscale funnel`. Serve is tailnet-only and resumes after a reboot. Follow any prompt to enable HTTPS certificates in the tailnet admin settings.

5. Confirm the Nextcloud canonical URL and proxy settings. Replace the example hostname with the value in `.env`:

   ```powershell
   docker compose exec --user www-data nextcloud php occ config:system:set trusted_domains 0 --value=cloud-pc.tail6dff75.ts.net
   docker compose exec --user www-data nextcloud php occ config:system:delete trusted_domains 3
   docker compose exec --user www-data nextcloud php occ config:system:delete trusted_domains 2
   docker compose exec --user www-data nextcloud php occ config:system:delete trusted_domains 1
   docker compose exec --user www-data nextcloud php occ config:system:set trusted_proxies 0 --value=172.19.0.1
   docker compose exec --user www-data nextcloud php occ config:system:set overwritehost --value=cloud-pc.tail6dff75.ts.net
   docker compose exec --user www-data nextcloud php occ config:system:set overwriteprotocol --value=https
   docker compose exec --user www-data nextcloud php occ config:system:set overwrite.cli.url --value=https://cloud-pc.tail6dff75.ts.net
   docker compose exec --user www-data nextcloud php occ config:system:set memcache.locking --value='\OC\Memcache\Redis'
   docker compose exec --user www-data nextcloud php occ config:system:set redis host --value=redis
   docker compose exec --user www-data nextcloud php occ config:system:set redis port --type=integer --value=6379
   docker compose exec --user www-data nextcloud php occ config:system:get trusted_domains
   docker compose exec --user www-data nextcloud php occ config:system:get memcache.locking
   docker compose exec --user www-data nextcloud php occ status
   ```

   The trusted-domain cleanup matches the current list in this installation: `localhost`, the MagicDNS hostname, `localhost`, and the old Tailscale IP. If your list has changed, inspect it first and delete only unwanted entries, highest index first. The final list should contain the MagicDNS hostname only.

   The proxy address `172.19.0.1` matches the current Docker network gateway. If Docker recreates the network with another gateway, inspect it with `docker inspect --format '{{json .NetworkSettings.Networks}}' nextcloud` and update `trusted_proxies` to that gateway. Trust only the proxy address/network that actually reaches Nextcloud.

## Windows File Explorer

Open `D:\Cloud` in File Explorer. A user's files are stored under `D:\Cloud\<Nextcloud username>\files`. You can browse or copy files from there, but do not move, rename, delete, or add files directly in this data directory. Direct changes bypass Nextcloud's database, file locking, sharing, and version history. Upload or organize files through the Nextcloud web interface or app instead.

## iPhone 13 Setup

1. Install Tailscale and the Nextcloud app from the App Store. Sign into the same tailnet in Tailscale and connect the VPN.
2. In the Nextcloud app, use `https://cloud-pc.tail6dff75.ts.net` as the server address, then sign in with your Nextcloud account. Do not use the server's raw IP, `localhost`, or an `http://` address.
3. For photo uploads, configure Auto Upload in the Nextcloud app and allow Photos access. Keep iOS Background App Refresh enabled for Tailscale and Nextcloud. iOS controls when background transfers run, so large uploads may wait until the app is opened and the phone is on a reliable network; no server setup can guarantee uninterrupted background uploads while iOS suspends an app.
4. Keep Tailscale connected when using Nextcloud away from the server's local network. The `*.ts.net` HTTPS certificate is publicly trusted by iOS.

## Safe Upgrade Policy

The Compose default is pinned to `nextcloud:35.0.4-apache`. Do not change it to the floating `latest` tag. Before any future update, back up the database, `D:\Cloud`, and the `nextcloud_html` volume together. Apply patch updates within the current major first; for a new major, advance only one major at a time and verify `php occ status` reports `needsDbUpgrade: false` before proceeding. Keep a verified checkpoint before each major transition.

For a long-term, lower-maintenance deployment, migrate the installation to a Linux host or VM with Linux-native SSD-backed Docker storage, or plan a supported migration to Nextcloud All-in-One. Do not attempt that migration by replacing this Compose file or reusing its volumes without a tested backup and restore plan.

## Architecture

```mermaid
graph TD
    iPhone["iPhone 13<br/>(Tailscale + Nextcloud app)"]
    Serve["Tailscale Serve<br/>(tailnet HTTPS)"]
    Nextcloud["Nextcloud container<br/>(localhost:8080)"]
    MariaDB["MariaDB container<br/>(READ COMMITTED)"]
    Redis["Redis container<br/>(file locking)"]
    Data["Windows data directory<br/>(D:\\Cloud)"]
    Install["Persistent Docker volume<br/>(Nextcloud installation/config)"]

    iPhone <--> Serve
    Serve <--> Nextcloud
    Nextcloud <--> MariaDB
    Nextcloud <--> Redis
    Nextcloud <--> Data
    Nextcloud <--> Install
```

## Troubleshooting HTTP 400 or Duplicate Operations

The repository does not contain a copy script. A 400 response must be diagnosed from the request and server logs; it is not safe to treat every 400 as a proxy error or retry a file operation blindly.

When it happens, record the exact time, the client (web, iOS app, or desktop sync client), the request URL and method, and the complete response message. Then collect the matching logs:

```powershell
docker compose logs --since 15m nextcloud mariadb redis
docker compose exec --user www-data nextcloud php occ status
tailscale serve status
```

For the iOS app, also capture its sync/activity error details. Redact passwords, cookies, authorization headers, share tokens, and private filenames before sharing logs. If a copy appears twice, note whether both copies have separate Nextcloud file IDs and whether the operation was started from more than one device. Do not modify files directly inside `D:\Cloud`; Nextcloud needs to manage file changes and its database metadata together.

## Stopping Services

```powershell
docker compose stop
tailscale serve status
```

To disable the Tailscale Serve route, use the matching `tailscale serve ... off` command shown by `tailscale serve --help` for your installed Tailscale version. Keep Docker volumes and `D:\Cloud` intact.