# Ubuntu Laptop Home Server

*A practical, private-first home lab for web hosting, development, databases, personal cloud, network files and media.*

## Contents

1. [Architecture and tools](#1-architecture-and-tools)
2. [Prepare Ubuntu](#2-prepare-ubuntu)
3. [SSH and security](#3-ssh-and-security)
4. [Tailscale remote access](#4-tailscale-remote-access)
5. [Docker and Compose](#5-docker-and-compose)
6. [Portainer](#6-portainer)
7. [Web hosting with Nginx](#7-web-hosting-with-nginx)
8. [PostgreSQL and pgAdmin](#8-postgresql-and-pgadmin)
9. [Nextcloud](#9-nextcloud)
10. [Samba](#10-samba)
11. [Jellyfin](#11-jellyfin)
12. [Remote development](#12-remote-development)
13. [Monitoring](#13-monitoring)
14. [Backups and maintenance](#14-backups-and-maintenance)
15. [Troubleshooting and references](#15-troubleshooting-and-references)

## 1. Architecture and tools

![Home lab architecture](images/architecture.png)

You can keep Ubuntu Desktop and your existing files. The laptop becomes the host, Docker runs applications, and SSH/Tailscale provide private access. Start with 8 GB RAM if possible; 16 GB or more is preferable for the full stack. Storage capacity depends on your files and media. Use Ethernet where practical and keep the laptop ventilated.

| Tool | What it does |
|---|---|
| Ubuntu | Operating system that manages hardware, users, files and networking. Desktop and server workloads can coexist. |
| OpenSSH | Encrypted remote terminal and file transfer. Also forwards application ports securely to another computer. |
| UFW | Host firewall controlling incoming connections. Docker published ports require additional care because they can bypass UFW. |
| Tailscale | Creates an encrypted private network between your authorised devices. Usually needs no router port forwarding. |
| Docker | Packages applications and their dependencies into containers. Containers share the host kernel and are lighter than full virtual machines. |
| Docker Compose | Describes services, networks and persistent volumes in YAML. Allows reproducible deployment with a single command. |
| Portainer | Browser interface for Docker management. Its access to the Docker socket is highly privileged. |
| Nginx | Serves static websites and can act as a reverse proxy forwarding requests to other applications. |
| PostgreSQL | Relational database for application data, SQL queries and transactions. |
| pgAdmin | Browser-based administration interface for PostgreSQL. |
| Nextcloud | Personal cloud for files, sync and sharing. Uses a database to track application data and metadata. |
| Redis | Fast in-memory data store used by Nextcloud for caching and file locking. |
| Samba | SMB network file sharing for Linux, Windows and macOS. |
| Jellyfin | Streams your own media library to compatible devices. Transcoding can be CPU-intensive. |
| VS Code Remote SSH | Opens folders on the server from another computer and runs development tools remotely. |
| Uptime Kuma | Checks service availability and can send alerts. It is not an external outage monitor when hosted on the same laptop. |

**Deployment checklist**

- [ ] Check hardware, update Ubuntu and prevent sleep
- [ ] Configure and test SSH locally
- [ ] Enable Tailscale and test remote SSH
- [ ] Install Docker and Compose
- [ ] Deploy Portainer and a test website
- [ ] Add database, cloud, file and media services one at a time
- [ ] Configure monitoring and backups

**Conventions:** Commands run on the Ubuntu server unless marked client. Replace `USER`, `SERVER_IP`, `TAILSCALE_IP` and `LAN_CIDR` with your own values. Never paste placeholder passwords unchanged. The example configuration is intended for private use, not production/public hosting. Your Ubuntu version and hardware have not yet been confirmed. Examples assume a supported Ubuntu release, preferably 24.04 LTS or newer, and Docker Compose v2. Do not reinstall an already working service.

## 2. Prepare Ubuntu

Check the machine:

```bash
lsb_release -ds
lscpu | grep -E 'Model name|^CPU\(s\):'
free -h
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT
df -h /
hostname -I
whoami
```

Update and install basic tools:

```bash
sudo apt update
sudo apt upgrade
sudo apt install openssh-server curl wget git ufw htop openssl
mkdir -p ~/homelab
chmod 700 ~/homelab
```

In **Settings → Power**, disable automatic suspend while plugged in. If you close the lid, test that the machine stays awake; desktop power settings may override system defaults. Keep ventilation unobstructed and use a manufacturer-supported battery charge limit if available. Reserve the laptop's LAN IP using your router's DHCP reservation feature. Do not enable public port forwarding.

## 3. SSH and security

```bash
sudo systemctl enable --now ssh
systemctl status ssh --no-pager
whoami
hostname -I
ip -4 route
```

`whoami` prints your username; `hostname -I` prints local addresses. For example, if your username is `sadid` and your LAN IP is `192.168.1.105`, use the following **on the client**:

```bash
ssh sadid@192.168.1.105
```

To verify the initial SSH fingerprint, run this on the server and compare with the client prompt:

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Enter the Ubuntu login password (typing is invisible). Exit the remote session with `exit`.

Set firewall rules from the server's local console. Replace the sample subnet below with the actual LAN subnet shown by `ip -4 route`.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
sudo ufw enable
sudo ufw status numbered
```

If an unrestricted OpenSSH rule already exists, remove it only after confirming the narrower rule works, using `sudo ufw delete NUMBER` with the correct rule number.

**SSH keys (client):**

```bash
ssh-keygen -t ed25519
ssh-copy-id USER@SERVER_IP
ssh USER@SERVER_IP
```

If `ssh-copy-id` is unavailable on your client, copy the public key into `~/.ssh/authorized_keys` on the server instead. Never copy the private key. Once key authentication works in a separate terminal, create `/etc/ssh/sshd_config.d/00-homelab.conf` with:

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
```

Validate and reload from the local console:

```bash
sudo sshd -t && sudo systemctl reload ssh
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|kbdinteractiveauthentication'
```

Test another session before closing your existing one. Keep a local recovery path.

## 4. Tailscale remote access

Read the [official Linux setup](https://tailscale.com/docs/install/linux) first. Download and inspect the installation script before executing it, or use the documented package-manager method.

```bash
curl -fsSL https://tailscale.com/install.sh -o /tmp/tailscale-install.sh
less /tmp/tailscale-install.sh
sh /tmp/tailscale-install.sh
sudo tailscale up
sudo ufw allow in on tailscale0 to any port 22 proto tcp
tailscale ip -4
tailscale status
```

Install Tailscale on the client from <https://tailscale.com/download> and join the same private network. Use MFA on your account and restrict access in the Tailscale administration console if you share the network.

**Client:** `ssh USER@TAILSCALE_IP` — this uses normal OpenSSH over Tailscale, not the separate Tailscale SSH feature. Test using mobile hotspot or another network.

![SSH port forwarding](images/remote-access.png)

For the applications below, published ports are bound to server loopback (`127.0.0.1`). Access them on another computer by creating an SSH tunnel. Example on the client:

```bash
ssh -N -L 8081:127.0.0.1:8081 USER@TAILSCALE_IP
```

Keep that terminal open, then visit `http://localhost:8081` on the client. Press Ctrl+C to close the tunnel. Repeat with other port numbers as needed. Use a different local port if the client already uses that port. This approach avoids direct exposure of administration interfaces and databases.

## 5. Docker and Compose

![Docker components and persistent storage](images/containers.png)

For Ubuntu 24.04 LTS, the distribution packages are a simple starting point:

```bash
sudo apt install docker.io docker-compose-v2
sudo systemctl enable --now docker
sudo docker run --rm hello-world
sudo docker compose version
```

If packages are unavailable or Docker is already installed through another source, use the [official Docker installation instructions](https://docs.docker.com/engine/install/ubuntu/). Do not mix Docker CE and distribution packages without following migration instructions. Keep `sudo` for Docker commands: membership in the docker group effectively grants root-level access.

Each application below has its own folder. Create the specified `compose.yaml` file using `nano compose.yaml`, paste its contents, save with Ctrl+O, Enter, and exit with Ctrl+X. Run Compose commands from that folder.

Useful commands:

```bash
sudo docker ps
sudo docker compose config --quiet
sudo docker compose up -d
sudo docker compose logs --tail=100
sudo docker compose stop
sudo docker compose start
sudo docker stats
```

Avoid `docker compose down -v` unless deliberately deleting stored data. Docker-published ports may bypass UFW; the loopback bindings in this guide reduce that exposure. Use a patched Docker version (older than 28.0.0 has a known localhost publishing limitation on the same L2 network; see Docker networking documentation).

## 6. Portainer

```bash
mkdir -p ~/homelab/portainer && cd ~/homelab/portainer
nano compose.yaml
```

```yaml
services:
  portainer:
    image: portainer/portainer-ce:lts
    restart: unless-stopped
    ports:
      - '127.0.0.1:9443:9443'
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data
volumes:
  portainer_data:
```

```bash
sudo docker compose up -d
```

Open `https://localhost:9443` on the server, or tunnel port 9443 from the client. Verify the expected self-signed certificate rather than blindly accepting unexpected certificate warnings. Create a strong admin password and select the local Docker environment. Do not expose this interface publicly.

## 7. Web hosting with Nginx

```bash
mkdir -p ~/homelab/web/site && cd ~/homelab/web
printf '<h1>My Ubuntu home server is working!</h1>\n' > site/index.html
nano compose.yaml
```

```yaml
services:
  nginx:
    image: nginx:stable-alpine
    restart: unless-stopped
    ports:
      - '127.0.0.1:8081:80'
    volumes:
      - ./site:/usr/share/nginx/html:ro
```

```bash
sudo docker compose up -d
curl http://localhost:8081
```

Open `http://localhost:8081`. For React/Vue, build the project (`npm ci && npm run build` when applicable) and copy its output into `site/`. SPA routing may require an Nginx `try_files` fallback. Node/Express APIs run in a separate container; Nginx can proxy to that service over a shared Docker network. The exact proxy configuration depends on your application. A public domain, TLS certificate and public ingress are intentionally outside this private-first setup.

## 8. PostgreSQL and pgAdmin

```bash
mkdir -p ~/homelab/database && cd ~/homelab/database
umask 077
printf 'DB_PASSWORD=%s\nPGADMIN_PASSWORD=%s\n' "$(openssl rand -hex 24)" "$(openssl rand -hex 24)" > .env
nano compose.yaml
```

Do not rerun the password generation command after creating the database; it would overwrite the saved credentials.

```yaml
services:
  db:
    image: postgres:17
    restart: unless-stopped
    environment:
      POSTGRES_USER: appuser
      POSTGRES_DB: appdb
      POSTGRES_PASSWORD: ${DB_PASSWORD:?set DB_PASSWORD}
    volumes:
      - db_data:/var/lib/postgresql/data
    ports:
      - '127.0.0.1:5432:5432'
  pgadmin:
    image: dpage/pgadmin4:latest
    restart: unless-stopped
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@example.com
      PGADMIN_DEFAULT_PASSWORD: ${PGADMIN_PASSWORD:?set PGADMIN_PASSWORD}
    ports:
      - '127.0.0.1:5050:80'
    volumes:
      - pgadmin_data:/var/lib/pgadmin
volumes:
  db_data:
  pgadmin_data:
```

```bash
sudo docker compose up -d
sudo docker compose exec db pg_isready -U appuser -d appdb
```

Open `http://localhost:5050` via tunnel, sign in with the example email and generated password (`cat .env` privately), then register a server using host `db`, port `5432`, username `appuser`, and `DB_PASSWORD`. Use `appdb` as database. The initial PostgreSQL user is privileged; create a less-privileged role for real applications. Local host applications can connect to `127.0.0.1:5432`; a separate container needs a shared Docker network or an appropriately configured connection. Do not publish the database publicly.

## 9. Nextcloud

Use a dedicated database and Redis, separate from your development database. Check the supported PostgreSQL version in the [Nextcloud system requirements](https://docs.nextcloud.com/server/latest/admin_manual/installation/system_requirements.html) before deployment.

```bash
mkdir -p ~/homelab/nextcloud && cd ~/homelab/nextcloud
umask 077
printf 'NC_DB_PASSWORD=%s\n' "$(openssl rand -hex 24)" > .env
nano compose.yaml
```

```yaml
services:
  db:
    image: postgres:17
    restart: unless-stopped
    environment:
      POSTGRES_DB: nextcloud
      POSTGRES_USER: nextcloud
      POSTGRES_PASSWORD: ${NC_DB_PASSWORD:?set NC_DB_PASSWORD}
    volumes:
      - nc_db:/var/lib/postgresql/data
  redis:
    image: redis:7-alpine
    restart: unless-stopped
  app:
    image: nextcloud:apache
    restart: unless-stopped
    depends_on:
      - db
      - redis
    environment:
      POSTGRES_HOST: db
      POSTGRES_DB: nextcloud
      POSTGRES_USER: nextcloud
      POSTGRES_PASSWORD: ${NC_DB_PASSWORD:?set NC_DB_PASSWORD}
      REDIS_HOST: redis
    ports:
      - '127.0.0.1:8080:80'
    volumes:
      - nc_html:/var/www/html
volumes:
  nc_db:
  nc_html:
```

```bash
sudo docker compose up -d
```

Open `http://localhost:8080` through the SSH tunnel and create your Nextcloud admin account. If prompted for database details select PostgreSQL, use `db` as host, `nextcloud` as database and user, and the generated password. Use the same hostname consistently; configure trusted domains if needed using Nextcloud's administration guidance. For normal multi-device sync, mobile clients and HTTPS, configure a private HTTPS reverse proxy or Tailscale Serve following the official documentation; the initial tunnel setup is a private browser-based test. Nextcloud also needs scheduled background jobs: configure cron on the host with `crontab -e` under root (`sudo crontab -e`) and add:

```cron
*/5 * * * * docker compose -f /home/USER/homelab/nextcloud/compose.yaml exec -T -u www-data app php cron.php
```

Replace `USER` with your actual home-directory name; adjust the path if different. Select Cron under Nextcloud administration settings. Before updating Nextcloud, back up and follow supported sequential major-version upgrades. Record the working image version and pin it rather than relying indefinitely on a moving tag.

## 10. Samba

Samba is useful for direct LAN access to a shared folder. Do not share Nextcloud's internal data directory: bypassing Nextcloud can cause file-index inconsistency.

```bash
sudo apt install samba
mkdir -p ~/Shared
sudo smbpasswd -a "$USER"
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.backup
sudo nano /etc/samba/smb.conf
```

Append, replacing `USER` with your Linux username:

```ini
[Shared]
   path = /home/USER/Shared
   browseable = yes
   read only = no
   guest ok = no
   valid users = USER
```

```bash
testparm
sudo systemctl enable --now smbd
sudo systemctl restart smbd
sudo ufw allow from 192.168.1.0/24 to any app Samba
```

Replace the sample subnet with your actual LAN. On macOS Finder use Go → Connect to Server → `smb://SERVER_IP/Shared`. On Windows File Explorer use `\\SERVER_IP\Shared`. Sign in with the Samba credentials. Never forward SMB ports through your router.

## 11. Jellyfin

```bash
mkdir -p ~/homelab/jellyfin/media && cd ~/homelab/jellyfin
nano compose.yaml
```

```yaml
services:
  jellyfin:
    image: jellyfin/jellyfin:latest
    restart: unless-stopped
    ports:
      - '127.0.0.1:8096:8096'
    volumes:
      - config:/config
      - cache:/cache
      - ./media:/media:ro
volumes:
  config:
  cache:
```

```bash
sudo docker compose up -d
```

Add media you own to `~/homelab/jellyfin/media`. Open `http://localhost:8096` via tunnel, create an account and add `/media` as the library path. Direct play is preferable on older hardware. Hardware acceleration depends on your GPU and is not configured here. TV/mobile app access requires a suitable private network endpoint; the SSH tunnel is the initial computer-based setup.

## 12. Remote development

Install VS Code and the **Remote - SSH** extension on your client. Use the command palette (`Ctrl+Shift+P` or `Cmd+Shift+P`) → Remote-SSH: Connect to Host → `USER@TAILSCALE_IP`. Open a server folder.

Install development tools on the server as required:

```bash
sudo apt install build-essential python3 python3-venv git
mkdir -p ~/projects
```

For Node.js, choose a supported LTS release using the official Node.js installation guidance. Keep secrets in environment files and never commit them. Use VS Code's port forwarding to test development servers without publicly exposing them. You can compile C++, execute Python, run Node.js APIs and connect to PostgreSQL from the server.

## 13. Monitoring

```bash
mkdir -p ~/homelab/monitoring && cd ~/homelab/monitoring
nano compose.yaml
```

```yaml
services:
  uptime-kuma:
    image: louislam/uptime-kuma:2
    restart: unless-stopped
    network_mode: host
    environment:
      UPTIME_KUMA_HOST: 127.0.0.1
      UPTIME_KUMA_PORT: 3001
    volumes:
      - kuma_data:/app/data
volumes:
  kuma_data:
```

```bash
sudo docker compose up -d
sudo ss -ltnp | grep 3001
```

Confirm the service listens only on `127.0.0.1:3001`; if it listens on all interfaces, stop it and review the image's binding configuration. Open `http://localhost:3001` through an SSH tunnel. Add HTTP monitors for `http://127.0.0.1:8081`, `http://127.0.0.1:8080` and `http://127.0.0.1:8096` as deployed. Host networking is used here so the monitor can reach the host loopback services. An external monitor is needed for total laptop/network outages.

## 14. Backups and maintenance

| Service | Server endpoint | Access |
|---|---|---|
| SSH | TCP 22 | LAN / Tailscale |
| Portainer | HTTPS 9443 | SSH tunnel |
| Nginx | HTTP 8081 | SSH tunnel |
| PostgreSQL | TCP 5432 | Local / SSH tunnel |
| pgAdmin | HTTP 5050 | SSH tunnel |
| Nextcloud | HTTP 8080 | SSH tunnel |
| Samba | SMB 445 (and Samba profile ports) | Trusted LAN |
| Jellyfin | HTTP 8096 | SSH tunnel |
| Uptime Kuma | HTTP 3001 | SSH tunnel |

### Backups

Keep an external disk or separate backup destination. Syncing files is not a substitute for backups. Copy Compose files, `.env` files (encrypted or protected), media, shared folders and application volumes. Database files should not be copied while PostgreSQL is running; use logical dumps or documented consistent snapshots.

Example development database dump:

```bash
cd ~/homelab/database
umask 077
sudo docker compose exec -T db pg_dump -U appuser -d appdb -Fc > "appdb-$(date +%F).dump"
```

For Nextcloud, enable maintenance mode, stop the web application after ensuring active tasks finish, dump its database, and back up the `nc_html` volume consistently; consult the official backup guide. Copy the backup off the laptop, disable maintenance mode after restarting, and test restoration. Back up other named volumes with their services stopped or using application-specific export procedures. Compose files alone do not back up Docker volumes.

### Regular maintenance

- Weekly: check `df -h`, `free -h`, `sudo docker stats`, `sudo docker ps` and logs.
- Apply Ubuntu security updates and reboot when needed.
- Before updating a container, back up data, review release notes, record the working tag, and run `sudo docker compose pull` then `sudo docker compose up -d` in that service's folder. Avoid blindly updating major database or Nextcloud versions.
- Review Tailscale devices, SSH keys and firewall rules. Protect `.env` files (`chmod 600 .env`).
- Verify backups through a test restore. Keep at least one off-device copy.

## 15. Troubleshooting and references

| Symptom | What to check |
|---|---|
| SSH connection refused | `systemctl status ssh`, IP address and firewall rules |
| SSH timeout | Same LAN, Tailscale status, router isolation, laptop sleep |
| Container won't start | `sudo docker compose logs --tail=100` and `sudo docker compose config --quiet` |
| Browser cannot connect | Correct tunnel, port and protocol; `sudo ss -ltnp` |
| Port already in use | Change host-side port and matching tunnel; do not change container port unnecessarily |
| Low memory | `free -h`, `sudo docker stats`; stop unneeded services |
| Storage full | `df -h`, `sudo docker system df`; do not delete volumes indiscriminately |

### Official documentation

- [Ubuntu server documentation](https://ubuntu.com/server/docs/)
- [Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Docker Compose](https://docs.docker.com/compose/)
- [Docker port publishing](https://docs.docker.com/engine/network/port-publishing/)
- [Portainer](https://docs.portainer.io/start/install-ce/server/docker/linux)
- [Tailscale Linux](https://tailscale.com/docs/install/linux)
- [Nginx](https://nginx.org/en/docs/)
- [PostgreSQL](https://www.postgresql.org/docs/)
- [pgAdmin container deployment](https://www.pgadmin.org/docs/pgadmin4/latest/container_deployment.html)
- [Nextcloud Docker](https://github.com/nextcloud/docker)
- [Nextcloud backup](https://docs.nextcloud.com/server/latest/admin_manual/maintenance/backup.html)
- [Samba](https://ubuntu.com/server/docs/samba/)
- [Jellyfin containers](https://jellyfin.org/docs/general/installation/container/)
- [VS Code Remote SSH](https://code.visualstudio.com/docs/remote/ssh)
- [Uptime Kuma](https://github.com/louislam/uptime-kuma)

**Scope:** This is a starter home lab, not a production deployment. The commands and diagrams were prepared for your requested architecture, but have not been executed on your laptop. Some application image tags move over time; verify compatibility and pin tested versions for long-term use. Begin with SSH, Tailscale and Docker, and add the remaining services gradually.
