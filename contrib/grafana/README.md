# Grafana dashboard for a Janzeer node

`janzeer-node.json` is an importable Grafana dashboard for a Janzeer validator
or watch-only node. It is built from the metrics the node itself exposes at
`/actuator/prometheus`:

- `janzeer_block_height`, `janzeer_sync_synchronized`, `janzeer_peers_connected`,
  `janzeer_producers_active`, `janzeer_mempool_size`, `janzeer_transactions`,
  `janzeer_throughput_tps`
- plus the standard process metrics (`jvm_memory_used_bytes`,
  `process_cpu_usage`, `system_cpu_usage`, `process_uptime_seconds`)

Panels: block height and its rate (blocks per minute), synchronized yes/no,
connected peers, active producers, mempool size, transactions total and per
second, process memory and CPU, and uptime. A `datasource` variable and
`job`/`instance` variables at the top let one dashboard serve several nodes.


## 1. Expose the Prometheus endpoint on the node

The downloaded bundle only exposes the health endpoint. In the bundle's
`start.sh`, change:

```
--management.endpoints.web.exposure.include=health
```

to:

```
--management.endpoints.web.exposure.include=health,prometheus
```

and restart the node. The metrics are then served at
`http://localhost:7019/actuator/prometheus`. A watch-only node is enough;
no registration or coins are needed.

**Keep the actuator behind a firewall.** The metrics endpoint reveals process
and chain internals, so scrape it from localhost or a private network only.
Do not expose port 7019 (and especially `/actuator/**`) to the public
internet; put it behind a firewall or a reverse proxy if Prometheus runs on
another host.

## 2. Scrape the node with Prometheus

Minimal `prometheus.yml`:

```yaml
global:
  scrape_interval: 30s

scrape_configs:
  - job_name: janzeer-node
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ["localhost:7019"]
```

One job per node (or one target per node under the same job) is fine; the
dashboard's `job` and `instance` variables pick which node to show.

## 3. Import the dashboard into Grafana

1. In Grafana, go to **Dashboards → New → Import**.
2. Upload `janzeer-node.json` (or paste its contents).
3. Pick the Prometheus datasource that scrapes your node when asked.
4. Click **Import**. No edits to the JSON are needed.

## 4. Alert rule example

One example rule group for Prometheus (`alerts.yml`, loaded through
`rule_files:` in `prometheus.yml`). It covers the three conditions an
operator cares about first: the height stops advancing, the node falls out
of sync, and the node loses all peers.

```yaml
groups:
  - name: janzeer-node
    rules:
      - alert: JanzeerHeightStalled
        expr: delta(janzeer_block_height[3m]) == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Janzeer node height not advancing for 3 minutes (instance {{ $labels.instance }})"

      - alert: JanzeerNotSynchronized
        expr: janzeer_sync_synchronized == 0
        for: 3m
        labels:
          severity: warning
        annotations:
          summary: "Janzeer node is not synchronized (instance {{ $labels.instance }})"

      - alert: JanzeerNoPeers
        expr: janzeer_peers_connected == 0
        for: 3m
        labels:
          severity: critical
        annotations:
          summary: "Janzeer node has no connected peers (instance {{ $labels.instance }})"
```
