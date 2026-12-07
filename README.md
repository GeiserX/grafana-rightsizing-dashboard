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

## Support this project

Some links below are referral links — using them supports this project at no extra cost to you.

- [Hostinger VPS](https://www.hostinger.com/vps-hosting?REFERRALCODE=ZETQINFOOMAB): up to 20% off your first 12+ month plan (new customers), for a Linux VPS to run Grafana and Prometheus, or a small k3s cluster.
- [Railway](https://railway.com?referralCode=QfZlHJ): $20 credit when you upgrade to a paid plan, for running Grafana as a managed service, no server to look after.

Every GeiserX discount and way to help is on [geiserx.github.io/referrals](https://geiserx.github.io/referrals/).

[CashPilot](https://github.com/GeiserX/CashPilot) is a self-hosted dashboard that runs passive-income apps on hardware you already have. What it earns depends on your country, ISP and hardware. Its sign-up links are referral links that also support these projects.

A star on GitHub helps other people find the project. You can also back the work on [GitHub Sponsors](https://github.com/sponsors/geiserx) or [Buy Me a Coffee](https://www.buymeacoffee.com/geiser).

## License

[GPL-3.0-or-later](LICENSE)
