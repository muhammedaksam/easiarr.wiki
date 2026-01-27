# 🔐 Environment Variables

Complete reference of all environment variables used by easiarr.

---

## Core Variables

### System

| Variable   | Description                    | Default      |
| ---------- | ------------------------------ | ------------ |
| `ROOT_DIR` | Root path for media and config | `~/.config/easiarr` |
| `PUID`     | User ID for containers         | `1000`       |
| `PGID`     | Group ID for containers        | `1000`       |
| `TZ`       | Timezone                       | `UTC`        |
| `UMASK`    | File creation mask             | `022`        |

### easiarr

| Variable          | Description          |
| ----------------- | -------------------- |
| `LOCAL_DOCKER_IP` | Local Docker host IP |

---

## Global Credentials

| Variable          | Description      | Used By                      |
| ----------------- | ---------------- | ---------------------------- |
| `GLOBAL_USERNAME` | Default username | Traefik basic auth, services |
| `GLOBAL_PASSWORD` | Default password | Traefik basic auth, services |

---

## Application-Specific

### Servarr API Keys

All \*arr applications use the pattern `API_KEY_<APPNAME>`:

| Variable           | Description      | Auto-Generated |
| ------------------ | ---------------- | -------------- |
| `API_KEY_RADARR`   | Radarr API key   | ✅             |
| `API_KEY_SONARR`   | Sonarr API key   | ✅             |
| `API_KEY_LIDARR`   | Lidarr API key   | ✅             |
| `API_KEY_READARR`  | Readarr API key  | ✅             |
| `API_KEY_BAZARR`   | Bazarr API key   | ✅             |
| `API_KEY_PROWLARR` | Prowlarr API key | ✅             |

### qBittorrent

| Variable               | Description    | Default   |
| ---------------------- | -------------- | --------- |
| `USERNAME_QBITTORRENT` | WebUI username | `admin`   |
| `PASSWORD_QBITTORRENT` | WebUI password | Generated |
| `WEBUI_PORT`           | WebUI port     | `8080`    |

### PostgreSQL

| Variable              | Description       | Default    |
| --------------------- | ----------------- | ---------- |
| `USERNAME_POSTGRESQL` | Database username | `postgres` |
| `PASSWORD_POSTGRESQL` | Database password | -          |
| `POSTGRES_DB`         | Default database  | `postgres` |

### Portainer

| Variable            | Description         |
| ------------------- | ------------------- |
| `PORTAINER_API_KEY` | API key for widgets |
| `PORTAINER_ENV`     | Environment ID      |

### Slskd / Soularr

| Variable            | Description                    | Required |
| ------------------- | ------------------------------ | -------- |
| `USERNAME_SOULSEEK` | Soulseek network username      | ✅       |
| `PASSWORD_SOULSEEK` | Soulseek network password      | ✅       |
| `API_KEY_SLSKD`     | Slskd API key (auto-generated) | Auto     |

> **Note**: `USERNAME_GLOBAL` and `PASSWORD_GLOBAL` are used for Slskd's web UI.

---

## VPN (Gluetun)

### Provider

| Variable                | Description           | Required  |
| ----------------------- | --------------------- | --------- |
| `VPN_SERVICE_PROVIDER`  | Provider name         | ✅        |
| `USERNAME_VPN`          | OpenVPN username      | OpenVPN   |
| `PASSWORD_VPN`          | OpenVPN password      | OpenVPN   |
| `WIREGUARD_PRIVATE_KEY` | WireGuard private key | WireGuard |

### Server Selection

| Variable           | Description      |
| ------------------ | ---------------- |
| `SERVER_COUNTRIES` | Country filter   |
| `SERVER_REGIONS`   | Region filter    |
| `SERVER_CITIES`    | City filter      |
| `SERVER_HOSTNAMES` | Specific servers |

### Advanced

| Variable                   | Description            | Default      |
| -------------------------- | ---------------------- | ------------ |
| `VPN_PORT_FORWARDING`      | Enable port forwarding | `off`        |
| `HTTPPROXY`                | Enable HTTP proxy      | `on`         |
| `SHADOWSOCKS`              | Enable Shadowsocks     | `on`         |
| `FIREWALL_VPN_INPUT_PORTS` | Allowed inbound ports  | -            |
| `DOT`                      | DNS over TLS           | `on`         |
| `DOT_PROVIDERS`            | DoT providers          | `cloudflare` |

---

## Cloudflare

### Tunnel

| Variable                  | Description              | Required |
| ------------------------- | ------------------------ | -------- |
| `CLOUDFLARE_API_TOKEN`    | API token for automation | Setup    |
| `CLOUDFLARE_TUNNEL_TOKEN` | Tunnel connection token  | ✅       |
| `CLOUDFLARE_DNS_ZONE`     | Domain name              | ✅       |
| `CLOUDFLARE_ZONE_ID`      | Zone ID                  | Auto     |
| `CLOUDFLARE_TUNNEL_ID`    | Tunnel ID                | Auto     |
| `CLOUDFLARE_ACCOUNT_ID`   | Account ID               | Auto     |

### DNS Challenge (Let's Encrypt)

| Variable           | Description      |
| ------------------ | ---------------- |
| `CF_API_EMAIL`     | Cloudflare email |
| `CF_API_KEY`       | Global API key   |
| `CF_DNS_API_TOKEN` | Scoped DNS token |

---

## Traefik

| Variable              | Description         | Default |
| --------------------- | ------------------- | ------- |
| `LETSENCRYPT_EMAIL`   | Let's Encrypt email | -       |
| `CLOUDFLARE_DNS_ZONE` | Domain for routing  | -       |

---

## Homepage

| Variable                 | Description       |
| ------------------------ | ----------------- |
| `HOMEPAGE_ALLOWED_HOSTS` | Allowed hostnames |

---

## FlareSolverr

| Variable         | Description        | Default |
| ---------------- | ------------------ | ------- |
| `LOG_LEVEL`      | Log verbosity      | `info`  |
| `LOG_HTML`       | Log HTML responses | `false` |
| `CAPTCHA_SOLVER` | Captcha service    | `none`  |

---

## Guacamole

| Variable              | Description           |
| --------------------- | --------------------- |
| `GUACD_HOSTNAME`      | Guacd server hostname |
| `POSTGRESQL_HOSTNAME` | PostgreSQL hostname   |
| `POSTGRESQL_DATABASE` | Database name         |
| `POSTGRESQL_USER`     | Database username     |
| `POSTGRESQL_PASSWORD` | Database password     |

---

## Plex

| Variable     | Description                  |
| ------------ | ---------------------------- |
| `PLEX_CLAIM` | Plex claim token (first run) |
| `VERSION`    | Version type (`docker`)      |

---

## Grafana

| Variable                     | Description    | Default |
| ---------------------------- | -------------- | ------- |
| `GF_SECURITY_ADMIN_USER`     | Admin username | `admin` |
| `GF_SECURITY_ADMIN_PASSWORD` | Admin password | `admin` |

---

## Variable Naming Convention

easiarr uses a consistent naming pattern:

| Pattern      | Example                | Purpose      |
| ------------ | ---------------------- | ------------ |
| `USERNAME_*` | `USERNAME_QBITTORRENT` | Usernames    |
| `PASSWORD_*` | `PASSWORD_QBITTORRENT` | Passwords    |
| `APIKEY_*`   | `APIKEY_RADARR`        | API keys     |
| `*_HOST`     | `POSTGRES_HOST`        | Hostnames    |
| `*_PORT`     | `WEBUI_PORT`           | Port numbers |

---

## Setting Variables

### Via easiarr

Many variables are set through the TUI wizards.

### Via .env file

Edit `~/.config/easiarr/.env`:

```env
VPN_SERVICE_PROVIDER=mullvad
WIREGUARD_PRIVATE_KEY=your-key
```

### Via Environment

```bash
export CLOUDFLARE_API_TOKEN=your-token
easiarr
```

---

## 🔗 Related

- [[Configuration]] - Configuration file reference
- [[VPN-Configuration]] - VPN setup
- [[Cloudflare-Tunnel-Setup]] - Cloudflare configuration
