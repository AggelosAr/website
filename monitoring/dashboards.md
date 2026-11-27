# Grafana dashboards

Grafana uses Prometheus as its data source and shows community dashboards
imported from grafana.com by ID (**Dashboards → New → Import**), not custom
ones.

| Dashboard | grafana.com ID | Shows | Metrics from |
|---|---|---|---|
| [Node Exporter Full](https://grafana.com/grafana/dashboards/1860-node-exporter-full/) | 1860 | CPU, memory, disk, network and system load of the app instance | Node Exporter (`django-node` job) |
| [Django / Requests / Overview](https://grafana.com/grafana/dashboards/17616-django-requests-overview/) | 17616 | Overall traffic, success rates and latency, with the views that drive load and errors | django-prometheus (`django` job) |
| [Django / Requests / By View](https://grafana.com/grafana/dashboards/17613-django-requests-by-view) | 17613 | Requests, responses, status codes and latency buckets for one view at a time | django-prometheus (`django` job) |
| Django Server Diagnostics | <!-- TODO: add the grafana.com link and ID --> | | django-prometheus (`django` job) |

The two "Django / Requests" dashboards come from the
[django-mixin](https://github.com/adinhodovic/django-mixin) project and are
built for the metrics that django-prometheus exposes.

## Handy queries

The same numbers as the main Node Exporter panels, for quick checks in the
Prometheus UI:

```promql
# CPU usage (%)
100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))

# Memory usage (%)
100 * (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes))

# Disk usage (%)
100 * (1 - node_filesystem_avail_bytes{fstype!~"tmpfs|devtmpfs"}
         / node_filesystem_size_bytes{fstype!~"tmpfs|devtmpfs"})

# Network received / transmitted (MB/s)
rate(node_network_receive_bytes_total{device!="lo"}[5m]) / 1024 / 1024
rate(node_network_transmit_bytes_total{device!="lo"}[5m]) / 1024 / 1024
```
