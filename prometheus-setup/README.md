# Prometheus Setup on Ubuntu (Official Method)

This guide explains how to install Prometheus on an Ubuntu machine using the official Prometheus release.

## Prerequisites
- Ubuntu 20.04 / 22.04
- sudo privileges
- Internet access

## Step 1: Create Prometheus User
```bash
sudo useradd --no-create-home --shell /bin/false prometheus
sudo mkdir /etc/prometheus
sudo mkdir /var/lib/prometheus
sudo chown prometheus:prometheus /etc/prometheus /var/lib/prometheus
```

## Step 2: Download Prometheus
```bash
cd /tmp
wget https://github.com/prometheus/prometheus/releases/download/v2.51.0/prometheus-2.51.0.linux-amd64.tar.gz
tar xvf prometheus-2.51.0.linux-amd64.tar.gz
cd prometheus-2.51.0.linux-amd64
```

## Step 3: Move Binaries
```bash
sudo cp prometheus promtool /usr/local/bin/
sudo chown prometheus:prometheus /usr/local/bin/prometheus /usr/local/bin/promtool
```

## Step 4: Configuration Files
```bash
sudo cp -r consoles console_libraries /etc/prometheus
sudo cp prometheus.yml /etc/prometheus
sudo chown -R prometheus:prometheus /etc/prometheus
```

## Step 5: Prometheus Configuration
Edit `/etc/prometheus/prometheus.yml`:
```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]
```

## Step 6: systemd Service
Create `/etc/systemd/system/prometheus.service`:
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

## Step 7: Start Prometheus
```bash
sudo systemctl daemon-reload
sudo systemctl start prometheus
sudo systemctl enable prometheus
```

## Step 8: Access UI
Open browser:
http://localhost:9090

## Verification
Go to **Status → Targets** and ensure Prometheus is UP.

## Next Steps
- Install Node Exporter
- Connect Grafana