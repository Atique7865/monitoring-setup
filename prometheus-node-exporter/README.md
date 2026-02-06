# Prometheus + Node Exporter Setup on Ubuntu (Official)

This guide explains how to install Prometheus and Node Exporter on an Ubuntu machine
using official Prometheus releases and systemd services.

---

## Prerequisites
- Ubuntu 20.04 / 22.04
- sudo privileges
- Internet access

---

## PART 1: Prometheus Installation

### 1. Create Prometheus User
```bash
sudo useradd --no-create-home --shell /bin/false prometheus
sudo mkdir /etc/prometheus /var/lib/prometheus
sudo chown prometheus:prometheus /etc/prometheus /var/lib/prometheus
```

### 2. Download Prometheus
```bash
cd /tmp
wget https://github.com/prometheus/prometheus/releases/download/v2.51.0/prometheus-2.51.0.linux-amd64.tar.gz
tar xvf prometheus-2.51.0.linux-amd64.tar.gz
cd prometheus-2.51.0.linux-amd64
```

### 3. Install Binaries
```bash
sudo cp prometheus promtool /usr/local/bin/
sudo chown prometheus:prometheus /usr/local/bin/prometheus /usr/local/bin/promtool
```

### 4. Configuration
```bash
sudo cp -r consoles console_libraries /etc/prometheus
sudo cp prometheus.yml /etc/prometheus
sudo chown -R prometheus:prometheus /etc/prometheus
```

Edit `/etc/prometheus/prometheus.yml`
```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]
```

### 5. systemd Service
Create `/etc/systemd/system/prometheus.service`
```ini
[Unit]
Description=Prometheus
After=network-online.target

[Service]
User=prometheus
ExecStart=/usr/local/bin/prometheus   --config.file=/etc/prometheus/prometheus.yml   --storage.tsdb.path=/var/lib/prometheus

[Install]
WantedBy=multi-user.target
```

Start Prometheus:
```bash
sudo systemctl daemon-reload
sudo systemctl start prometheus
sudo systemctl enable prometheus
```

Access UI:
```
http://localhost:9090
```

---

## PART 2: Node Exporter Installation

### 1. Create Node Exporter User
```bash
sudo useradd --no-create-home --shell /bin/false node_exporter
```

### 2. Download Node Exporter
```bash
cd /tmp
wget https://github.com/prometheus/node_exporter/releases/download/v1.8.1/node_exporter-1.8.1.linux-amd64.tar.gz
tar xvf node_exporter-1.8.1.linux-amd64.tar.gz
cd node_exporter-1.8.1.linux-amd64
```

### 3. Install Binary
```bash
sudo cp node_exporter /usr/local/bin/
sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter
```

### 4. systemd Service
Create `/etc/systemd/system/node_exporter.service`
```ini
[Unit]
Description=Node Exporter
After=network-online.target

[Service]
User=node_exporter
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
```

Start Node Exporter:
```bash
sudo systemctl daemon-reload
sudo systemctl start node_exporter
sudo systemctl enable node_exporter
```

Verify:
```
http://localhost:9100/metrics
```

---

## PART 3: Connect Node Exporter to Prometheus

Edit Prometheus config:
```bash
sudo nano /etc/prometheus/prometheus.yml
```

Add:
```yaml
  - job_name: "node_exporter"
    static_configs:
      - targets: ["localhost:9100"]
```

Restart Prometheus:
```bash
sudo systemctl restart prometheus
```

Verify in UI:
Status → Targets → node_exporter (UP)

---

## Ports Used
| Service | Port |
|-------|------|
| Prometheus | 9090 |
| Node Exporter | 9100 |

---

## Next Steps
- Install Grafana
- Import Node Exporter Dashboard (ID: 1860)
- Secure with NGINX + Auth