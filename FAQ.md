# ❓ FAQ

Frequently asked questions about easiarr.

---

## General

### What is easiarr?

easiarr is a terminal-based wizard that generates optimized Docker Compose configurations for the \*arr media ecosystem. It follows TRaSH Guides best practices and supports 41+ applications.

### Is easiarr free?

Yes! easiarr is open-source software licensed under MIT.

### What operating systems are supported?

Any OS that supports Docker and Bun:

- ✅ Linux (all distributions)
- ✅ macOS
- ✅ Windows (via Docker Desktop or WSL2)

### Do I need Bun? Can I use Node.js?

easiarr is built with Bun and requires it to run. Bun is fast to install and lightweight.

---

## Setup

### Where are my files stored?

All configuration is stored in `~/.config/easiarr/`:

- `config.json` - easiarr configuration
- `docker-compose.yml` - Generated Docker Compose
- `.env` - Environment variables
- `config/` - Application configs
- `data/` - Downloads and media

### Can I change the storage location?

Yes! During setup, you can specify any path as your media root. Set the `ROOT_DIR` environment variable.

### How do I update easiarr?

```bash
# If installed globally
bun update -g @muhammedaksam/easiarr

# If using bunx
# No update needed - always runs latest
bunx @muhammedaksam/easiarr
```

### How do I update my containers?

From the main menu:

```
🎮 Container Control → Pull Updates
```

Or manually:

```bash
cd ~/.config/easiarr
docker compose pull
docker compose up -d
```

---

## Applications

### Which apps should I install?

A typical starter stack:

- **Radarr** - Movies
- **Sonarr** - TV shows
- **Prowlarr** - Indexer manager
- **qBittorrent** - Download client
- **Jellyfin** or **Plex** - Media server

### Can I add apps later?

Yes! Use **App Manager** from the main menu to add or remove apps at any time.

### How do I find API keys?

Use **View API Keys** from the main menu. API keys are automatically extracted from application configs.

### What's the difference between Plex and Jellyfin?

| Feature              | Plex           | Jellyfin     |
| -------------------- | -------------- | ------------ |
| Cost                 | Free + Premium | Free         |
| Account              | Required       | Not required |
| Hardware transcoding | Premium only   | Free         |
| Apps                 | More polished  | Open-source  |

See [[Media-Servers]] for details.

### What's the difference between Prowlarr and Jackett?

**Prowlarr** is the modern choice:

- Native \*arr integration
- Auto-sync to all apps
- Single configuration

**Jackett** is the legacy option, still maintained but requires manual configuration per app.

---

## Networking

### How do I access my apps remotely?

Three options:

1. **Cloudflare Tunnel** (recommended) - Secure, no port forwarding
   - See [[Cloudflare-Tunnel-Setup]]

2. **VPN (Tailscale, WireGuard)** - Access via VPN
   - See [[Infrastructure]]

3. **Port Forwarding + Traefik** - Traditional approach
   - Requires router configuration

### Do I need Traefik?

Traefik is optional but recommended if you want:

- Access via domain names (radarr.example.com)
- Automatic HTTPS
- Single entry point for all apps

### What ports do I need to open?

With **Cloudflare Tunnel**: None! All traffic is outbound.

With **direct access**:

- 80 (HTTP)
- 443 (HTTPS)

---

## VPN

### Should I use a VPN?

A VPN is recommended for torrenting to:

- Protect your IP address
- Bypass ISP throttling
- Access geo-restricted content

### Which VPN provider should I use?

Recommended providers supporting port forwarding:

- **Mullvad** - Privacy-focused
- **Private Internet Access** - Popular choice
- **ProtonVPN** - Swiss privacy

### Will the VPN slow down my downloads?

Modern VPNs have minimal impact. WireGuard is faster than OpenVPN.

---

## Troubleshooting

### My containers won't start

1. Check logs: `docker logs <container>`
2. Verify permissions: Files should be owned by PUID:PGID
3. Check disk space: `df -h`

See [[Troubleshooting]] for more.

### Imports are slow instead of instant

Hardlinks aren't working. Ensure:

- Downloads and media are on the same filesystem
- Both directories use the same mount point
- Permissions are correct

### I'm getting 404/502 errors

1. Check Traefik dashboard at `http://localhost:8083`
2. Verify container is running
3. Check domain DNS

---

## Data & Backups

### How do I backup my setup?

```bash
# Backup configuration
cp -r ~/.config/easiarr/config ~/.config/easiarr/config.backup

# Backup easiarr settings
cp ~/.config/easiarr/config.json ~/.config/easiarr/config.json.backup
```

### How do I restore from backup?

```bash
# Stop containers
cd ~/.config/easiarr && docker compose down

# Restore
cp -r ~/.config/easiarr/config.backup/* ~/.config/easiarr/config/
cp ~/.config/easiarr/config.json.backup ~/.config/easiarr/config.json

# Start containers
docker compose up -d
```

### How do I migrate to a new server?

1. Backup entire `~/.config/easiarr/` directory
2. Copy to new server
3. Install easiarr on new server
4. Run `docker compose up -d`

---

## Contributing

### How can I contribute?

See [[Contributing]] for details on:

- Reporting bugs
- Submitting features
- Code contributions

### Is there a Discord/community?

Check the [GitHub repository](https://github.com/muhammedaksam/easiarr) for community links.

---

## 🔗 Related

- [[Troubleshooting]] - Detailed troubleshooting
- [[Installation]] - Setup instructions
- [[Configuration]] - Configuration reference
