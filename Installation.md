# 📥 Installation

This guide covers all methods to install and run easiarr on your system.

---

## Prerequisites

Before installing easiarr, ensure you have:

| Requirement                       | Minimum Version | Notes                                                  |
| --------------------------------- | --------------- | ------------------------------------------------------ |
| [Bun](https://bun.sh/)            | 1.0+            | JavaScript runtime and package manager                 |
| [Docker](https://www.docker.com/) | 20.10+          | Container runtime                                      |
| Docker Compose                    | v2+             | Container orchestration (included with Docker Desktop) |

### Installing Bun

```bash
# macOS, Linux, WSL
curl -fsSL https://bun.sh/install | bash

# Windows (via PowerShell)
powershell -c "irm bun.sh/install.ps1 | iex"

# Homebrew (macOS)
brew install oven-sh/bun/bun
```

### Installing Docker

- **Docker Desktop**: [Download for Windows/macOS/Linux](https://www.docker.com/products/docker-desktop/)
- **Docker Engine (Linux)**: Follow the [official installation guide](https://docs.docker.com/engine/install/)

---

## Installation Methods

### Method 1: Run Directly with bunx (Recommended)

No installation required! Run easiarr instantly:

```bash
bunx @muhammedaksam/easiarr
```

This downloads and runs the latest version on-demand.

---

### Method 2: Global Installation

Install globally for easy access anywhere:

```bash
bun add -g @muhammedaksam/easiarr
```

Then run:

```bash
easiarr
```

#### Updating

```bash
bun update -g @muhammedaksam/easiarr
```

---

### Method 3: Clone from Source

For development or customization:

```bash
# Clone the repository
git clone https://github.com/muhammedaksam/easiarr.git
cd easiarr

# Install dependencies
bun install

# Run in development mode
bun run start
```

---

## Verifying Installation

After installation, verify everything works:

```bash
# Check Bun version
bun --version

# Check Docker version
docker --version

# Check Docker Compose version
docker compose version

# Run easiarr
easiarr
```

---

## Configuration Directory

easiarr stores its configuration in `~/.config/easiarr/`:

```
~/.config/easiarr/
├── config.json          # Your easiarr configuration
├── docker-compose.yml   # Generated Docker Compose file
├── .env                 # Environment variables and secrets
└── backups/             # Configuration backups
```

---

## Next Steps

- [[Quick-Start]] - Set up your media server stack in 5 minutes
- [[Requirements]] - Detailed system requirements
- [[Configuration]] - Configuration options and customization

---

## Troubleshooting

### "bun: command not found"

Ensure Bun is installed and in your PATH:

```bash
# Re-run the installer
curl -fsSL https://bun.sh/install | bash

# Reload your shell
source ~/.bashrc  # or ~/.zshrc
```

### "docker: command not found"

Ensure Docker is installed and running:

```bash
# Check Docker status
sudo systemctl status docker

# Start Docker if not running
sudo systemctl start docker
```

### Permission Issues

If you encounter Docker permission issues:

```bash
# Add your user to the docker group
sudo usermod -aG docker $USER

# Log out and back in, or run:
newgrp docker
```

For more solutions, see [[Troubleshooting]].
