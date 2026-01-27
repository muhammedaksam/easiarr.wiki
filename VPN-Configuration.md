# 🔒 VPN Configuration

Configure VPN routing for your download clients to ensure privacy and security.

---

## Overview

easiarr uses **Gluetun** to route container traffic through a VPN. This guide covers:

- VPN provider configuration
- Routing containers through VPN
- Port forwarding setup
- Troubleshooting

> [!IMPORTANT]
> **Incoming vs. Outgoing VPN**
>
> - **This Page (Gluetun)**: Configures an **outgoing** VPN connection for your containers (e.g., qBittorrent) to hide your IP address and ensure privacy when downloading.
> - **Remote Access (WARP)**: If you want to connect **into** your home network from outside (e.g., from your phone), use the [[Cloudflare-Tunnel-Setup#zero-trust-vpn-warp|Zero Trust VPN]] feature instead.

---

## Quick Setup

### 1. Add Gluetun

From **App Manager**, add **Gluetun** to your stack.

### 2. Configure Provider

Set environment variables in `~/.config/easiarr/.env`:

```env
VPN_SERVICE_PROVIDER=mullvad
WIREGUARD_PRIVATE_KEY=your-private-key
```

### 3. Regenerate Compose

Regenerate your `docker-compose.yml` to apply VPN routing:

```
Main Menu → Generate docker-compose.yml
```

### 4. Start Stack

```bash
cd ~/.config/easiarr
docker compose up -d
```

---

## 📋 Provider Configuration

### WireGuard Providers

#### Mullvad

```env
VPN_SERVICE_PROVIDER=mullvad
WIREGUARD_PRIVATE_KEY=your-private-key
VPN_ENDPOINT_PORT=51820
SERVER_CITIES=Amsterdam,Stockholm
```

Get your WireGuard config from [mullvad.net/account](https://mullvad.net/account/wireguard-config).

#### ProtonVPN

```env
VPN_SERVICE_PROVIDER=protonvpn
WIREGUARD_PRIVATE_KEY=your-private-key
SERVER_COUNTRIES=Netherlands
```

Get credentials from [account.protonvpn.com/downloads](https://account.protonvpn.com/downloads).

---

### OpenVPN Providers

#### Private Internet Access

```env
VPN_SERVICE_PROVIDER=private internet access
USERNAME_VPN=your-username
PASSWORD_VPN=your-password
REGION=Netherlands
```

#### NordVPN

```env
VPN_SERVICE_PROVIDER=nordvpn
USERNAME_VPN=your-service-username
PASSWORD_VPN=your-service-password
SERVER_REGIONS=Netherlands
```

> **Note**: Use [service credentials](https://my.nordaccount.com/dashboard/nordvpn/), not your account login.

#### Surfshark

```env
VPN_SERVICE_PROVIDER=surfshark
USERNAME_VPN=your-username
PASSWORD_VPN=your-password
SERVER_COUNTRIES=Netherlands
```

---

### Custom OpenVPN

For providers not directly supported:

```env
VPN_SERVICE_PROVIDER=custom
OPENVPN_CUSTOM_CONFIG=/gluetun/custom.ovpn
USERNAME_VPN=your-username
PASSWORD_VPN=your-password
```

Place your `.ovpn` file in `~/.config/easiarr/config/gluetun/`.

---

## 🔀 Container Routing

### Automatically Routed

easiarr routes these containers through VPN by default:

| Container   | Routed   |
| ----------- | -------- |
| qBittorrent | ✅       |
| SABnzbd     | Optional |

### How It Works

Containers use Gluetun's network:

```yaml
qbittorrent:
  network_mode: "service:gluetun"
  # Ports exposed via gluetun instead
```

### Port Exposure

When using VPN routing, ports are exposed from Gluetun:

```yaml
gluetun:
  ports:
    - "8080:8080" # qBittorrent WebUI
    - "8888:8888" # HTTP Proxy
```

---

## 📡 Port Forwarding

Some VPN providers support port forwarding for better torrent performance.

### Supported Providers

| Provider                | Port Forwarding |
| ----------------------- | --------------- |
| Mullvad                 | ✅              |
| Private Internet Access | ✅              |
| AirVPN                  | ✅              |
| ProtonVPN               | ✅ (paid only)  |
| NordVPN                 | ❌              |
| Surfshark               | ❌              |

### Configuration

```env
VPN_PORT_FORWARDING=on
```

### Using with qBittorrent

1. Gluetun obtains a forwarded port
2. Check the port:
   ```bash
   docker exec gluetun wget -qO- 'http://localhost:8000/v1/openvpn/portforwarded'
   ```
3. Configure in qBittorrent → Settings → Connection → Listening Port

---

## 🩺 Verification

### Check VPN Connection

```bash
# View Gluetun logs
docker logs gluetun

# Check public IP
docker exec gluetun wget -qO- ifconfig.me
```

### Check Routed Container

```bash
# Should show VPN IP, not your home IP
docker exec qbittorrent wget -qO- ifconfig.me
```

### Health Check

```bash
# Gluetun health API
curl http://localhost:8000/v1/openvpn/status
```

---

## 🔧 Environment Variables

### Core Settings

| Variable                | Description           | Required  |
| ----------------------- | --------------------- | --------- |
| `VPN_SERVICE_PROVIDER`  | Provider name         | ✅        |
| `USERNAME_VPN`          | OpenVPN username      | OpenVPN   |
| `PASSWORD_VPN`          | OpenVPN password      | OpenVPN   |
| `WIREGUARD_PRIVATE_KEY` | WireGuard private key | WireGuard |

### Server Selection

| Variable           | Description        |
| ------------------ | ------------------ |
| `SERVER_COUNTRIES` | Country filter     |
| `SERVER_CITIES`    | City filter        |
| `SERVER_REGIONS`   | Region filter      |
| `SERVER_HOSTNAMES` | Specific hostnames |

### Advanced

| Variable                   | Description            | Default |
| -------------------------- | ---------------------- | ------- |
| `VPN_PORT_FORWARDING`      | Enable port forwarding | off     |
| `FIREWALL_VPN_INPUT_PORTS` | Allow inbound ports    | -       |
| `HTTPPROXY`                | Enable HTTP proxy      | on      |
| `SHADOWSOCKS`              | Enable Shadowsocks     | on      |
| `DOT`                      | DNS over TLS           | on      |

---

## 🛡️ Kill Switch

Gluetun includes a built-in kill switch:

- **VPN disconnects** → All traffic blocked
- **Prevents IP leaks** automatically
- **Enabled by default**

### Testing

```bash
# Simulate VPN failure
docker exec gluetun kill -STOP $(pgrep openvpn)

# qBittorrent should have no internet
docker exec qbittorrent wget --timeout=5 google.com
# Expected: timeout/fail

# Restore VPN
docker exec gluetun kill -CONT $(pgrep openvpn)
```

---

## 🌐 HTTP Proxy

Gluetun provides an HTTP proxy for optional use:

```
Host: gluetun
Port: 8888
```

### Using in Containers

```env
HTTP_PROXY=http://gluetun:8888
HTTPS_PROXY=http://gluetun:8888
```

### Use Cases

- Route specific apps through VPN
- Browser proxy configuration
- Selective VPN routing

---

## ❌ Troubleshooting

### VPN Not Connecting

1. **Check credentials**:

   ```bash
   docker logs gluetun 2>&1 | grep -i auth
   ```

2. **Try different server**:

   ```env
   SERVER_COUNTRIES=Sweden
   ```

3. **Check provider status**: Visit provider's status page

### No Internet Through VPN

1. **Check Gluetun health**:

   ```bash
   docker exec gluetun wget -qO- ifconfig.me
   ```

2. **Verify DNS**:

   ```bash
   docker exec gluetun nslookup google.com
   ```

3. **Check firewall**:
   ```bash
   docker exec gluetun iptables -L
   ```

### qBittorrent Not Accessible

1. **Check port mapping** in Gluetun
2. **Verify qBittorrent WebUI** is enabled
3. **Check container logs**:
   ```bash
   docker logs qbittorrent
   ```

### Slow Speeds

1. **Try different server location**
2. **Use WireGuard** instead of OpenVPN
3. **Enable port forwarding** if available

---

## 🔗 Related

- [[VPN]] - Gluetun container reference
- [[Download-Clients]] - Download client configuration
- [[Environment-Variables]] - All environment variables
