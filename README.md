# Ubuntu Home Server

## 1. Overview

Turn an existing Ubuntu laptop into a multipurpose home server without reinstalling the operating system. It will host websites and databases, share files, provide personal cloud storage and run applications in containers. You can manage it remotely from another computer, including outside your home using a private VPN.

## 2. Prerequisites

- Ubuntu Desktop (24.04 LTS recommended; commands below assume this release).
- At least 4 GB RAM for basic services; 8–16 GB recommended for all services.
- SSD with sufficient free space for files and databases.
- Internet connection, preferably Ethernet, and continuous power.
- Administrator (sudo) access and another device for testing.
- Back up important files before starting. Disable automatic suspend while plugged in under Settings → Power; keep ventilation clear.

Check your system:

```bash
lsb_release -ds
free -h
df -h /
hostname -I
```

## 3. Tools we will use

| Tool | What it does |
|---|---|
| Ubuntu | Operating system that runs all server services. |
| OpenSSH | Provides encrypted remote terminal access. |
| UFW | Controls incoming network connections to Ubuntu. |
| Tailscale | Connects your devices through a private encrypted network without public port forwarding. |
| Docker | Runs applications in isolated containers with their own dependencies. |
| Docker Compose | Defines and starts related containers together using a YAML file. |
| Portainer | Provides a browser interface for managing Docker containers. |
| Samba | Shares files with Windows, macOS and Linux over the local network. |
| Nginx | Serves websites and can forward web requests to other applications. |
| PostgreSQL | Stores structured data for applications and websites. |
| Nextcloud | Provides personal cloud storage, synchronisation and file sharing. |

## 4. How everything works together

![Remote-Access](images/mermaid-diagram1.png)

## 5. Set up Ubuntu and remote access

### Step 1 — Update Ubuntu

```bash
sudo apt update
sudo apt upgrade
sudo apt install openssh-server ufw curl samba -y
```

### Step 2 — OpenSSH and UFW

SSH allows you to run commands on the server from another computer. UFW blocks unsolicited incoming host connections.

```bash
sudo systemctl enable --now ssh
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw enable
whoami
hostname -I
```

From another computer on the same network, connect using your actual username and local IP:

```bash
ssh username@SERVERIP
```

The address is only an example. Verify the host fingerprint on first connection and enter your Ubuntu password. Reserve the laptop's local IP in your router if possible.

### Step 3 — Tailscale

Tailscale lets you reach your server securely even when away from home.

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
tailscale ip -4
```

Sign in using the displayed link. Install Tailscale on your other device and sign in to the same private network. You can now SSH to the Tailscale IP instead of the local IP. Do not forward SSH ports on your router.

## 6. Set up Docker and Portainer

### Step 4 — Docker and Docker Compose

```bash
sudo apt install docker.io docker-compose-v2 -y
sudo systemctl enable --now docker
sudo docker run --rm hello-world
sudo docker compose version
```

Docker runs the applications; Compose lets us start and manage them together. If the packages are unavailable, consult the official Docker installation guide for your Ubuntu version.

### Step 5 — Portainer

Portainer lets you inspect containers, logs and volumes in a browser. It has powerful administrator access, so keep it private.

```bash
sudo docker volume create portainer_data
sudo docker run -d --name portainer --restart=unless-stopped \
  -p 127.0.0.1:9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data portainer/portainer-ce:lts
```

Open `https://localhost:9443` on Ubuntu and create your administrator account promptly. A self-signed certificate warning is expected; verify you are connecting to your own server.

## 7. Set up web hosting, database and personal cloud

### Step 6 — Create the application stack

Nginx hosts a test website, PostgreSQL provides the database, and Nextcloud uses that database to provide cloud storage. Compose starts all three together. These are private starter services, not a public production deployment.

```bash
mkdir -p ~/homelab/website
cd ~/homelab
printf '<h1>My Ubuntu Home Server</h1>\n' > website/index.html
umask 077
printf 'DB_PASSWORD=%s\n' "$(openssl rand -hex 32)" > .env
nano compose.yaml
```

Paste the following into `compose.yaml` and save with Ctrl+O, Enter, Ctrl+X.

```yaml
services:
  nginx:
    image: nginx:stable-alpine
    restart: unless-stopped
    ports:
      - '127.0.0.1:8080:80'
    volumes:
      - ./website:/usr/share/nginx/html:ro

  postgres:
    image: postgres:16
    restart: unless-stopped
    environment:
      POSTGRES_DB: nextcloud
      POSTGRES_USER: nextcloud
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U nextcloud -d nextcloud']
      interval: 10s
      timeout: 5s
      retries: 10

  nextcloud:
    image: nextcloud:apache
    restart: unless-stopped
    depends_on:
      postgres:
        condition: service_healthy
    ports:
      - '127.0.0.1:8081:80'
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_DB: nextcloud
      POSTGRES_USER: nextcloud
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - nextcloud_data:/var/www/html

volumes:
  postgres_data:
  nextcloud_data:
```

Start the applications:

```bash
sudo docker compose up -d
sudo docker compose ps
```

On the Ubuntu laptop, open `http://localhost:8080` for your website and `http://localhost:8081` for Nextcloud. Create a Nextcloud administrator account and finish setup. If prompted for database settings, select PostgreSQL and use host `postgres`, database/user `nextcloud`, and the password in `.env`. Nextcloud's bundled Apache serves only Nextcloud; Nginx serves your own website. PostgreSQL is not published to the network. Create separate database users and databases for future projects.

The named volumes preserve data when containers are recreated. Do not run `docker compose down -v` unless you intend to delete the stored data.

## 8. Set up Samba file sharing

### Step 7 — Create a shared folder

Samba provides direct network file access without using a web browser.

```bash
mkdir -p ~/shared
sudo smbpasswd -a "$USER"
sudo nano /etc/samba/smb.conf
```

Add this at the bottom, replacing `YOUR_USERNAME` with the result of `whoami`:

```ini
[Shared]
   path = /home/YOUR_USERNAME/shared
   browseable = yes
   read only = no
   guest ok = no
   valid users = YOUR_USERNAME
```

```bash
sudo testparm
sudo systemctl enable --now smbd
sudo systemctl restart smbd
```

Allow Samba only from your actual trusted home subnet (example below; check `ip -4 route`):

```bash
sudo ufw allow from 192.168.1.0/24 to any port 445 proto tcp
```

Connect from macOS Finder → Go → Connect to Server using `smb://SERVER_IP/Shared`, or from Windows File Explorer using `\\SERVER_IP\Shared`. Sign in with the Samba username and password. Do not expose Samba to the public internet.

## 9. Access your applications from another computer

Use an SSH tunnel over your home network or Tailscale. The web services are deliberately bound to localhost, and Docker published ports should not be assumed to obey UFW rules.

```bash
ssh -N -L 8080:127.0.0.1:8080 \
       -L 8081:127.0.0.1:8081 \
       -L 9443:127.0.0.1:9443 USERNAME@SERVER_IP
```

Keep this terminal open while using your browser:

![Remote-Access](images/mermaid-diagram.png)

## 10. Basic maintenance

- Keep Ubuntu and container images updated; review release notes before major upgrades.
- Back up shared files, the Compose file, `.env`, Nextcloud data/configuration and PostgreSQL database to a separate drive. Protect backups containing passwords.
- Use SSH keys and strong unique passwords. Do not publicly expose database or administration ports.
- Check running containers with `sudo docker ps` and free space with `df -h`.

## Server Architecture

![Server Architecture](images/architecture.png)

## Docker Architecture

![Docker Architecture](images/containers.png)

## Remote Access

![Remote Access](images/remote-access.png)

Official references: [Ubuntu Server](https://documentation.ubuntu.com/server/), [Docker](https://docs.docker.com/engine/install/ubuntu/), [Tailscale](https://tailscale.com/kb/1031/install-linux), [Nextcloud](https://github.com/nextcloud/docker), [Portainer](https://docs.portainer.io/).

**Note:** This is a private home lab configuration. Commands assume Ubuntu 24.04 LTS and have not been run on your laptop. Public hosting, HTTPS for public services and a tested backup/restore plan would require additional configuration.
