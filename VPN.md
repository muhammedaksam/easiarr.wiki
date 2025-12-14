# 🛡️ VPN

Route your download traffic through a VPN for privacy and bypass restrictions.

---

## Overview

| App         | Description                              | Port |
| ----------- | ---------------------------------------- | ---- |
| **Gluetun** | VPN client container for routing traffic | 8888 |

---

## Gluetun

<a id="gluetun"></a>

**Universal VPN client container** - Supports 60+ VPN providers.

### Features

- 🌐 60+ VPN providers supported
- 🔒 OpenVPN and WireGuard support
- 🔌 Kill switch built-in
- 📡 HTTP proxy (8888) and Shadowsocks
- 🩺 Health check endpoint
- 🌍 Port forwarding support (with compatible providers)

### Configuration

```yaml
Port: 8888 (HTTP Proxy)
Config: /gluetun
Capabilities: NET_ADMIN
Devices: /dev/net/tun
```

### Supported Providers

Top providers:

| Provider                    | Protocol          | Port Forwarding |
| --------------------------- | ----------------- | --------------- |
| **Mullvad**                 | WireGuard/OpenVPN | ✅              |
| **Private Internet Access** | WireGuard/OpenVPN | ✅              |
| **ProtonVPN**               | WireGuard/OpenVPN | ❌              |
| **NordVPN**                 | WireGuard/OpenVPN | ❌              |
| **Surfshark**               | WireGuard/OpenVPN | ❌              |
| **ExpressVPN**              | OpenVPN           | ❌              |
| **AirVPN**                  | WireGuard/OpenVPN | ✅              |

See [full provider list](https://github.com/qdm12/gluetun-wiki/tree/main/setup/providers).

---

## 🔧 Configuration

### Environment Variables

| Variable                | Description                     | Required      |
| ----------------------- | ------------------------------- | ------------- |
| `VPN_SERVICE_PROVIDER`  | Provider name (e.g., `mullvad`) | ✅            |
| `USERNAME_VPN`          | OpenVPN username                | For OpenVPN   |
| `PASSWORD_VPN`          | OpenVPN password                | For OpenVPN   |
| `WIREGUARD_PRIVATE_KEY` | WireGuard private key           | For WireGuard |

### Provider-Specific Configuration

#### Mullvad (WireGuard)

```env
VPN_SERVICE_PROVIDER=mullvad
WIREGUARD_PRIVATE_KEY=your-private-key
VPN_ENDPOINT_PORT=51820
```

Get your WireGuard key from [mullvad.net/account](https://mullvad.net/account).

#### Private Internet Access

```env
VPN_SERVICE_PROVIDER=private internet access
USERNAME_VPN=your-username
PASSWORD_VPN=your-password
```

#### NordVPN

```env
VPN_SERVICE_PROVIDER=nordvpn
USERNAME_VPN=your-service-username
PASSWORD_VPN=your-service-password
```

Use [service credentials](https://my.nordaccount.com/dashboard/nordvpn/), not your account login.

#### Custom OpenVPN

```env
VPN_SERVICE_PROVIDER=custom
OPENVPN_CUSTOM_CONFIG=/gluetun/custom.ovpn
USERNAME_VPN=your-username
PASSWORD_VPN=your-password
```

Place your `.ovpn` file in the config directory.

---

## 🔀 Routing Containers Through VPN

### How It Works

Containers use `network_mode: "service:gluetun"` to route all traffic through the VPN:

```yaml
qbittorrent:
  image: lscr.io/linuxserver/qbittorrent
  network_mode: "service:gluetun"
  # No ports defined here - exposed via gluetun
```

### Ports

When containers use Gluetun's network, ports are exposed from Gluetun:

```yaml
gluetun:
  ports:
    - "8080:8080" # qBittorrent WebUI
    - "8888:8888" # HTTP Proxy
```

### easiarr Configuration

easiarr automatically:

1. Sets `network_mode: "service:gluetun"` for routed containers
2. Moves ports to the Gluetun service
3. Configures environment variables

### Containers to Route

Typical setup routes only download clients:

| Container     | Route Through VPN        |
| ------------- | ------------------------ |
| qBittorrent   | ✅ Yes                   |
| SABnzbd       | ✅ Yes (optional)        |
| Prowlarr      | ❌ No (needs LAN access) |
| \*arr apps    | ❌ No                    |
| Media servers | ❌ No                    |

---

## 🩺 Health Checks

### Verify VPN Connection

Check Gluetun health:

```bash
# Check container status
docker ps | grep gluetun

# View logs
docker logs gluetun

# Check your public IP
docker exec gluetun wget -qO- ifconfig.me
```

### Health Endpoint

Gluetun provides a health API:

```bash
curl http://localhost:8000/v1/openvpn/status
```

### Common Issues

#### VPN Not Connecting

1. Verify credentials are correct
2. Check provider status
3. Try different server/region

#### No Internet Through VPN

1. Check Gluetun logs for errors
2. Verify DNS is working
3. Test with a different provider server

#### Containers Can't Access LAN

This is expected! Use the HTTP proxy or configure split tunneling.

---

## 📡 Port Forwarding

Some providers support port forwarding for better torrent performance:

### Supported Providers

- Mullvad
- Private Internet Access
- AirVPN
- ProtonVPN (paid)

### Configuration

```env
VPN_PORT_FORWARDING=on
VPN_PORT_FORWARDING_PROVIDER=protonvpn
```

### qBittorrent Integration

With port forwarding enabled:

1. Gluetun obtains a forwarded port
2. Configure qBittorrent to use that port
3. Or use Gluetun's control server API

---

## 🔐 Kill Switch

Gluetun includes a built-in kill switch:

- If VPN disconnects, all traffic is blocked
- Prevents IP leaks
- Enabled by default

### Testing Kill Switch

```bash
# Stop VPN temporarily
docker exec gluetun kill -STOP $(pidof openvpn)

# Traffic should be blocked
docker exec qbittorrent ping google.com
# Should fail

# Resume VPN
docker exec gluetun kill -CONT $(pidof openvpn)
```

---

## 🌐 HTTP Proxy

Gluetun provides an HTTP proxy for other containers:

```yaml
Port: 8888
```

### Using the Proxy

In other containers:

```env
HTTP_PROXY=http://gluetun:8888
HTTPS_PROXY=http://gluetun:8888
```

---

## 🔗 Related

- [[Download-Clients]] - Configure qBittorrent with VPN
- [[Infrastructure]] - Network configuration
- [[Troubleshooting]] - VPN issues
