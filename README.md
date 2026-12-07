<p align="center">
  <img src="docs/images/banner.svg" alt="Grafana Rightsizing Dashboard" width="900"/>
</p>

<h1 align="center">Grafana Rightsizing Dashboard</h1>

Grafana dashboard that puts CPU and memory usage against requests and limits per namespace and workload, from kube-state-metrics and cAdvisor in Prometheus, to show where a Kubernetes cluster is overcommitted.

![Namespace CPU and memory panels](docs/images/screenshots/namespaces.png)

## Quick start

In Grafana open Dashboards, New, Import, upload `dashboard.json` and pick your Prometheus datasource when asked. It needs kube-state-metrics, cAdvisor and the kube-prometheus recording rules in that Prometheus; [Usage](docs/usage.md) lists the panels and the metrics behind them.

## Documentation

- [Usage](docs/usage.md): the panels, the namespace filter, and the metrics each one reads

## Useful tools & discounts

If you are running the cluster this dashboard watches, these pair well with it:

- **[Better Stack](https://betterstack.com/?ref=b-kcns)** — uptime monitoring and alerts: an outside alert when Grafana, Prometheus or the workloads behind them stop answering.
- **[Hostinger VPS](https://www.hostinger.com/vps-hosting?REFERRALCODE=ZETQINFOOMAB)** — a Linux VPS to run Grafana and Prometheus, or a small k3s cluster; **up to 20% off** your first 12+ month plan (new customers, code `ZETQINFOOMAB`).
- **[CashPilot](https://github.com/GeiserX/CashPilot)** — another project by the same author: a self-hosted dashboard that puts idle homelab hardware to work.
- More tools and discounts across GeiserX projects: **[geiserx.github.io/referrals](https://geiserx.github.io/referrals/)**.

<sub>Some links above may be affiliate links — if you use them, the author may earn a small commission at no extra cost to you, which helps keep this project maintained. Direct support: [GitHub Sponsors](https://github.com/sponsors/geiserx) · [Buy Me a Coffee](https://www.buymeacoffee.com/geiser).</sub>

## License

[GPL-3.0-or-later](LICENSE)
