# Full Monitoring Stack on Ubuntu: Prometheus + Node Exporter + Blackbox Exporter

This guide explains how to set up a **complete monitoring stack** on Ubuntu, including:
- Prometheus (metrics store & scraping)
- Node Exporter (server OS & hardware metrics)
- Blackbox Exporter (website/HTTP monitoring)

All installations use **official binaries** and systemd services.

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

Prometheus config (`/etc/prometheus/prometheus.yml`):

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]
```

### 5. systemd Service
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

Access: http://localhost:9090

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

Prometheus config (`prometheus.yml`) updated:

```yaml
  - job_name: "node_exporter"
    static_configs:
      - targets: ["localhost:9100"]
```

Restart Prometheus:

```bash
sudo systemctl restart prometheus
```

---

## PART 3: Blackbox Exporter Installation

### 1. Download Blackbox Exporter
```bash
cd /tmp
wget https://github.com/prometheus/blackbox_exporter/releases/download/v0.25.0/blackbox_exporter-0.25.0.linux-amd64.tar.gz
tar xvf blackbox_exporter-0.25.0.linux-amd64.tar.gz
cd blackbox_exporter-0.25.0.linux-amd64
sudo cp blackbox_exporter /usr/local/bin/
```

### 2. Configure Blackbox Exporter
```bash
sudo mkdir /etc/blackbox
sudo nano /etc/blackbox/blackbox.yml
```

Paste:

```yaml
modules:
  http_2xx:
    prober: http
    timeout: 5s
    http:
      valid_status_codes: []
```

### 3. systemd Service
```ini
[Unit]
Description=Blackbox Exporter
After=network-online.target

[Service]
ExecStart=/usr/local/bin/blackbox_exporter   --config.file=/etc/blackbox/blackbox.yml

[Install]
WantedBy=multi-user.target
```

Start Blackbox Exporter:

```bash
sudo systemctl daemon-reload
sudo systemctl start blackbox_exporter
sudo systemctl enable blackbox_exporter
```

Prometheus config (`prometheus.yml`) updated:

```yaml
  - job_name: "website-monitor"
    metrics_path: /probe
    params:
      module: [http_2xx]
    static_configs:
      - targets:
        - https://example.com
        - https://yourwebsite.com
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - target_label: __address__
        replacement: localhost:9115
```

Restart Prometheus:

```bash
sudo systemctl restart prometheus
```

Verify in Prometheus UI → Status → Targets:  
- Prometheus → UP  
- Node Exporter → UP  
- Blackbox Exporter → UP

---

## Ports Used
| Service | Port |
|--------|------|
| Prometheus | 9090 |
| Node Exporter | 9100 |
| Blackbox Exporter | 9115 |

---

## Next Steps
- Add Grafana dashboards for server + website monitoring
- Configure Alertmanager for email/Slack alerts
- Production security hardening