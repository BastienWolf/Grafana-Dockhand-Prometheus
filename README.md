# 🐳 Dockhand Grafana Dashboard

A ready-to-import Grafana dashboard for monitoring [Dockhand](https://dockhand.pro) — a self-hosted Docker management platform — via its built-in Prometheus `/metrics` endpoint.

![Grafana](https://img.shields.io/badge/Grafana-10.0%2B-orange?logo=grafana)
![Prometheus](https://img.shields.io/badge/Prometheus-required-red?logo=prometheus)
![License](https://img.shields.io/badge/license-MIT-blue)

## ✨ What's inside

59 panels across 8 sections, built directly from Dockhand's exposed metric names:

| Section | Panels |
|---|---|
| 📊 **Overview** | Environments online, containers running, updates available, vulnerabilities, uptime, Dockhand/Node.js versions, registries, users, config sets, Hawser agents |
| 🖥️ **Environments** | Up/down status table, containers by state, containers by health, restarts, updates per environment |
| ⚙️ **Host resources** | Host CPU %, memory used/total, memory usage gauge — per environment |
| 📦 **Images, volumes & stacks** | Image counts, dangling images, total image size, volumes, networks, compose stacks |
| 🛡️ **Vulnerabilities** | Findings by severity (stacked), images scanned, critical count |
| 📋 **Container events** | Events today per environment, breakdown by action (create/start/die/kill/...) |
| 🔧 **Dockhand internals** | Process CPU/memory, Node.js heap, event loop lag (p50/p90/p99), GC duration, open file descriptors |
| 🗄️ **Database & scheduler** | SQLite size, row counts per table, background jobs, scheduler status, API tokens |

All environment-scoped panels are filterable via a template variable (`$env`), auto-populated from your Dockhand instance's labels.

## 📋 Requirements

- **Dockhand ≥ v1.0.37** with metrics enabled:
  ```yaml
  services:
    dockhand:
      image: ghcr.io/finsys/dockhand:latest
      environment:
        - EXPORT_METRICS=true
  ```
- **Prometheus** scraping Dockhand's `/metrics` endpoint:
  ```yaml
  scrape_configs:
    - job_name: dockhand
      metrics_path: /metrics
      static_configs:
        - targets: ['<dockhand-host>:3010']
      # Only if Dockhand auth is enabled:
      # authorization:
      #   type: Bearer
      #   credentials: <your-api-token>
  ```
- **Grafana ≥ 10.0** with a configured Prometheus datasource

## 🚀 Installation

1. Download [`dockhand-dashboard.json`](./dockhand-dashboard.json) from this repo.
2. In Grafana: **Dashboards → New → Import**.
3. Upload the JSON file (or paste its content).
4. Select your **Prometheus** datasource when prompted.
5. Click **Import**.

The `$env` variable will auto-populate from your `env` labels. Data typically appears within a few seconds of the first scrape.

## 🛠️ Notes

- Metrics with no current data in this dashboard's source instance (`dockhand_schedule_executions`, `dockhand_hawser_agent_info`, `dockhand_scan_avg_duration_seconds`, `dockhand_scan_oldest_age_seconds`) were intentionally left out. If your instance populates them (e.g. active Hawser edge agents, scheduled cron tasks), feel free to add panels — the metric names above are exactly what Dockhand exposes.
- Dockhand caches metric collection for ~15s server-side, so a scrape interval below that won't add freshness — 15–30s is a sensible `scrape_interval`.
- If everything shows "No data" right after import, hit the manual **Refresh** button once — panels not scoped by `$env` sometimes need a nudge after the variable finishes resolving.

## 📄 License

MIT — do whatever you want with it.
