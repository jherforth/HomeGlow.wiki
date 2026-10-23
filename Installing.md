# Installation Guide

HomeGlow is a **self-hosted**, open-source dashboard for touch-enabled displays: a family calendar, chores with rewards, photos, weather, and more, all without subscriptions.
It's optimized for Linux (Raspberry Pi, mini PCs, Proxmox VMs, etc.) and deploys easily with **Docker**.

**Demo**: https://demo.homeglow.dev
**Project site**: https://homeglow.dev
**Discord community**: https://discord.gg/wFJEna8AdC

Once it's running, read the **[How-To Guide](How-To-Guide)** to set it up and learn each feature.

## Prerequisites

### Hardware
- Any Linux-capable machine (Raspberry Pi 4/5 recommended, but also works well on Intel/AMD mini PCs, old laptops, or VMs)
- Touch display (optional but ideal; it works with a mouse and keyboard too)
- At least 2 GB RAM recommended for smooth performance

### Software
**Required**
- Docker
- Docker Compose (v2 or later)

**Optional (for full features)**
- An [OpenWeatherMap](https://openweathermap.org/) API key (the free tier works for the Weather widget), or a [Home Assistant](https://www.home-assistant.io/) connection for weather instead
- ICS calendar links, CalDAV server details, or a Google account (for the Calendar widget)
- A self-hosted [Immich](https://immich.app/) instance (for the Photos widget)

No internet is needed after the initial setup, except for weather updates and calendar sync.

## Quick Start (Recommended: Docker Compose)

1. **Create a project directory** (anywhere on your Linux machine):
   ```bash
   mkdir homeglow && cd homeglow
   ```

2. **Download the production compose file**:
   ```bash
   wget https://raw.githubusercontent.com/jherforth/HomeGlow/main/docker-compose.yml
   ```

3. **Create a basic `.env` file** (adjust the values as needed):
   ```bash
   cat <<EOF > .env
   FRONTEND_PORT=3000
   # Optional: leave TZ unset and HomeGlow follows the host's time zone.
   # TZ=America/New_York          # e.g. Europe/London, Australia/Sydney
   EOF
   ```

   You can add more variables later (see [Configuration](https://github.com/jherforth/HomeGlow/blob/main/docs/reference/configuration.md)).

4. **Start HomeGlow**:
   ```bash
   docker compose up -d
   ```

5. **Open it in your browser**:
   ```
   http://<your-server-ip>:3000
   ```
   For example: `http://192.168.1.100:3000` or `http://raspberrypi.local:3000`.

You should see the Home tab, which starts empty.

### The encryption key

You don't need to set one. HomeGlow creates an encryption key the first time it starts, and keeps it in `data/.encryption-key` inside the mounted data folder, so it survives restarts and upgrades. Keep a backup of the key, or of the whole backup file (see [Data & Backup](#data--backup)), because it's needed to read stored passwords and tokens.

## First-Time Setup

Open the Admin Panel from the **menu** in the dock at the bottom of the screen: tap the HomeGlow logo, then **Settings**.

1. **Set an admin PIN** under **Security → SET ADMIN PIN**. It's recommended, especially if the server is reachable from outside your home.
2. **Set the time zone** under **System → Language & Region**. It decides when each day starts for chores.
3. **Connect the services you use** under **System → Connections**:
   - **Weather**: paste an OpenWeatherMap API key, or connect Home Assistant.
   - **Google account**: for Google Calendar and Google Photos. See [Google Calendar Syncing](Google-Calendar-Syncing).
4. **Turn on widgets** under **Dashboard → Widgets**, and set the location and units in the Weather widget's settings.
5. **Add calendars** in the Calendar widget's settings (**Add Calendar**), and **photo sources** in the Photos widget's settings (**Add Source**).
6. **Add your family and their chores** under **Family**.

Everything saves as you go, and applies at once. The How-To Guide covers each of these steps in more detail.

## Updating HomeGlow

Pull the latest images and restart:

```bash
cd homeglow                # or wherever your docker-compose.yml lives
docker compose pull
docker compose up -d
```

## Advanced / Alternative Installation

### Proxmox VE (LXC)

On a Proxmox host, one command creates a Docker-enabled Debian container and installs HomeGlow in it:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/jherforth/HomeGlow/main/proxmox/install-homeglow.sh)"
```

See [`proxmox/README.md`](https://github.com/jherforth/HomeGlow/blob/main/proxmox/README.md) for details and updates.

### Development / Build from Source

Useful if you want to contribute, or test changes that aren't released yet.

```bash
git clone https://github.com/jherforth/HomeGlow.git
cd HomeGlow
docker compose -f docker-compose-dev.yml up --build
```

The development setup mounts the code, so changes reload as you make them. For running without Docker, see [Getting Started](https://github.com/jherforth/HomeGlow/blob/main/docs/guides/getting-started.md).

### Custom Port, HTTPS and Reverse Proxy

- Change `FRONTEND_PORT` in `.env` to use another port (the default is 3000), then restart.
- Put a reverse proxy in front for HTTPS, a custom domain, or access control. Nginx Proxy Manager, Traefik, Caddy and Cloudflare Tunnel all work.

HomeGlow has no built-in login beyond the optional admin PIN. Don't expose it to the internet without a reverse proxy and access control in front of it.

## Data & Backup

All persistent data lives in two folders, created automatically:

- `./homeglow/data/`: the SQLite database (family, chores, settings, calendars) and the encryption key
- `./homeglow/uploads/`: uploaded photos, sounds, themes, and custom widget files

HomeGlow can make a backup for you, with no command line needed. Go to **System → Connections → Backup & restore**, and choose **Download a backup**. Keep the file somewhere safe: it holds the key to every stored password and token. Restoring from a file is in the same place, and the How-To Guide explains it.

You can also copy the folders yourself:

```bash
tar -czf homeglow-backup-$(date +%Y%m%d).tar.gz homeglow/data homeglow/uploads
```

## Troubleshooting

Widgets not loading: check the browser console (F12), verify the API keys, and look at the container logs:

```bash
docker compose logs -f
```

- **The dashboard is blank**: no widget is placed on the tab yet. Turn one on under **Dashboard → Widgets**.
- **Weather blank**: confirm the OpenWeatherMap key under **System → Connections**, and that the location is set in the Weather widget.
- **Calendar not showing events**: test the ICS or CalDAV address directly in a browser.
- **Port conflict**: change `FRONTEND_PORT` and restart.
- **Admin Panel won't save**: check the container logs, and make sure the server can write to `./homeglow/data/`.

If problems persist, open a GitHub issue or ask in Discord.

## Security Notes

- Don't expose port 3000 directly to the internet. Use a reverse proxy with HTTPS.
- Set an admin PIN.
- Keep Docker images updated.

Enjoy your subscription-free smart home display!
