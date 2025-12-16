# 🎵 Slskd & Soularr (Music Downloads)

Slskd and Soularr provide an alternative music download source for Lidarr, using the Soulseek peer-to-peer network.

---

## Overview

| App         | Purpose             | Port | Protocol  |
| ----------- | ------------------- | ---- | --------- |
| **Slskd**   | Soulseek P2P client | 5030 | Soulseek  |
| **Soularr** | Lidarr→Slskd bridge | -    | API-based |

### How It Works

```
Lidarr (wanted albums) → Soularr (searches) → Slskd (downloads via Soulseek)
```

1. **Lidarr** marks albums as wanted
2. **Soularr** checks Lidarr's wanted list periodically
3. **Soularr** searches Soulseek via Slskd's API
4. **Slskd** downloads matching files from Soulseek peers
5. Files land in `/data/slskd_downloads/complete`
6. **Manual import** in Lidarr to organize files

---

## Slskd

<a id="slskd"></a>

**Soulseek client** - Web-based client for the Soulseek P2P music network.

### Features

- 🎵 Access to Soulseek's vast music library
- 🌐 Modern web UI
- 🔑 API for automation
- 📂 Configurable download directories
- 👥 User-to-user file sharing

### Configuration

```yaml
Port: 5030 (HTTP), 5031 (HTTPS), 50300 (Soulseek)
Config: /app
Downloads: /data/slskd_downloads
```

### Credentials

| Variable            | Purpose                   |
| ------------------- | ------------------------- |
| `USERNAME_GLOBAL`   | Web UI username           |
| `PASSWORD_GLOBAL`   | Web UI password           |
| `USERNAME_SOULSEEK` | Soulseek network username |
| `PASSWORD_SOULSEEK` | Soulseek network password |

> **Note**: You need a Soulseek account. Create one at [slsknet.org](https://www.slsknet.org/).

### Auto-Generated Config

easiarr generates `slskd.yml` with:

- API key for Soularr integration
- Download directories
- Web UI credentials

---

## Soularr

<a id="soularr"></a>

**Lidarr-Slskd bridge** - Automates music searching on Soulseek based on Lidarr's wanted list.

### Features

- 🔍 Searches Soulseek for Lidarr wanted albums
- 📥 Queues downloads in Slskd
- 🎯 Quality filtering (FLAC, MP3-320, etc.)
- ⏰ Runs on configurable interval

### Configuration

```yaml
Config: /data (contains config.ini)
Downloads: /downloads → /data/slskd_downloads
Interval: 300 seconds (default)
```

### Auto-Generated Config

easiarr generates `config.ini` with:

- Lidarr API key and host
- Slskd API key and host
- Quality preferences
- Search settings

---

## Setup Requirements

### Environment Variables

Add these to your `.env` file:

```bash
# Soulseek account credentials
USERNAME_SOULSEEK=your_soulseek_username
PASSWORD_SOULSEEK=your_soulseek_password
```

### Dependencies

Both apps require:

- **Lidarr** - For wanted album list
- **Root folder** - `/data/media/music` configured in Lidarr

---

## 📁 Directory Structure

```
/data/
├── slskd_downloads/          # Slskd download directory
│   ├── incomplete/           # In-progress downloads
│   └── complete/             # Finished downloads (import from here)
└── media/
    └── music/                # Lidarr library (after import)
```

---

## ⚠️ Manual Import Required

Due to how Soulseek folder names vary, Lidarr cannot auto-import downloads.

### Import Steps

1. Open **Lidarr** → Click folder icon (📁) in toolbar
2. Navigate to `/data/slskd_downloads/complete`
3. For each album folder:
   - Select the **Artist**
   - Select the **Album**
   - Set **Quality** (e.g., MP3-320, FLAC)
4. Click **Import**

> **Why manual?** Soulseek folder names like `"1992 Mega Manço (h.e.031)"` don't match Lidarr's expected album titles.

---

## Search Behavior

Soularr searches for albums in this order:

1. **Album title** search
2. **Track title** search (if album search fails)

### Quality Preferences

Default order (most to least preferred):

```
flac 24/192 → flac 16/44.1 → flac → mp3 320 → mp3
```

Configure in `config.ini`:

```ini
allowed_filetypes = flac 24/192,flac 16/44.1,flac,mp3 320,mp3
```

---

## Troubleshooting

### "File not shared" errors

The peer removed the file. Soularr will retry with other users.

### "401 Unauthorized" from Slskd

API key mismatch. Re-run FullAutoSetup or check `API_KEY_SLSKD` in `.env` matches `slskd.yml`.

### Directories don't exist

```bash
mkdir -p ${ROOT_DIR}/data/slskd_downloads/{complete,incomplete}
chown -R 1000:1000 ${ROOT_DIR}/data/slskd_downloads
```

### Permission denied on downloads

Slskd may create files as root. Fix with:

```bash
sudo chown -R 1000:1000 ${ROOT_DIR}/data/slskd_downloads
```

---

## 🔗 Related

- [[Servarr-Apps#lidarr]] - Lidarr configuration
- [[Download-Clients]] - Other download clients
- [[TRaSH-Guides-Integration]] - Quality profiles for Lidarr
