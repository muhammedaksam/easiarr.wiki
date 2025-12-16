# 🎬 Servarr Apps

Servarr (or \*arr) applications are media collection managers that automate the process of searching, downloading, and organizing your media library.

---

## Overview

| App                | Media Type          | Port  | API Version |
| ------------------ | ------------------- | ----- | ----------- |
| **Radarr**         | Movies              | 7878  | v3          |
| **Sonarr**         | TV Series           | 8989  | v3          |
| **Lidarr**         | Music               | 8686  | v1          |
| **Readarr**        | Books/eBooks        | 8787  | v1          |
| **Bazarr**         | Subtitles           | 6767  | -           |
| **Mylar3**         | Comics              | 8090  | -           |
| **Whisparr**       | Adult Media         | 6969  | v3          |
| **Audiobookshelf** | Audiobooks/Podcasts | 13378 | -           |

---

## Radarr

<a id="radarr"></a>

**Movie collection manager** - Automatically search, download, and organize your movie library.

### Features

- Automatic movie searching and downloading
- Quality profile management
- Custom format support
- Calendar view for upcoming releases
- Integration with download clients and indexers

### Configuration

```yaml
# Default paths in container
Config: /config
Media: /data/media/movies
```

### TRaSH Guides Integration

easiarr can automatically apply TRaSH Guides quality profiles:

1. Run **App Configurator** from the main menu
2. Select **Radarr**
3. Choose **Import TRaSH Profiles**

**Recommended profiles:**

- HD Bluray + WEB (most compatible)
- UHD Bluray + WEB (4K)

📖 [TRaSH Guides - Radarr](https://trash-guides.info/Radarr/)

---

## Sonarr

<a id="sonarr"></a>

**TV series collection manager** - Automatically search, download, and organize your TV library.

### Features

- Automatic episode searching and downloading
- Season pack support
- Series monitoring and calendar
- Custom format support
- Anime support

### Configuration

```yaml
# Default paths in container
Config: /config
Media: /data/media/tv
```

### TRaSH Guides Integration

**Recommended profiles:**

- WEB-DL (1080p)
- Bluray (quality)

📖 [TRaSH Guides - Sonarr](https://trash-guides.info/Sonarr/)

---

## Lidarr

<a id="lidarr"></a>

**Music collection manager** - Automatically search, download, and organize your music library.

### Features

- Artist and album monitoring
- Multiple quality profiles
- Metadata fetching (MusicBrainz)
- Integration with music indexers
- **Soulseek integration** via Slskd + Soularr

### Configuration

```yaml
# Default paths in container
Config: /config
Media: /data/media/music
```

### Prowlarr Categories

Lidarr syncs with Prowlarr using category ID `3000` (Audio).

### Slskd/Soularr Integration

For music that's hard to find on traditional indexers, enable **Slskd** and **Soularr**:

1. Enable both apps in **App Manager**
2. Set `USERNAME_SOULSEEK` and `PASSWORD_SOULSEEK` in `.env`
3. Run **Full Auto Setup** to generate configs
4. Soularr automatically searches Soulseek for Lidarr's wanted albums

📖 See [[Slskd-Soularr]] for detailed setup.

---

## Readarr

<a id="readarr"></a>

**Book collection manager** - Automatically search, download, and organize your eBook library.

### Features

- Author and book monitoring
- Metadata fetching (GoodReads)
- eBook format support
- Calibre integration

### ⚠️ Architecture Notice

> **Warning**: Readarr is deprecated and has no ARM64 support. Use with caution on ARM systems.

### Configuration

```yaml
# Default paths in container
Config: /config
Media: /data/media/books
```

### Prowlarr Categories

Readarr syncs with Prowlarr using category ID `7000` (Books).

---

## Bazarr

<a id="bazarr"></a>

**Subtitle manager** - Automatically search and download subtitles for Radarr and Sonarr.

### Features

- Automatic subtitle search
- Multiple subtitle providers
- Subtitle synchronization
- Forced subtitle support
- Hearing impaired subtitle support

### Dependencies

Bazarr requires **Radarr** and/or **Sonarr** to be installed.

### Configuration

```yaml
# Default paths in container (only needs media access)
Config: /config
Media: /data/media
```

📖 [TRaSH Guides - Bazarr](https://trash-guides.info/Bazarr/)

---

## Mylar3

<a id="mylar3"></a>

**Comic book collection manager** - Automatically search, download, and organize your comic library.

### Features

- Series monitoring
- Weekly pull list
- ComicVine integration
- CBR/CBZ support

### Configuration

```yaml
# Default paths in container
Config: /config
Data: /data
```

### Notes

Mylar3 uses a different API format than other \*arr apps. Root folder configuration is done via the web UI.

### Prowlarr Categories

Mylar3 syncs with Prowlarr using category ID `7030` (Comics).

---

## Whisparr

<a id="whisparr"></a>

**Adult media collection manager** - Manages adult media content.

### Features

- Same \*arr interface and functionality
- Scene naming
- Performer tracking

### Configuration

```yaml
# Default paths in container
Config: /config
Media: /data/media/adult
```

### Prowlarr Categories

Whisparr syncs with Prowlarr using category ID `6000` (XXX).

---

## Audiobookshelf

<a id="audiobookshelf"></a>

**Audiobook and podcast server** - Self-hosted audiobook and podcast streaming.

### Features

- Web-based streaming
- Mobile apps (iOS/Android)
- Podcast support
- Progress tracking
- Chapter support

### Configuration

```yaml
# Default paths in container
Config: /config
Audiobooks: /audiobooks
Podcasts: /podcasts
Metadata: /metadata
```

---

## 🔧 Common Configuration

### Root Folders

easiarr automatically configures root folders following TRaSH Guides:

| App      | Root Folder Path     |
| -------- | -------------------- |
| Radarr   | `/data/media/movies` |
| Sonarr   | `/data/media/tv`     |
| Lidarr   | `/data/media/music`  |
| Readarr  | `/data/media/books`  |
| Whisparr | `/data/media/adult`  |

### API Keys

API keys are automatically extracted from each app's `config.xml`. View them via:

```
📋 View API Keys
```

### Adding Download Clients

1. Navigate to **Settings → Download Clients** in each \*arr app
2. Add your download client (qBittorrent, SABnzbd)
3. easiarr uses the container name (e.g., `qbittorrent`) as the hostname

---

## 🔗 Related

- [[Indexers]] - Set up Prowlarr for indexer management
- [[Download-Clients]] - Configure download clients
- [[TRaSH-Guides-Integration]] - Import quality profiles
