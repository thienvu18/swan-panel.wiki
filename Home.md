# Welcome to SwanPanel Documentation Wiki

Welcome to the official Wiki and knowledge base for **SwanPanel** — the modern, enterprise-grade, zero-trust web control plane for **strongSwan** Remote Access VPNs.

---

## Documentation Sections

* **[[Administrator User Guide|Administrator-User-Guide]]:** Complete operations manual covering single-binary deployment, Docker Compose setup, firewall port matrix, systemd service hardening, automated PKI, Split-DNS engine, dynamic VICI RAM reloading, and disaster recovery.
* **[[End-User Client Guide|End-User-Guide]]:** Step-by-step native client connection guides for Apple macOS (`.mobileconfig`), Apple iOS / iPadOS, Windows 10 & 11 (PowerShell `Add-VpnConnection`), Linux desktop (NetworkManager `.nmconnection`), and Android (IKEv2 RSA).
* **[[Architecture & Security Mandates|Architecture-and-Security]]:** Technical specifications of the Go backend, SQLite schema with GORM migrations, React SPA frontend, UNIX socket IPC via `charon.vici`, and zero-trust policy compilation.

---

## Core Capabilities

1. **100% Native Client Provisioning:** Connect directly from native OS network settings without forcing users to install clunky, battery-draining third-party client apps.
2. **Zero-SSH In-Memory Operations:** Manage daemon configurations and reload connection parameters dynamically in RAM via UNIX socket `/var/run/charon.vici` without dropping active tunnels or opening SSH shells.
3. **Single Self-Contained Binary:** Go backend, embedded React SPA, SQLite database, internal X.509 PKI, and Split-DNS server compile into one standalone executable with zero CGO dependencies.
4. **Embedded Split-DNS & MagicDNS:** High-performance DNS server resolving internal `.strongnet` hostnames and custom overrides while keeping regular internet browsing untouched.
5. **Dynamic Zero-Trust Policies:** Fine-grained group-to-group access rules compiled down to kernel-level DROP/ACCEPT packet filters.

---

## Network Port Requirements

| Port / Protocol | Service | Direction | Purpose |
| :--- | :--- | :--- | :--- |
| **UDP 500** | IKEv2 Key Exchange | Inbound | Initial Diffie-Hellman key exchange and SA negotiation |
| **UDP 4500** | IPsec NAT-Traversal (NAT-T) | Inbound | Encapsulates ESP tunnel packets in UDP for clients behind NAT |
| **TCP 8080** | SwanPanel Web Console & API | Inbound | Admin dashboard, device provisioning portal, and REST API |
| **UDP 53** | Split-DNS Engine | Inbound | High-performance embedded DNS server for `.strongnet` domains |

---

## Quickstart (60 Seconds)

### Option A: Docker Compose (Production Setup)

```yaml
services:
  swan-panel:
    image: ghcr.io/thienvu18/swan-panel:latest
    container_name: swan-panel
    restart: unless-stopped
    ports:
      - "8080:8080"
      - "53:53/udp"
    volumes:
      - /var/run/charon.vici:/var/run/charon.vici:rw
      - swan-data:/var/lib/swan-panel
    environment:
      - PORT=8080
      - DB_PATH=/var/lib/swan-panel/swanpanel.db
      - LOG_LEVEL=INFO
volumes:
  swan-data:
```

### Option B: Standalone 1-Line Installer

```bash
curl -sSL https://raw.githubusercontent.com/thienvu18/swan-panel/main/install.sh | sudo bash
```

Once launched, access the web control plane at `http://<SERVER_IP>:8080` and log in with default credentials `admin@swanpanel.internal` / `Admin@SwanPanel123!`.

---

## Helpful Links

* **Repository:** [https://github.com/thienvu18/swan-panel](https://github.com/thienvu18/swan-panel)
* **Releases & Precompiled Binaries:** [https://github.com/thienvu18/swan-panel/releases](https://github.com/thienvu18/swan-panel/releases)
* **Interactive Live Web Docs:** [https://thienvu18.github.io/swan-panel/guide.html](https://thienvu18.github.io/swan-panel/guide.html)
* **Issue Tracker:** [https://github.com/thienvu18/swan-panel/issues](https://github.com/thienvu18/swan-panel/issues)
