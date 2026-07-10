# Homelab Grafana Dashboards

A collection of [Grafana](https://grafana.com/) dashboards from my homelab,
shared as-is. Most are Prometheus-backed; `Logs` uses Loki. Panels reference
datasources by variable/UID — adjust to your own datasource names on import.

## Dashboards

| File | Dashboard | Notes |
|------|-----------|-------|
| `homelab-overview.json` | Homelab Overview | Fleet health at a glance |
| `node-exporter-full.json` | Node Exporter Full | Per-host Linux metrics (`node_exporter`) |
| `network-connectivity.json` | Network & Connectivity | Blackbox/ping/reachability |
| `speedtest.json` | Internet Speed | Speedtest exporter |
| `fritzbox-overview.json` | FRITZ!Box Overview | FRITZ!Box router metrics |
| `synology-overview.json` | Synology Overview | Synology NAS via SNMP |
| `logs.json` | Logs | Loki log explorer |
| `homelab-cost.json` | Homelab Cost | Running cost estimate |
| `energy.json` | German Energy | Grid mix / prices |
| `bvg-board.json` | BVG Board | Public-transit departure board |
| `aurora.json` | Aurora | Aurora/space-weather forecast |
| `github-activity.json` | GitHub Activity | GitHub metrics |
| `claude-code-usage.json` | Claude Code Usage | Token usage by account/model/type |
| `wall-of-fame.json` | Wall of Fame | Fun leaderboards (chattiest host, etc.) |

## Requirements

- **Grafana** 10+ and a **Prometheus** datasource (plus **Loki** for `Logs`).
- The metric-source dashboards assume the usual exporters: `node_exporter`,
  `blackbox_exporter`, an SNMP exporter for Synology, and a FRITZ!Box exporter.
- Several dashboards (`bvg-board`, `aurora`, `energy`, `github-activity`,
  `claude-code-usage`, `homelab-cost`) rely on custom/community exporters that
  emit the metrics they query — swap in your own or drop those panels.

## Use

**Import via UI:** Grafana → *Dashboards → New → Import → Upload JSON file*,
then pick your datasource.

**Provision:** drop the JSON files into a provisioned dashboards folder and point
a [dashboard provider](https://grafana.com/docs/grafana/latest/administration/provisioning/#dashboards)
at it.

## Notes

Provided as-is, no warranty. Datasource URLs, alerting, and secrets are not
included — only the dashboard definitions.
