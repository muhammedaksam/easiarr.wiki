# ⚙️ Configuration

Complete reference for easiarr configuration files and options.

---

## Configuration Files

easiarr stores configuration in `~/.config/easiarr/` (following the [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/latest/)):

```
~/.config/easiarr/
├── config.json              # Main configuration
├── docker-compose.yml       # Generated Docker Compose
├── .env                     # Environment variables
├── .migrations.json         # Migration tracking
├── bookmarks-local.html     # Local URL bookmarks
├── bookmarks-remote.html    # Traefik domain bookmarks (if enabled)
└── backups/                 # Configuration backups
    └── config.json.backup
```

> [!NOTE]
> **Migrating from v1.2.5 or earlier?** easiarr will automatically migrate your config from `~/.easiarr/` to `~/.config/easiarr/` on first run.

---

## config.json

Main application configuration file.

### Structure

```json
{
  "version": "0.0.12",
  "mediaRoot": "/path/to/media",
  "apps": ["radarr", "sonarr", "prowlarr", "qbittorrent", "jellyfin"],
  "vpnRouted": ["qbittorrent"],
  "network": "easiarr_default",
  "traefik": {
    "enabled": true,
    "email": "your@email.com"
  },
  "cloudflare": {
    "enabled": true,
    "zoneId": "xxx",
    "tunnelId": "xxx"
  }
}
```

### Fields

| Field        | Type     | Description                     |
| ------------ | -------- | ------------------------------- |
| `version`    | string   | easiarr version                 |
| `mediaRoot`  | string   | Root directory for media/config |
| `apps`       | string[] | Enabled application IDs         |
| `vpnRouted`  | string[] | Apps routed through VPN         |
| `network`    | string   | Docker network name             |
| `traefik`    | object   | Traefik configuration           |
| `cloudflare` | object   | Cloudflare Tunnel config        |

---

## .env

Environment variables and secrets.

### Core Variables

```env
# Directory Configuration
ROOT_DIR=/path/to/media

# User/Group IDs
PUID=1000
PGID=1000
TZ=America/New_York
```

### Global Credentials

```env
# Global username/password (for services that support it)
GLOBAL_USERNAME=admin
GLOBAL_PASSWORD=your-secure-password
```

### Application-Specific

```env
# qBittorrent
USERNAME_QBITTORRENT=admin
PASSWORD_QBITTORRENT=your-password

# PostgreSQL
USERNAME_POSTGRESQL=postgres
PASSWORD_POSTGRESQL=your-password

# VPN
VPN_SERVICE_PROVIDER=mullvad
USERNAME_VPN=
PASSWORD_VPN=
WIREGUARD_PRIVATE_KEY=your-key
```

### Infrastructure

```env
# Cloudflare
CLOUDFLARE_DNS_ZONE=example.com
CLOUDFLARE_API_TOKEN=your-token
CLOUDFLARE_TUNNEL_TOKEN=your-tunnel-token

# Traefik
LETSENCRYPT_EMAIL=your@email.com
```

---

## docker-compose.yml

Generated Docker Compose file. **Do not edit directly** - changes are overwritten.

### Customization

To customize:

1. Add custom services to a separate `docker-compose.override.yml`
2. Docker Compose automatically merges both files

Example `docker-compose.override.yml`:

```yaml
version: "3.8"
services:
  radarr:
    environment:
      - CUSTOM_VAR=value
    labels:
      - custom.label=value
```

---

## 🔧 Application Registry

Each application is defined in `src/apps/registry.ts` with:

| Property      | Description             |
| ------------- | ----------------------- |
| `id`          | Unique identifier       |
| `name`        | Display name            |
| `description` | Short description       |
| `category`    | App category            |
| `defaultPort` | Default exposed port    |
| `image`       | Docker image            |
| `puid`/`pgid` | User/group IDs          |
| `volumes`     | Volume mounts           |
| `environment` | Environment variables   |
| `secrets`     | Required secrets        |
| `dependsOn`   | Dependencies            |
| `apiKeyMeta`  | API key extraction info |

### Categories

| Category         | Description             |
| ---------------- | ----------------------- |
| `servarr`        | Media managers          |
| `indexer`        | Indexer managers        |
| `downloader`     | Download clients        |
| `mediaserver`    | Media servers           |
| `request`        | Request management      |
| `dashboard`      | Dashboards              |
| `utility`        | Utilities               |
| `vpn`            | VPN clients             |
| `monitoring`     | Monitoring tools        |
| `infrastructure` | Infrastructure services |

---

## 📁 Media Root Structure

The `mediaRoot` should point to a directory with this structure:

```
{mediaRoot}/
├── config/                    # Application configs
│   ├── radarr/
│   ├── sonarr/
│   └── ...
└── data/
    ├── torrents/              # Torrent downloads
    │   ├── movies/
    │   ├── tv/
    │   └── ...
    ├── usenet/                # Usenet downloads
    │   └── complete/
    │       ├── movies/
    │       └── ...
    └── media/                 # Organized library
        ├── movies/
        ├── tv/
        └── ...
```

easiarr creates this structure automatically during setup.

---

## 🔐 API Key Discovery

easiarr automatically discovers API keys from application configs.

### Supported Formats

| Parser | Extensions  | Example       |
| ------ | ----------- | ------------- |
| regex  | Any         | config.xml    |
| json   | .json       | settings.json |
| yaml   | .yaml, .yml | config.yaml   |
| ini    | .ini        | config.ini    |

### Configuration

```typescript
apiKeyMeta: {
  configFile: "config.xml",
  parser: "regex",
  selector: "<ApiKey>(.*?)</ApiKey>",
}
```

---

## 🔄 Backups

easiarr creates backups before modifications:

```
~/.config/easiarr/backups/
├── config.json.backup
├── docker-compose.yml.backup
└── ...
```

### Manual Backup

```bash
cp ~/.config/easiarr/config.json ~/.config/easiarr/backups/config.json.$(date +%Y%m%d)
```

### Restore

```bash
cp ~/.config/easiarr/backups/config.json.backup ~/.config/easiarr/config.json
```

---

## 🔃 Migrations

easiarr uses a migration system for configuration updates.

### Migration Files

Located in `src/migrations/`:

```
migrations/
└── 1733999999999_rename_env_vars.ts
```

### Tracking

Applied migrations are tracked in `.migrations.json`:

```json
{
  "applied": ["1733999999999_rename_env_vars"],
  "lastRun": "2024-12-14T00:00:00.000Z"
}
```

### Creating Migrations

```bash
bun run create-migration my-migration-name
```

---

## 🔗 Related

- [[Environment-Variables]] - Complete variable reference
- [[TRaSH-Guides-Integration]] - Folder structure details
- [[Installation]] - Initial setup
