# Self-Hosted Nextcloud with Caddy and Tailscale (Windows Host)

This guide explains how to run Nextcloud using Docker Compose, and set up Caddy and Tailscale manually on your Windows host. Caddy will run as a Windows service using NSSM, and will use your custom `Caddyfile`.

---

## Prerequisites
- [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/)
- [Tailscale](https://tailscale.com/download)
- [Caddy (Windows executable)](https://caddyserver.com/download)
- [NSSM (Non-Sucking Service Manager)](https://nssm.cc/download)

---

## 1. Clone or Download This Repository
Place all files (including `docker-compose.yml` and your `Caddyfile`) in a folder, e.g. `D:\Projects\self_hosted_storage`.

---

## 2. Prepare Nextcloud Data Directory
- Create a folder for Nextcloud data, e.g. `D:\Cloud`.
- Make sure Docker Desktop has access to this folder.

---

## 3. Start Nextcloud and Database with Docker Compose
Open PowerShell in your project directory and run:
```powershell
docker compose up -d --build
```
This will start the Nextcloud and MariaDB containers.

---

## 4. Install and Configure Tailscale (on Windows Host)
1. Download and install Tailscale from [tailscale.com/download](https://tailscale.com/download).
2. Log in and connect your machine to your Tailscale network:
   ```powershell
   tailscale up
   ```
3. (Optional) Enable MagicDNS in the Tailscale admin console for easy access.

---

## 5. Install Caddy (on Windows Host)
1. Download `caddy.exe` from [caddyserver.com/download](https://caddyserver.com/download).
2. Place `caddy.exe` and your `Caddyfile` in a folder, e.g. `D:\caddy`.

---

## 6. Install NSSM and Set Up Caddy as a Service
1. Download and extract NSSM from [nssm.cc/download](https://nssm.cc/download).
2. Open PowerShell as Administrator and run:
   ```powershell
   nssm install Caddy
   ```
3. In the NSSM GUI:
   - **Path:** `D:\caddy\caddy.exe`
   - **Startup directory:** `D:\caddy`
   - **Arguments:** `run --config Caddyfile`
4. Click 'Install service'.
5. Start the service:
   ```powershell
   nssm start Caddy
   ```

---

## 7. Caddyfile Example

Use the `Caddyfile` provided in this repository. Do not copy-paste; always refer to the `Caddyfile` in the repo for the latest configuration. Example usage with NSSM:

- **Arguments:** `run --config Caddyfile`
- **Startup directory:** The folder containing your `Caddyfile` (e.g., `D:\Projects\self_hosted_storage`)

---

## 8. Access Nextcloud
- From any Tailscale-connected device, visit `<magic_dns>` or `<tailscale_pc_ip>` (replace with your actual MagicDNS name and Tailscale IP).
- You may need to trust the Caddy internal CA certificate on your client device for HTTPS to work without warnings.

---

## 9. Architecture Diagram

```mermaid
graph TD
    User["User Device<br/>(Tailscale)"]
    Tailscale["Tailscale Network"]
    Caddy["Caddy<br/>(Windows Host, Service)"]
    Nextcloud["Nextcloud<br/>(Docker Container)"]
    MariaDB["MariaDB<br/>(Docker Container)"]
    Data["Local Data Folder<br/>(D:\\Cloud)"]

    User <--> Tailscale
    Tailscale <--> Caddy
    Caddy <--> Nextcloud
    Nextcloud <--> MariaDB
    Nextcloud <--> Data
```

---

## 10. Why is this setup secure for personal use?

- **Private Networking:** All access is via Tailscale, a secure mesh VPN. Only your authenticated devices can connect.
- **No Public Exposure:** Nextcloud and Caddy are not exposed to the public internet—only to your Tailscale network.
- **End-to-End Encryption:** Tailscale encrypts all traffic between your devices and the server.
- **Internal TLS:** Caddy uses internal TLS certificates for encrypted HTTPS, even within your private network.
- **Data Stays Local:** All your files are stored on your own hardware, not in the cloud.
- **Separation of Concerns:** Database and app are isolated in containers, and Caddy runs as a Windows service for reliability.

This architecture is ideal for personal or family use, providing strong security and privacy without the complexity of public server hardening.

---

## Troubleshooting
- If Nextcloud is stuck on initializing, check Docker Desktop file sharing and permissions for your data folder.
- If Caddy fails to start, check the Windows Event Viewer or run `caddy.exe run --config Caddyfile` in a terminal for logs.
- If you get a 502 error, ensure Nextcloud is running and accessible at `localhost:80` on the host.

---

## Stopping Services
To stop everything:
```powershell
docker compose down
nssm stop Caddy
```

---

## Uninstalling
To remove the Caddy service:
```powershell
nssm remove Caddy confirm
```
