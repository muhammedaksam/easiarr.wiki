# 🏗️ Infrastructure

Infrastructure applications provide networking, authentication, and core services for your stack.

---

## Overview

| App                      | Description                     | Port   |
| ------------------------ | ------------------------------- | ------ |
| **Traefik**              | Reverse proxy and load balancer | 80/443 |
| **Caddy**                | Automatic HTTPS reverse proxy   | 80/443 |
| **Cloudflared**          | Cloudflare Tunnel client        | -      |
| **Traefik Certs Dumper** | Certificate extraction          | -      |
| **CrowdSec**             | Intrusion prevention            | 8080   |
| **Headscale**            | Tailscale control server        | 8080   |
| **Headplane**            | Headscale web UI                | 3000   |
| **Tailscale**            | VPN mesh network                | -      |
| **Authentik**            | Identity provider and SSO       | 9000   |
| **PostgreSQL**           | Database server                 | 5432   |
| **Valkey**               | Redis-compatible cache          | 6379   |

---

## Traefik

<a id="traefik"></a>

**Reverse proxy and load balancer** - Route traffic to your services with automatic HTTPS.

### Features

- 🔐 Automatic HTTPS via Let's Encrypt
- 🐳 Docker integration (labels)
- 🌐 Multiple routers and entrypoints
- 📊 Dashboard and metrics
- 🔌 Middleware support

### Configuration

```yaml
Ports:
  - 80 (HTTP)
  - 443 (HTTPS)
  - 8083 (Dashboard → 8080)
Config: /etc/traefik
Certs: /letsencrypt
Docker: /var/run/docker.sock
```

### Environment Variables

| Variable              | Description                     |
| --------------------- | ------------------------------- |
| `CLOUDFLARE_DNS_ZONE` | Your domain (e.g., example.com) |

### See Also

For detailed setup, see [[Traefik-Setup]].

---

## Caddy

<a id="caddy"></a>

**Automatic HTTPS reverse proxy** - Simple, automatic SSL.

### Features

- 🔐 Automatic HTTPS via Let's Encrypt
- 📝 Simple Caddyfile configuration
- ⚡ HTTP/3 support
- 🔄 Automatic certificate renewal

### Configuration

```yaml
Ports:
  - 80 (HTTP)
  - 443 (HTTPS)
  - 443/udp (HTTP/3)
Config: /etc/caddy/Caddyfile
Data: /data
```

### When to Choose Caddy

- Simpler setup requirements
- Lower resource usage
- Prefer file-based configuration

### See Also

For detailed setup, see [[Caddy-Setup]].

---

## Cloudflared

<a id="cloudflared"></a>

**Cloudflare Tunnel client** - Expose services without port forwarding.

### Features

- 🔒 Zero-trust access
- 🚫 No port forwarding needed
- 🌐 Cloudflare's global network
- 🔐 Optional email authentication

### Configuration

```yaml
Port: None (outbound only)
Environment: TUNNEL_TOKEN
Command: tunnel run
```

### Setup via easiarr

See [[Cloudflare-Tunnel-Setup]] for automated setup.

---

## Traefik Certs Dumper

<a id="traefik-certs-dumper"></a>

**Certificate extraction** - Extract Let's Encrypt certificates from Traefik.

### Use Case

Extract certificates for use with other applications:

- Plex (direct HTTPS)
- Other services
- Certificate inspection

### Configuration

```yaml
Port: None
Input: /traefik (acme.json)
Output: /output (extracted certs)
```

---

## CrowdSec

<a id="crowdsec"></a>

**Intrusion prevention system** - Collaborative security.

### Features

- 🛡️ IP reputation database
- 📊 Behavior analysis
- 🤝 Community-driven blocklists
- 🔌 Traefik bouncer support

### Configuration

```yaml
Port: 8080
Config: /etc/crowdsec
Docker: /var/run/docker.sock
```

### Traefik Integration

Use the CrowdSec Traefik bouncer to block malicious IPs:

1. Install bouncer: `cscli bouncers add traefik-bouncer`
2. Configure Traefik middleware
3. Block IPs in real-time

---

## Headscale

<a id="headscale"></a>

**Open-source Tailscale control server** - Self-hosted WireGuard mesh.

### Features

- 🔐 Self-hosted Tailscale
- 🌐 WireGuard-based VPN
- 👥 Multi-user support
- 🔑 Pre-authorization keys

### Configuration

```yaml
Port: 8080
Config: /etc/headscale
Data: /var/lib/headscale
```

---

## Headplane

<a id="headplane"></a>

**Headscale web UI** - Manage Headscale via browser.

### Configuration

```yaml
Port: 3000
```

### Dependencies

Requires **Headscale** to be installed.

---

## Tailscale

<a id="tailscale"></a>

**VPN mesh network client** - Connect to Tailscale network.

### Features

- 🌐 Access media stack from anywhere
- 🔒 Zero-config VPN
- 📱 All platforms supported

### Configuration

```yaml
Capabilities: NET_ADMIN, SYS_MODULE
Devices: /dev/net/tun
```

---

## Authentik

<a id="authentik"></a>

**Identity provider and SSO** - Centralized authentication.

### Features

- 🔐 Single Sign-On (SSO)
- 👥 User management
- 🔑 LDAP/SAML/OAuth support
- 📱 Two-factor authentication
- 🎨 Customizable login pages

### Configuration

```yaml
Port: 9000 (web), 9443 (https)
```

### Dependencies

Requires:

- **PostgreSQL** - Database
- **Valkey/Redis** - Cache

### Traefik Integration

Use Authentik as forward-auth middleware:

1. Create Authentik provider
2. Configure Traefik middleware
3. Protect services with SSO

---

## PostgreSQL

<a id="postgresql"></a>

**Relational database server** - Database for various applications.

### Configuration

```yaml
Port: 5432
Data: /var/lib/postgresql/data
```

### Environment Variables

| Variable              | Description           |
| --------------------- | --------------------- |
| `USERNAME_POSTGRESQL` | Database username     |
| `PASSWORD_POSTGRESQL` | Database password     |
| `POSTGRES_DB`         | Default database name |

### Used By

- Authentik
- Guacamole
- Other applications requiring SQL

---

## Valkey

<a id="valkey"></a>

**Redis-compatible key-value store** - Cache and session storage.

### Features

- ⚡ High-performance cache
- 📦 Redis API compatible
- 🔓 Open-source (LGPL)

### Configuration

```yaml
Port: 6379
Data: /data
```

### Used By

- Authentik
- Session storage
- Caching layers

---

## 🌐 Network Architecture

### Typical Setup

```
Internet
    │
    ▼
┌─────────────┐
│ Cloudflared │ ◄── Cloudflare Tunnel
└─────────────┘
    │
    ▼
┌─────────────┐
│   Traefik   │ ◄── Reverse Proxy
└─────────────┘
    │
    ├──► Radarr
    ├──► Sonarr
    ├──► Jellyfin
    └──► ... other services
```

### With Authentication

```
Request → Cloudflared → Traefik → Authentik (verify) → Service
```

---

## 🔗 Related

- [[Traefik-Setup]] - Detailed Traefik configuration
- [[Caddy-Setup]] - Caddy reverse proxy setup
- [[Cloudflare-Tunnel-Setup]] - Cloudflare Tunnel setup
- [[VPN]] - Gluetun VPN routing
