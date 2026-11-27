# Monitoring setup

The monitoring instance was set up by hand over SSH. There is no setup script
for it yet. These are the steps, in order.

Both instances are x86_64 (`uname -m`), so the `linux-amd64` release builds are
used.

## Prometheus (monitoring instance)

Prometheus 3.16.0 from the official release binaries:

```bash
curl -fL -o prometheus-3.16.0.linux-amd64.tar.gz \
  https://github.com/prometheus/prometheus/releases/download/v3.16.0/prometheus-3.16.0.linux-amd64.tar.gz
sha256sum prometheus-3.16.0.linux-amd64.tar.gz   # compare with the published checksum
tar -xvf prometheus-3.16.0.linux-amd64.tar.gz
```

A dedicated system user with no login shell, and its directories:

```bash
sudo useradd --no-create-home --shell /sbin/nologin prometheus

sudo mkdir -p /etc/prometheus        # configuration (prometheus.yml)
sudo mkdir -p /var/lib/prometheus    # time-series database
sudo chown -R prometheus:prometheus /etc/prometheus /var/lib/prometheus
```

Binaries and configuration:

```bash
sudo cp prometheus promtool /usr/local/bin/
sudo chmod +x /usr/local/bin/prometheus /usr/local/bin/promtool

sudo cp prometheus.yml /etc/prometheus/
sudo chown prometheus:prometheus /etc/prometheus/prometheus.yml
```

The scrape configuration is [`prometheus.yml`](prometheus.yml). Validate every
change before restarting:

```bash
sudo -u prometheus promtool check config /etc/prometheus/prometheus.yml
```

Run it under systemd with [`prometheus.service`](prometheus.service):

```bash
sudo systemd-analyze verify /etc/systemd/system/prometheus.service
sudo systemctl daemon-reload
sudo systemctl enable --now prometheus
sudo systemctl status prometheus
```

## Node Exporter (app instance)

Node Exporter 1.12.1 from the same [download page](https://prometheus.io/download/),
installed the same way as Prometheus: its own `node_exporter` system user and
a systemd unit.

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now node_exporter
curl http://localhost:9100/metrics     # check it answers
```

Then add the app instance as a target in `prometheus.yml` (the `django-node`
job), validate and restart Prometheus.

## Django metrics (app instance)

The app uses [django-prometheus](https://github.com/korfuri/django-prometheus),
which exposes `/metrics`. Nginx serves that path only to the monitoring
instance's private IP (an `allow <monitoring-private-ip>; deny all;` location
proxied to Gunicorn), then reload Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

## Grafana (monitoring instance)

Installed from Grafana's package repository, following the
[official installation guide](https://grafana.com/docs/grafana/latest/setup-grafana/installation/),
then Prometheus added as the data source and the community dashboards imported
(see [`dashboards.md`](dashboards.md)).

If the service fails to start:

```bash
sudo journalctl -u grafana-server -n 60 --no-pager

# "Start request repeated too quickly" means systemd hit its restart limit:
sudo systemctl reset-failed grafana-server
sudo systemctl restart grafana-server
```

## Access

The monitoring instance's security group only allows SSH (port 22).
Prometheus and Grafana are reached through SSH local port forwarding:

```bash
ssh -i <key> -L 9090:localhost:9090 ec2-user@<monitoring-host>   # http://localhost:9090
ssh -i <key> -L 3000:localhost:3000 ec2-user@<monitoring-host>   # http://localhost:3000
```

## TODO

- [ ] Script these steps (download, verify, user, directories, systemd unit)
      so the instance can be rebuilt, like the app instance.
- [ ] Commit the Node Exporter systemd unit and the Grafana data source and
      dashboard provisioning files here.
