# 📥 Download Clients

Download clients handle the actual downloading of content found by your \*arr apps.

---

## Overview

| App             | Type                | Port | Protocol |
| --------------- | ------------------- | ---- | -------- |
| **qBittorrent** | BitTorrent          | 8080 | Torrent  |
| **SABnzbd**     | Usenet              | 8081 | NZB      |
| **Slskd**       | Soulseek P2P        | 5030 | Soulseek |
| **Soularr**     | Lidarr→Slskd bridge | -    | API      |

> **Music Downloads**: For Slskd and Soularr setup, see [[Slskd-Soularr]].

---

## qBittorrent

<a id="qbittorrent"></a>

**BitTorrent client** - Full-featured torrent client with web UI.

### Features

- 🌐 Web UI for remote access
- 📂 Category-based path mapping
- 🔧 Fine-grained bandwidth controls
- 🔒 VPN support via Gluetun
- 📊 RSS feed support

### Configuration

```yaml
Port: 8080
Config: /config
Downloads: /data/torrents
```

### Default Credentials

| Setting  | Value             |
| -------- | ----------------- |
| Username | `admin`           |
| Password | Check Docker logs |

On first run, qBittorrent generates a temporary password. Find it with:

```bash
docker logs qbittorrent 2>&1 | grep "temporary password"
```

### Setting Credentials via easiarr

easiarr supports setting custom credentials via environment variables:

| Variable               | Description                        |
| ---------------------- | ---------------------------------- |
| `USERNAME_QBITTORRENT` | Custom username (default: `admin`) |
| `PASSWORD_QBITTORRENT` | Custom password                    |

### TRaSH Guides Configuration

Recommended settings from TRaSH Guides:

1. **Downloads → Saving Management**
   - Default Save Path: `/data/torrents`
   - Keep incomplete in: (leave empty)

2. **Downloads → Download Path Settings**
   - When adding: Manual
   - Path: `/data/torrents/{category}`

3. **BitTorrent → Seeding Limits**
   - Configure based on your ratio/time goals

📖 [TRaSH Guides - qBittorrent](https://trash-guides.info/Downloaders/qBittorrent/)

### Category Setup for \*arr Apps

Create categories in qBittorrent that match your \*arr apps:

| Category   | Path                    | \*arr App         |
| ---------- | ----------------------- | ----------------- |
| `radarr`   | `/data/torrents/movies` | Radarr            |
| `sonarr`   | `/data/torrents/tv`     | Sonarr            |
| `lidarr`   | `/data/torrents/music`  | Lidarr            |
| `prowlarr` | `/data/torrents`        | Prowlarr searches |

### Homepage Widget

qBittorrent integrates with Homepage:

```yaml
widget:
  type: qbittorrent
  url: http://qbittorrent:8080
  username: admin
  password: ${PASSWORD_QBITTORRENT}
```

---

## SABnzbd

<a id="sabnzbd"></a>

**Usenet downloader** - Automated binary newsreader.

### Features

- 🗞️ Automated NZB processing
- 📦 Par2 repair and unrar
- 📂 Category-based organization
- 📧 Notification support
- 🔧 Extensive configuration

### Requirements

- Usenet provider subscription
- Indexer that provides NZB files

### Configuration

```yaml
Port: 8081
Config: /config
Downloads: /data/usenet
```

### API Key

The API key is found in `sabnzbd.ini`:

```ini
api_key = your-api-key-here
```

Or via **Settings → General → API Key** in the web UI.

### TRaSH Guides Configuration

1. **Folders**
   - Temporary Download Folder: `/data/usenet/incomplete`
   - Completed Download Folder: `/data/usenet/complete`

2. **Categories** - Create categories for each \*arr app:
   | Category | Folder |
   |----------|--------|
   | movies | `/data/usenet/complete/movies` |
   | tv | `/data/usenet/complete/tv` |
   | music | `/data/usenet/complete/music` |

📖 [TRaSH Guides - SABnzbd](https://trash-guides.info/Downloaders/SABnzbd/)

### Adding Usenet Servers

1. Go to **Config → Servers**
2. Add your Usenet provider details:
   - Host: Your provider's server
   - Port: Usually 563 (SSL) or 119 (non-SSL)
   - SSL: Enable
   - Username/Password: Your credentials
   - Connections: Start with 10-20

### Homepage Widget

SABnzbd integrates with Homepage:

```yaml
widget:
  type: sabnzbd
  url: http://sabnzbd:8081
  key: ${APIKEY_SABNZBD}
```

---

## 🔧 Connecting to \*arr Apps

### Adding qBittorrent

In your \*arr app (Radarr/Sonarr/etc.):

1. Go to **Settings → Download Clients**
2. Click **+** → **qBittorrent**
3. Configure:
   - Host: `qbittorrent`
   - Port: `8080`
   - Username: `admin`
   - Password: Your password
   - Category: App-specific (e.g., `radarr`)

### Adding SABnzbd

1. Go to **Settings → Download Clients**
2. Click **+** → **SABnzbd**
3. Configure:
   - Host: `sabnzbd`
   - Port: `8081`
   - API Key: From SABnzbd settings
   - Category: App-specific

---

## 🛡️ VPN Routing

Route download client traffic through VPN using Gluetun:

1. Add Gluetun to your stack via **App Manager**
2. Configure VPN credentials (see [[VPN]])
3. Download clients are automatically routed through Gluetun

### Network Mode

When using Gluetun, download clients use `network_mode: "service:gluetun"`:

```yaml
qbittorrent:
  network_mode: "service:gluetun"
  # Port is now exposed through gluetun container
```

---

## 📁 Path Mapping

easiarr uses a TRaSH-compliant path structure that enables hardlinks:

```
/data/
├── torrents/           # qBittorrent downloads here
│   ├── movies/
│   ├── tv/
│   └── music/
├── usenet/             # SABnzbd downloads here
│   ├── incomplete/
│   └── complete/
│       ├── movies/
│       ├── tv/
│       └── music/
└── media/              # *arr apps organize here
    ├── movies/         # Hardlinked from torrents/movies
    ├── tv/             # Hardlinked from torrents/tv
    └── music/          # Hardlinked from torrents/music
```

> **Important**: Both download and media folders must be on the **same filesystem** to enable hardlinks, which saves disk space.

---

## 🔗 Related

- [[Indexers]] - Set up indexers for searching
- [[Servarr-Apps]] - Configure media managers
- [[VPN]] - Route traffic through VPN
- [[TRaSH-Guides-Integration]] - Best practices
