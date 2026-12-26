# Grafana & Prometheus Installation Scripts

Automated installation scripts for **Grafana OSS** and **Prometheus** on Ubuntu 24.04 LTS.

These scripts simplify the deployment of monitoring and observability tools on Linux servers. They support interactive and non-interactive installation, custom versions, configurable ports, systemd service management and installation verification.

## Features

- Automated installation.
- Interactive and non-interactive modes.
- Custom version selection or latest available version.
- Custom listening ports.
- Port conflict detection.
- APT/DPKG recovery.
- Systemd service configuration.
- Installation verification.
- Clear installation status and error messages.

## Supported Environment

| Component | Support |
|---|---|
| Operating System | Ubuntu 24.04 LTS |
| Architecture (Prometheus) | AMD64, ARM64 |
| Grafana | Official APT repository |
| Prometheus | Official GitHub binary releases |
| Service Manager | systemd |
| Firewall | UFW (Prometheus installer) |

## Repository Structure

```text
grafana-prometheus-installer/
├── README.md
├── install-grafana.sh
├── install-prometheus.sh
└── LICENSE
```

## 1. Grafana Installation

The Grafana installer installs Grafana OSS using the official Grafana APT repository.

### What it does

- Installs required dependencies.
- Adds the official Grafana GPG key.
- Configures the Grafana APT repository.
- Lists available Grafana versions.
- Allows custom version selection.
- Configures the HTTP listening port.
- Checks for port conflicts.
- Installs Grafana.
- Creates and enables the systemd service.
- Starts and verifies Grafana.
- Displays installation details.

### Interactive Installation

```bash
sudo bash install-grafana.sh
```

The installer asks for:

1. Grafana HTTP port (default: 3000).
2. Grafana version (latest or a selected version).

### Non-Interactive Installation

Install the latest available version:

```bash
sudo bash install-grafana.sh -y
```

Install a specific version:

```bash
sudo bash install-grafana.sh -p 3001 -v 12.2.0 -y
```

### Available Options

| Option | Description |
|---|---|
| `-p PORT` | Custom HTTP port |
| `-v VERSION` | Grafana version |
| `-y` | Non-interactive installation |
| `-h` | Display help |

### Grafana Access

Default URL:

```text
http://SERVER-IP:3000
```

Default initial credentials:

```text
Username: admin
Password: admin
```

Grafana will prompt you to change the initial password.

### Grafana Management

Check service:

```bash
systemctl status grafana-server
```

Restart:

```bash
systemctl restart grafana-server
```

View logs:

```bash
journalctl -u grafana-server -f
```

Configuration:

```text
/etc/grafana/grafana.ini
/etc/default/grafana-server
```

---

## 2. Prometheus Installation

The Prometheus installer downloads the official Prometheus binary release from GitHub, verifies its SHA256 checksum and configures it as a systemd service.

### What it does

- Installs required dependencies.
- Retrieves the latest Prometheus release.
- Supports AMD64 and ARM64 architectures.
- Downloads official release binaries.
- Verifies SHA256 checksums.
- Creates a dedicated Prometheus Linux user.
- Creates configuration and data directories.
- Generates an initial Prometheus configuration.
- Validates configuration using promtool.
- Creates a systemd service.
- Configures data retention.
- Supports UFW firewall configuration.
- Starts and verifies Prometheus.

### Interactive Installation

```bash
sudo bash install-prometheus.sh
```

The installer asks for:

1. Prometheus HTTP port (default: 9090).
2. Prometheus version (latest or a selected version).

### Non-Interactive Installation

Install the latest available version:

```bash
sudo bash install-prometheus.sh -y
```

Install a specific version:

```bash
sudo bash install-prometheus.sh -p 9095 -v 3.5.0 -y
```

Configure 30-day data retention:

```bash
sudo bash install-prometheus.sh -p 9090 -r 30d
```

Install and open the port in UFW:

```bash
sudo bash install-prometheus.sh -p 9090 -f
```

### Available Options

| Option | Description |
|---|---|
| `-p PORT` | Prometheus listening port |
| `-v VERSION` | Prometheus version |
| `-r RETENTION` | Data retention period |
| `-f` | Open port in UFW if active |
| `-y` | Non-interactive installation |
| `-h` | Display help |

### Prometheus Access

Default URL:

```text
http://SERVER-IP:9090
```

Prometheus web interface does not require login by default.

### Prometheus Management

Check service:

```bash
systemctl status prometheus
```

Restart:

```bash
systemctl restart prometheus
```

View logs:

```bash
journalctl -u prometheus -f
```

Check configuration:

```bash
promtool check config /etc/prometheus/prometheus.yml
```

Reload configuration:

```bash
curl -X POST http://127.0.0.1:9090/-/reload
```

### Important Directories

| Path | Purpose |
|---|---|
| `/etc/prometheus/` | Configuration |
| `/etc/prometheus/prometheus.yml` | Main configuration |
| `/var/lib/prometheus/` | Time-series database |
| `/usr/local/bin/prometheus` | Prometheus executable |
| `/usr/local/bin/promtool` | Configuration validation tool |
| `/etc/systemd/system/prometheus.service` | Systemd service |

Default data retention: 15 days.

---

## 3. Running Both Services

You can install Grafana and Prometheus on the same Ubuntu server.

Example:

| Service | Default Port |
|---|---:|
| Grafana | 3000 |
| Prometheus | 9090 |

Installation:

```bash
sudo bash install-prometheus.sh
sudo bash install-grafana.sh
```

### Connect Grafana to Prometheus

1. Open Grafana.
2. Log in.
3. Navigate to Connections → Data sources.
4. Select Add data source.
5. Select Prometheus.
6. Enter the URL:

```text
http://localhost:9090
```

7. Select Save & test.

Grafana can now query Prometheus metrics.

---

## 4. Security Recommendations

For production environments:

- Change the default Grafana admin password.
- Restrict Prometheus access using firewall rules.
- Avoid exposing Prometheus directly to the public internet.
- Use HTTPS through a reverse proxy.
- Restrict access to monitoring interfaces.
- Configure appropriate backup and retention policies.

Note: Both services listen on all network interfaces by default in these scripts. Apply suitable network restrictions before production deployment.

## 5. Requirements

- Ubuntu 24.04 LTS.
- Root or sudo access.
- Internet connectivity.
- Available disk space.
- Available listening ports.

## 6. Disclaimer

These scripts automate software installation and initial service configuration. They do not configure a complete production monitoring environment, authentication architecture, alerting policies or Grafana dashboards.

Review the scripts before executing them on production servers.

## 7. License

MIT License (if this repository is distributed under the MIT License).

---

**Maintained by:** Your GitHub Profile

**Purpose:** Linux Monitoring & Observability Automation

