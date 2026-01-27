# 📦 Applications Overview

easiarr supports **47 applications** across **10 categories**, providing a complete media server ecosystem.

---

## 📊 Application Categories

| Category                  | Count | Description                                      |
| ------------------------- | ----- | ------------------------------------------------ |
| [[Servarr-Apps\|Servarr]] | 8     | Media collection managers (Radarr, Sonarr, etc.) |
| [[Indexers]]              | 3     | Indexer managers and bypass proxies              |
| [[Download-Clients]]      | 2     | Torrent and Usenet downloaders                   |
| [[Media-Servers]]         | 4     | Streaming servers and transcoding                |
| **Request Management**    | 2     | Media request portals                            |
| [[Dashboards]]            | 3     | Application dashboards                           |
| [[Utilities]]             | 10    | Docker management, automation tools              |
| [[VPN]]                   | 1     | VPN client container                             |
| [[Monitoring]]            | 4     | Logging and monitoring tools                     |
| [[Infrastructure]]        | 10    | Reverse proxy, tunnels, auth                     |

---

## 🎬 Complete Application List

### Servarr (Media Management)

| App                | Description                        | Port  | Guide                           |
| ------------------ | ---------------------------------- | ----- | ------------------------------- |
| **Radarr**         | Movie collection manager           | 7878  | [[Servarr-Apps#radarr]]         |
| **Sonarr**         | TV series collection manager       | 8989  | [[Servarr-Apps#sonarr]]         |
| **Lidarr**         | Music collection manager           | 8686  | [[Servarr-Apps#lidarr]]         |
| **Readarr**        | Book collection manager            | 8787  | [[Servarr-Apps#readarr]]        |
| **Bazarr**         | Subtitle manager for Sonarr/Radarr | 6767  | [[Servarr-Apps#bazarr]]         |
| **Mylar3**         | Comic book collection manager      | 8090  | [[Servarr-Apps#mylar3]]         |
| **Whisparr**       | Adult media collection manager     | 6969  | [[Servarr-Apps#whisparr]]       |
| **Audiobookshelf** | Audiobook and podcast server       | 13378 | [[Servarr-Apps#audiobookshelf]] |

---

### Indexers

| App              | Description                    | Port | Guide                     |
| ---------------- | ------------------------------ | ---- | ------------------------- |
| **Prowlarr**     | Indexer manager for \*arr apps | 9696 | [[Indexers#prowlarr]]     |
| **Jackett**      | Alternative indexer manager    | 9117 | [[Indexers#jackett]]      |
| **FlareSolverr** | Cloudflare bypass proxy        | 8191 | [[Indexers#flaresolverr]] |

---

### Download Clients

| App             | Description       | Port | Guide                            |
| --------------- | ----------------- | ---- | -------------------------------- |
| **qBittorrent** | BitTorrent client | 8080 | [[Download-Clients#qbittorrent]] |
| **SABnzbd**     | Usenet downloader | 8081 | [[Download-Clients#sabnzbd]]     |

---

### Media Servers

| App          | Description                        | Port  | Guide                      |
| ------------ | ---------------------------------- | ----- | -------------------------- |
| **Plex**     | Media server with streaming        | 32400 | [[Media-Servers#plex]]     |
| **Jellyfin** | Free open-source media server      | 8096  | [[Media-Servers#jellyfin]] |
| **Tautulli** | Plex monitoring and statistics     | 8181  | [[Media-Servers#tautulli]] |
| **Tdarr**    | Audio/video transcoding automation | 8265  | [[Media-Servers#tdarr]]    |

---

### Request Management

| App            | Description                     | Port | Notes             |
| -------------- | ------------------------------- | ---- | ----------------- |
| **Overseerr**  | Request management for Plex     | 5055 | Requires Plex     |
| **Jellyseerr** | Request management for Jellyfin | 5055 | Requires Jellyfin |

---

### Dashboards

| App          | Description                               | Port | Guide                   |
| ------------ | ----------------------------------------- | ---- | ----------------------- |
| **Homepage** | Highly customizable application dashboard | 3009 | [[Dashboards#homepage]] |
| **Homarr**   | Modern dashboard for all services         | 7575 | [[Dashboards#homarr]]   |
| **Heimdall** | Application dashboard and launcher        | 8082 | [[Dashboards#heimdall]] |

---

### Utilities

| App              | Description                            | Port | Guide                      |
| ---------------- | -------------------------------------- | ---- | -------------------------- |
| **Portainer**    | Docker container management UI         | 9000 | [[Utilities#portainer]]    |
| **Huntarr**      | Missing content manager for \*arr apps | 9705 | [[Utilities#huntarr]]      |
| **Unpackerr**    | Archive extraction for \*arr apps      | 5656 | [[Utilities#unpackerr]]    |
| **Maintainerr**  | Automated media cleanup manager        | 6246 | [[Utilities#maintainerr]]  |
| **FileBot**      | Media file renaming and automator      | 5452 | [[Utilities#filebot]]      |
| **Chromium**     | Web browser for secure remote browsing | 3000 | [[Utilities#chromium]]     |
| **Guacamole**    | Clientless remote desktop gateway      | 8080 | [[Utilities#guacamole]]    |
| **DDNS-Updater** | Dynamic DNS record updater             | 8000 | [[Utilities#ddns-updater]] |

---

### VPN

| App         | Description                              | Port | Guide           |
| ----------- | ---------------------------------------- | ---- | --------------- |
| **Gluetun** | VPN client container for routing traffic | 8888 | [[VPN#gluetun]] |

---

### Monitoring

| App             | Description                                | Port | Guide                      |
| --------------- | ------------------------------------------ | ---- | -------------------------- |
| **Grafana**     | Visual monitoring dashboard                | 3001 | [[Monitoring#grafana]]     |
| **Prometheus**  | Systems and service monitoring             | 9090 | [[Monitoring#prometheus]]  |
| **Dozzle**      | Real-time log viewer for Docker containers | 8888 | [[Monitoring#dozzle]]      |
| **Uptime Kuma** | Self-hosted monitoring tool                | 3001 | [[Monitoring#uptime-kuma]] |

---

### Infrastructure

| App                      | Description                                  | Port   | Guide                                   |
| ------------------------ | -------------------------------------------- | ------ | --------------------------------------- |
| **Traefik**              | Reverse proxy and load balancer              | 80/443 | [[Infrastructure#traefik]]              |
| **Cloudflared**          | Cloudflare Tunnel for secure external access | -      | [[Infrastructure#cloudflared]]          |
| **Traefik Certs Dumper** | Extracts certificates from Traefik           | -      | [[Infrastructure#traefik-certs-dumper]] |
| **CrowdSec**             | Intrusion prevention system                  | 8080   | [[Infrastructure#crowdsec]]             |
| **Headscale**            | Open-source Tailscale control server         | 8080   | [[Infrastructure#headscale]]            |
| **Headplane**            | Headscale web UI                             | 3000   | [[Infrastructure#headplane]]            |
| **Tailscale**            | VPN mesh network client                      | -      | [[Infrastructure#tailscale]]            |
| **Authentik**            | Identity provider and SSO                    | 9000   | [[Infrastructure#authentik]]            |
| **PostgreSQL**           | Database server                              | 5432   | [[Infrastructure#postgresql]]           |
| **Valkey**               | Redis-compatible key-value store             | 6379   | [[Infrastructure#valkey]]               |

---

## 🏷️ Application Features

### TRaSH Guides Integration

Apps with TRaSH Guides documentation:

- ✅ Radarr
- ✅ Sonarr
- ✅ Prowlarr
- ✅ Bazarr
- ✅ qBittorrent
- ✅ SABnzbd
- ✅ Plex

### API Key Auto-Discovery

Apps with automatic API key extraction:

- ✅ All \*arr apps (config.xml)
- ✅ Bazarr (config.yaml)
- ✅ Jackett (ServerConfig.json)
- ✅ SABnzbd (sabnzbd.ini)
- ✅ Plex (Preferences.xml)
- ✅ Overseerr/Jellyseerr (settings.json)
- ✅ Tautulli (config.ini)

### Homepage Widget Support

Apps with Homepage dashboard widgets:

- All \*arr apps (Radarr, Sonarr, Lidarr, etc.)
- qBittorrent, SABnzbd
- Plex, Jellyfin
- Overseerr, Jellyseerr
- Portainer, Traefik
- Grafana, Uptime Kuma
- Gluetun

---

## 🔗 Related

- [[Configuration]] - Configure application settings
- [[Environment-Variables]] - Environment variable reference
- [[Traefik-Setup]] - Set up reverse proxy for all apps
