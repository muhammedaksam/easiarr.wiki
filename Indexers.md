# 🔍 Indexers

Indexers are the sources that \*arr apps use to find content. easiarr supports indexer managers and bypass proxies.

---

## Overview

| App              | Description                                  | Port |
| ---------------- | -------------------------------------------- | ---- |
| **Prowlarr**     | Indexer manager for \*arr apps (recommended) | 9696 |
| **Jackett**      | Alternative indexer manager                  | 9117 |
| **FlareSolverr** | Cloudflare bypass proxy                      | 8191 |

---

## Prowlarr

<a id="prowlarr"></a>

**Centralized indexer manager** - Add indexers once, sync to all \*arr apps.

### Why Prowlarr?

| Feature                  | Prowlarr | Jackett |
| ------------------------ | -------- | ------- |
| Native \*arr integration | ✅       | ❌      |
| Auto-sync to apps        | ✅       | ❌      |
| Unified search           | ✅       | ✅      |
| TRaSH Guide support      | ✅       | ❌      |

### Key Features

- 📤 **App Sync** - Automatically syncs indexers to Radarr, Sonarr, Lidarr, etc.
- 🔍 **Search Proxy** - Searches all indexers from one place
- 📊 **Statistics** - Track indexer performance
- 🏷️ **Categories** - Organize indexers by content type

### Configuration

```yaml
Port: 9696
Config: /config
```

### Setup via easiarr

1. Run **Prowlarr Setup** from the main menu
2. easiarr will automatically:
   - Detect your installed \*arr apps
   - Configure sync profiles
   - Set up indexer connections

### Adding Indexers

1. Open Prowlarr at `http://localhost:9696`
2. Go to **Indexers → Add Indexer**
3. Search for your indexer
4. Enter credentials (username/password or API key)
5. Test and save

### Category Mapping

easiarr displays category badges when selecting indexers:

| Category | ID Range  | \*arr Apps |
| -------- | --------- | ---------- |
| Movies   | 2000-2999 | Radarr     |
| TV       | 5000-5999 | Sonarr     |
| Audio    | 3000-3999 | Lidarr     |
| Books    | 7000-7999 | Readarr    |
| Comics   | 7030      | Mylar3     |
| XXX      | 6000-6999 | Whisparr   |

### Syncing to \*arr Apps

Prowlarr can automatically sync indexers to connected apps:

1. Go to **Settings → Apps**
2. Add your \*arr applications
3. Set sync level:
   - **Add and Remove Sync** - Full sync (recommended)
   - **Add** - Only add new indexers
   - **Disabled** - No auto-sync

📖 [TRaSH Guides - Prowlarr](https://trash-guides.info/Prowlarr/)

---

## Jackett

<a id="jackett"></a>

**Alternative indexer manager** - Older indexer manager, still maintained.

### When to Use Jackett

- Already have a working Jackett setup
- Need specific indexers not in Prowlarr
- Used with non-\*arr applications

### Configuration

```yaml
Port: 9117
Config: /config
```

### API Key

The API key is stored in `Jackett/ServerConfig.json`:

```json
{
  "APIKey": "your-api-key-here"
}
```

### Adding to \*arr Apps (Manual)

1. Open your \*arr app
2. Go to **Settings → Indexers → Add**
3. Select **Torznab** or **Newznab**
4. Enter:
   - URL: `http://jackett:9117/api/v2.0/indexers/<indexer>/results/torznab/`
   - API Key: Your Jackett API key

---

## FlareSolverr

<a id="flaresolverr"></a>

**Cloudflare bypass proxy** - Solves CAPTCHA challenges for protected indexers.

### Why FlareSolverr?

Many indexer websites use Cloudflare protection that blocks automated requests. FlareSolverr:

- Uses a headless browser to solve challenges
- Provides cookies/sessions to Prowlarr/Jackett
- Enables access to protected sites

### Configuration

```yaml
Port: 8191
Log Level: info
Captcha Solver: none
```

### Environment Variables

| Variable         | Default | Description             |
| ---------------- | ------- | ----------------------- |
| `LOG_LEVEL`      | info    | Logging verbosity       |
| `LOG_HTML`       | false   | Log HTML responses      |
| `CAPTCHA_SOLVER` | none    | Captcha solving service |

### Connecting to Prowlarr

1. Go to **Prowlarr → Settings → Indexers**
2. Click **+** to add a tag
3. Name it `flaresolverr`
4. Go to **Settings → General → Proxy**
5. Add FlareSolverr:
   - Host: `flaresolverr`
   - Port: `8191`
   - Tag: `flaresolverr`

easiarr automatically applies the `flaresolverr` tag to indexers when FlareSolverr is configured.

### Notes

- FlareSolverr can be resource-intensive
- Not all Cloudflare challenges can be solved
- Some sites may require additional configuration

---

## 🔧 Troubleshooting

### Indexer Returns No Results

1. Check indexer credentials
2. Verify category mapping matches your query
3. Try searching directly on the indexer website
4. Check Prowlarr logs for errors

### FlareSolverr Not Working

1. Verify FlareSolverr container is running:
   ```bash
   docker logs flaresolverr
   ```
2. Check if the indexer actually requires FlareSolverr
3. Try increasing timeout settings

### Sync Not Working

1. Verify API keys are correct in Prowlarr
2. Check network connectivity between containers
3. Review logs in both Prowlarr and the target app

---

## 🔗 Related

- [[Servarr-Apps]] - Configure media managers
- [[Download-Clients]] - Set up download clients
- [[Troubleshooting]] - Common issues and solutions
