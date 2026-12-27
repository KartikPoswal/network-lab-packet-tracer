# Prometheus + Grafana Monitoring for TaskFlow

## What Prometheus Monitors
| Metric | Source | Why It Matters |
|---|---|---|
| `node_network_receive_bytes_total` | node_exporter | Network throughput per interface |
| `node_network_transmit_bytes_total` | node_exporter | Outbound traffic volume |
| `node_network_receive_errs_total` | node_exporter | Packet errors (link quality) |
| `node_network_drop_total` | node_exporter | Dropped packets (congestion) |
| `up` | Prometheus self | Target reachability |

## What Grafana Visualizes
1. **Network Traffic** – `rate(node_network_receive_bytes_total[5m])`
2. **Error Rate** – `rate(node_network_receive_errs_total[5m])`
3. **Target Uptime** – `up{job="taskflow"}`

## Mapping to "Network Monitoring Tools"
Prometheus = metrics collection and storage (backend); Grafana = visualization and alerting (frontend). Together they form a standard open-source monitoring stack.
