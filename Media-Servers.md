# 📺 Media Servers

Media servers organize and stream your media content to various devices and clients.

---

## Overview

| App          | Description                        | Port  | Use Case                        |
| ------------ | ---------------------------------- | ----- | ------------------------------- |
| **Plex**     | Media server with streaming        | 32400 | Premium features, remote access |
| **Jellyfin** | Free open-source media server      | 8096  | Self-hosted, no account needed  |
| **Tautulli** | Plex monitoring and statistics     | 8181  | Plex analytics                  |
| **Tdarr**    | Audio/video transcoding automation | 8265  | Batch transcoding               |

---

## Plex

<a id="plex"></a>

**Premium media server** - Industry-leading media organization and streaming.

### Features

- 📱 Official apps for all platforms
- 🌐 Remote streaming with Plex Pass
- 🎬 Movie/TV metadata fetching
- 🎵 Music streaming
- 📸 Photo library support
- 🤝 Multi-user support

### Configuration

```yaml
Port: 32400
Web UI: http://localhost:32400/web
Config: /config
Media: /data/media
```

### Initial Setup

1. Access Plex at `http://localhost:32400/web`
2. Sign in with your Plex account
3. Name your server
4. Add libraries pointing to `/data/media/*`

### Claiming Your Server

For headless/remote servers, use a claim token:

1. Get token from [plex.tv/claim](https://www.plex.tv/claim)
2. Add to environment: `PLEX_CLAIM=claim-xxxxx`
3. Token expires after 4 minutes

### Library Paths

| Library  | Container Path       |
| -------- | -------------------- |
| Movies   | `/data/media/movies` |
| TV Shows | `/data/media/tv`     |
| Music    | `/data/media/music`  |

### Hardware Transcoding

Enable hardware transcoding (requires Plex Pass):

1. **Settings → Transcoder → Use hardware acceleration when available**
2. Ensure proper device access:
   - NVIDIA: Install nvidia-container-toolkit
   - Intel: Mount `/dev/dri`

📖 [TRaSH Guides - Plex](https://trash-guides.info/Plex/)

---

## Jellyfin

<a id="jellyfin"></a>

**Free open-source media server** - No account required, fully self-hosted.

### Features

- 🆓 Completely free, no premium tier
- 🔓 No account/login required
- 📱 Official apps for most platforms
- 🔌 Plugin ecosystem
- 🎬 Excellent metadata support
- 🖥️ Hardware transcoding support

### Configuration

```yaml
Port: 8096
Config: /config
Media: /data/media
```

### Initial Setup

easiarr can automate Jellyfin setup:

1. Run **Jellyfin Setup** from the main menu
2. Configure admin username/password
3. Libraries are automatically created

Or manually:

1. Access Jellyfin at `http://localhost:8096`
2. Follow the setup wizard
3. Create admin account
4. Add media libraries

### Library Paths

| Library  | Container Path       |
| -------- | -------------------- |
| Movies   | `/data/media/movies` |
| TV Shows | `/data/media/tv`     |
| Music    | `/data/media/music`  |

### Hardware Transcoding

1. **Dashboard → Playback → Transcoding**
2. Select hardware acceleration:
   - Intel QSV
   - NVIDIA NVENC
   - VAAPI

### Plugins

Useful plugins:

- **Intro Skipper** - Auto-skip intros
- **Fanart** - Additional artwork
- **Open Subtitles** - Auto-download subtitles
- **TMDb Box Sets** - Collection metadata

---

## Tautulli

<a id="tautulli"></a>

**Plex monitoring and statistics** - Analytics and notifications for Plex.

### Features

- 📊 Viewing statistics and history
- 🔔 Rich notifications
- 📈 Graphs and reports
- 👥 User management insights
- 📋 Recently added notifications

### Dependencies

Requires **Plex** to be installed.

### Configuration

```yaml
Port: 8181
Config: /config
```

### Initial Setup

1. Access Tautulli at `http://localhost:8181`
2. Enter Plex server details:
   - Host: `plex`
   - Port: `32400`
   - Plex Token: From Plex settings

### Getting Plex Token

1. In Plex, go to **Settings → Account**
2. Or find in `Preferences.xml`:
   ```bash
   grep PlexOnlineToken ~/.config/easiarr/config/plex/Library/Application\ Support/Plex\ Media\ Server/Preferences.xml
   ```

---

## Tdarr

<a id="tdarr"></a>

**Audio/video transcoding automation** - Batch transcode your media library.

### Features

- 🔄 Batch transcoding
- 📝 Health checks
- 🔌 Plugin system
- 🖥️ Distributed processing
- 📊 Statistics and logging

### Configuration

```yaml
Port: 8265 (Server)
Server: /app/server
Configs: /app/configs
Logs: /app/logs
Media: /data
```

### Use Cases

- Convert HEVC to H.264 for compatibility
- Reduce file sizes
- Add/remove audio tracks
- Fix container issues
- Standardize codecs

### Initial Setup

1. Access Tdarr at `http://localhost:8265`
2. Configure library paths
3. Create processing flows
4. Enable workers

---

## 🎯 Plex vs Jellyfin

| Feature                  | Plex                        | Jellyfin        |
| ------------------------ | --------------------------- | --------------- |
| **Cost**                 | Free tier + Plex Pass ($)   | Completely free |
| **Account Required**     | Yes (Plex.tv)               | No              |
| **Remote Streaming**     | Plex Pass required          | Built-in        |
| **Mobile Apps**          | Free (limited) or Plex Pass | Free            |
| **Hardware Transcoding** | Plex Pass                   | Free            |
| **Plugin Support**       | Limited                     | Extensive       |
| **Interface**            | More polished               | Functional      |
| **Active Development**   | Commercial                  | Community       |

### Recommendation

- **Choose Plex** if you want polished apps and don't mind an account
- **Choose Jellyfin** if you prefer fully self-hosted and free

---

## 🔧 Request Management

### Overseerr (for Plex)

Request management for Plex users:

```yaml
Port: 5055
Depends on: Plex
```

### Jellyseerr (for Jellyfin)

Request management for Jellyfin users:

```yaml
Port: 5055
Depends on: Jellyfin
```

easiarr can automate Jellyseerr setup:

1. Run **Jellyseerr Setup** from the main menu
2. Connect to Jellyfin automatically
3. Configure \*arr app connections

---

## 🔗 Related

- [[Servarr-Apps]] - Media managers for downloading
- [[Dashboards]] - Dashboard options including Homepage
- [[Traefik-Setup]] - Reverse proxy for external access
