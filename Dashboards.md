# 📊 Dashboards

Dashboards provide a unified interface to access and monitor all your services.

---

## Overview

| App          | Description                               | Port | Best For              |
| ------------ | ----------------------------------------- | ---- | --------------------- |
| **Homepage** | Highly customizable application dashboard | 3009 | Power users, widgets  |
| **Homarr**   | Modern dashboard for all services         | 7575 | Tile-based, modern UI |
| **Heimdall** | Application dashboard and launcher        | 8082 | Simple, quick access  |

---

## Homepage

<a id="homepage"></a>

**Highly customizable application dashboard** - Widget-rich dashboard with deep integrations.

### Features

- 📊 **Live Widgets** - Real-time data from services
- 🎨 **Customizable** - YAML-based configuration
- 🔔 **Service Status** - Health monitoring
- 🔖 **Bookmarks** - Quick links
- 🐳 **Docker Integration** - Auto-discover services
- 🌍 **Multi-language** - Localization support

### Configuration

```yaml
Port: 3009 (external) → 3000 (internal)
Config: /app/config
```

### easiarr Integration

easiarr automatically generates Homepage configuration:

1. **Services** - All enabled apps with widgets
2. **Bookmarks** - Quick links to services
3. **Docker integration** - Container status

Run **Homepage Setup** to regenerate configuration.

### Configuration Files

Located in `~/.config/easiarr/config/homepage/`:

| File             | Purpose                          |
| ---------------- | -------------------------------- |
| `settings.yaml`  | Global settings                  |
| `services.yaml`  | Service definitions with widgets |
| `bookmarks.yaml` | Bookmark links                   |
| `widgets.yaml`   | Dashboard widgets                |
| `docker.yaml`    | Docker integration               |

### Widget Support

easiarr configures widgets for supported services:

| App         | Widget Type | Features               |
| ----------- | ----------- | ---------------------- |
| Radarr      | radarr      | Queue, wanted, missing |
| Sonarr      | sonarr      | Queue, wanted, missing |
| Prowlarr    | prowlarr    | Indexer stats          |
| qBittorrent | qbittorrent | Downloads, speed       |
| SABnzbd     | sabnzbd     | Queue, speed           |
| Plex        | plex        | Streams                |
| Jellyfin    | jellyfin    | Streams                |
| Portainer   | portainer   | Container count        |
| Traefik     | traefik     | Routers, services      |

### Custom Widgets

Add custom widgets in `widgets.yaml`:

```yaml
- greeting:
    text_size: xl
    text: "Welcome!"
- datetime:
    locale: en
    format:
      dateStyle: long
      timeStyle: short
- search:
    provider: google
```

### Environment Variables

| Variable                 | Description       |
| ------------------------ | ----------------- |
| `HOMEPAGE_ALLOWED_HOSTS` | Allowed hostnames |

---

## Homarr

<a id="homarr"></a>

**Modern dashboard for all services** - Tile-based, drag-and-drop interface.

### Features

- 🎨 **Modern UI** - Clean, tile-based design
- 🖱️ **Drag & Drop** - Easy customization
- 📦 **App Widgets** - Calendar, weather, etc.
- 🐳 **Docker Integration** - Container management
- 📱 **Mobile Friendly** - Responsive design

### Configuration

```yaml
Port: 7575
Configs: /app/data/configs
Icons: /app/public/icons
Data: /data
Docker: /var/run/docker.sock
```

### Initial Setup

1. Access Homarr at `http://localhost:7575`
2. Create dashboard
3. Add services manually or via Docker discovery
4. Customize layout

### Service Integration

Add services with integrations:

1. Click **Edit Mode**
2. Add new tile
3. Select integration type:
   - Radarr, Sonarr, etc.
   - Docker containers
   - Generic links

---

## Heimdall

<a id="heimdall"></a>

**Application dashboard and launcher** - Simple, fast, and lightweight.

### Features

- ⚡ **Lightweight** - Minimal resource usage
- 🔗 **Quick Launch** - Fast access to apps
- 🏷️ **Tags** - Organize by category
- 📱 **PWA Support** - Install as app
- 🎨 **Customizable** - Themes and layouts

### Configuration

```yaml
Port: 8082
Config: /config
```

### Initial Setup

1. Access Heimdall at `http://localhost:8082`
2. Click **Add Application**
3. Choose from templates or add custom
4. Organize with tags

### Enhanced Apps

Heimdall has special integrations for:

- \*arr applications
- Plex/Jellyfin
- Pi-hole
- And more...

---

## 🎯 Dashboard Comparison

| Feature                | Homepage    | Homarr       | Heimdall     |
| ---------------------- | ----------- | ------------ | ------------ |
| **Configuration**      | YAML files  | Web UI       | Web UI       |
| **Widgets**            | Extensive   | Growing      | Basic        |
| **Live Data**          | ✅          | ✅           | Limited      |
| **Docker Integration** | ✅          | ✅           | ❌           |
| **Customization**      | ⭐⭐⭐⭐⭐  | ⭐⭐⭐⭐     | ⭐⭐⭐       |
| **Ease of Setup**      | Medium      | Easy         | Easy         |
| **Resource Usage**     | Low         | Medium       | Low          |
| **Best For**           | Power users | Visual users | Quick launch |

### Recommendation

- **Choose Homepage** for maximum customization and live widgets
- **Choose Homarr** for a modern, visual drag-and-drop experience
- **Choose Heimdall** for simple, fast app launching

---

## 🔧 easiarr Homepage Integration

easiarr provides deep Homepage integration:

### Automatic Configuration

When you add apps via easiarr:

1. Services are automatically added to `services.yaml`
2. Widgets are configured with API keys
3. Icons are set correctly
4. Docker labels are applied

### Regenerating Configuration

If configuration gets out of sync:

1. Run **Homepage Setup** from main menu
2. Select services to include
3. Configuration is regenerated

### Custom Configuration

To customize beyond easiarr's automation:

1. Edit files in `~/.config/easiarr/config/homepage/`
2. easiarr preserves custom sections
3. Restart Homepage to apply changes

---

## 🔗 Related

- [[Configuration]] - Configuration file reference
- [[Applications-Overview]] - All supported apps
- [[Traefik-Setup]] - Reverse proxy for dashboards
