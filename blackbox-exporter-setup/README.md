# Blackbox Exporter Setup on Ubuntu (Website Monitoring)

This guide explains how to install and configure **Blackbox Exporter**
to monitor websites (HTTP/HTTPS) using Prometheus.

---

## What is Blackbox Exporter?
Blackbox Exporter is used to monitor:
- Website up/down status
- HTTP status codes
- Response time
- SSL certificate expiry
- DNS / TCP / ICMP checks

---

## Prerequisites
- Ubuntu 20.04 / 22.04
- Prometheus already installed
- sudo privileges

---

## PART 1: Install Blackbox Exporter

### Step 1: Download Blackbox Exporter (Official)

```bash
cd /tmp
wget https://github.com/prometheus/blackbox_exporter/releases/download/v0.25.0/blackbox_exporter-0.25.0.linux-amd64.tar.gz
tar xvf blackbox_exporter-0.25.0.linux-amd64.tar.gz
cd blackbox_exporter-0.25.0.linux-amd64
```

### Step 2: Install Binary

```bash
sudo cp blackbox_exporter /usr/local/bin/
```

---

## PART 2: Configure Blackbox Exporter

### Step 3: Create config directory

```bash
sudo mkdir /etc/blackbox
```

### Step 4: Create blackbox config

```bash
sudo nano /etc/blackbox/blackbox.yml
```

Paste this:

```yaml
modules:
  http_2xx:
    prober: http
    timeout: 5s
    http:
      valid_status_codes: []
```

---

## PART 3: Create systemd Service

### Step 5: Create service file

```bash
sudo nano /etc/systemd/system/blackbox_exporter.service
```

```ini
[Unit]
Description=Blackbox Exporter
After=network-online.target

[Service]
ExecStart=/usr/local/bin/blackbox_exporter   --config.file=/etc/blackbox/blackbox.yml

[Install]
WantedBy=multi-user.target
```

### Step 6: Start Blackbox Exporter

```bash
sudo systemctl daemon-reload
sudo systemctl start blackbox_exporter
sudo systemctl enable blackbox_exporter
```

Check status:

```bash
sudo systemctl status blackbox_exporter
```

---

## PART 4: Connect Blackbox Exporter to Prometheus

Edit Prometheus config:

```bash
sudo nano /etc/prometheus/prometheus.yml
```

Add this job:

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

---

## PART 5: Verification

- Open Prometheus UI: http://localhost:9090
- Go to **Status → Targets**
- Ensure `website-monitor` is UP

Test metrics directly:

```
http://localhost:9115/probe?target=https://example.com&module=http_2xx
```

---

## Important Metrics

| Metric | Meaning |
|------|--------|
| probe_success | Website up/down |
| probe_http_status_code | HTTP status |
| probe_duration_seconds | Response time |
| probe_ssl_earliest_cert_expiry | SSL expiry |

---

## Ports Used

| Service | Port |
|-------|------|
| Blackbox Exporter | 9115 |
| Prometheus | 9090 |

---

## Next Steps
- Add Grafana dashboards
- Configure Alertmanager
- Monitor TCP / ICMP / DNS targets