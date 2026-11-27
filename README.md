# arelakis.xyz: infrastructure

Infrastructure, deployment and monitoring for [arelakis.xyz](https://arelakis.xyz),
my self-hosted portfolio, blog and LLM agent playground.
**The application source is private.** This repository documents how the site
is hosted and operated, with sanitized copies of the real configuration.

## What the site is

A single Django project with three apps:

- **intro**: the portfolio, with project case studies and certifications.
- **blog**: posts rendered by a custom Markdown-to-HTML engine.
- **api**: an agent playground that runs queries against several LLM providers
  (Anthropic, OpenAI, Gemini, Mistral, Cohere, Bedrock, Vertex AI and others)
  behind a common interface, with background jobs and per-user history.

## Architecture

Two EC2 instances (Amazon Linux 2023) in one VPC, both in the public subnet:

```mermaid
flowchart TB
    visitor([Visitors]) -->|HTTPS 443 / HTTP 80 redirect| nginx
    admin([Me]) -->|SSH 22 only| mon_ssh

    subgraph vpc [AWS VPC · public subnet · Internet Gateway]
        subgraph app [App EC2]
            nginx[Nginx<br/>TLS via Let's Encrypt / certbot]
            gunicorn[Gunicorn<br/>127.0.0.1:8001]
            django[Django<br/>django-prometheus /metrics]
            nodeexp[Node Exporter :9100]
            nginx -->|proxy_pass| gunicorn --> django
        end

        subgraph mon [Monitoring EC2]
            mon_ssh[sshd]
            prom[Prometheus :9090]
            grafana[Grafana :3000]
            grafana --> prom
        end

        prom -->|scrape, private IP| nodeexp
        prom -->|scrape /metrics,<br/>allow-listed to the monitoring host| nginx
    end

    mon_ssh -.->|SSH tunnel -L 9090 / -L 3000| prom
    mon_ssh -.-> grafana
```

### App instance

- **Nginx** terminates TLS, serves `/static/` directly from disk and proxies
  everything else to Gunicorn on the loopback interface. It is configured by
  custom handlers in my setup scripts, which also enable HTTPS automatically
  (a Let's Encrypt certificate through certbot, with renewal) once the server
  is set up.
- **Gunicorn** runs the Django app on `127.0.0.1:8001`, so it is never reachable
  from outside the instance.
- **django-prometheus** exposes application metrics (requests, latency by view,
  responses, database and cache) at `/metrics`. Nginx allows that path only
  from the monitoring instance's private IP and denies everyone else.
- **Node Exporter** exposes host metrics (CPU, memory, disk, network) on port
  9100, reachable only from the monitoring instance.

### Monitoring instance

- **Prometheus** scrapes the app instance over the VPC's private network:
  Node Exporter for the host and `/metrics` for Django. See
  [`monitoring/prometheus.yml`](monitoring/prometheus.yml).
- **Grafana** reads from Prometheus and shows community dashboards for the host
  and for Django. See [`monitoring/dashboards.md`](monitoring/dashboards.md).
- **Only port 22 is open.** Its security group allows SSH and nothing else, so
  Prometheus (9090) and Grafana (3000) have no public port. I reach them through
  SSH local port forwarding:

  ```bash
  ssh -i <key> -L 9090:localhost:9090 ec2-user@<monitoring-host>   # Prometheus
  ssh -i <key> -L 3000:localhost:3000 ec2-user@<monitoring-host>   # Grafana
  ```

## How it is set up

- **App instance:** with my own setup scripts, which live in the private app
  repository. They are a small provisioning tool written in Python: a step
  runner where every step can have a rollback step, plus an Nginx config
  generator that renders the server blocks from templates and TOML settings.
  They do what a configuration-management tool (Ansible) or a prebuilt image
  (Docker, an AMI) would otherwise do, as explicit, reviewable steps. See
  [`deploy/README.md`](deploy/README.md).
- **Monitoring instance:** by hand, over SSH: Prometheus and Node Exporter from
  the official release binaries, each running as its own system user under a
  systemd unit, and Grafana from its package repository. There is no setup
  script for it yet. See [`monitoring/README.md`](monitoring/README.md).

## Key decisions and tradeoffs

| Decision | Why | Tradeoff |
|---|---|---|
| Separate monitoring instance | Monitoring keeps working, and keeps its history, when the app instance is overloaded or down | A second instance to pay for and patch |
| Only SSH open on the monitoring host, dashboards over SSH tunnels | No login page or metrics API on the internet, so nothing to brute-force or scrape | Less convenient than a URL, and only works from a machine with the key |
| Gunicorn on loopback behind Nginx | Nginx handles TLS, static files and slow clients; the app port is never exposed | One more process to configure and supervise |
| `/metrics` behind Nginx, allow-listed to the monitoring host | Reuses the existing proxy instead of opening another port | The allow-list is an IP rule, not authentication |
| Self-hosted Prometheus and Grafana | Full control, no per-metric cost, and a chance to learn how they work | Storage, upgrades and access control are on me |
| Own setup scripts instead of Ansible or Docker | Every step is plain, visible and has a rollback | Less standard; others would have to learn the tool |

## What I would improve next

- [ ] Publish the setup scripts here as code, not only as a description.
- [ ] Script the monitoring instance too (Prometheus, Node Exporter, Grafana),
      the same way as the app instance.
- [ ] Run Gunicorn under systemd instead of `--daemon`, so it restarts on
      failure and on reboot.
- [ ] Move the monitoring instance to the private subnet, reached through the
      app instance or AWS Systems Manager, so it has no public IP at all.
- [ ] Add authentication to `/metrics` on top of the IP allow-list.
- [ ] Add alerting (Prometheus Alertmanager or Grafana alerts) for disk space,
      memory pressure and the site being down.
- [ ] Ship logs (Nginx, Gunicorn) to one searchable place.
