# Monitoring Overview

**Monitoring update:** 2026-12-16

I use Grafana to investigate resource usage and Prometheus to evaluate service health. A host can be reachable and have spare capacity while its application fails requests. HTTP probes test that second condition directly.

## Coverage

| Signal | What it tells me |
|---|---|
| [Proxmox dashboard](../assets/proxmox-monitoring-sanitized.png) | Host and guest resource allocation, CPU, memory, disk usage, and storage utilization over time. |
| [Ubuntu/Jellyfin dashboard](../assets/jellyfin-monitoring-sanitized.png) | Host reachability, CPU, memory, and filesystem usage. Full archive disks can be normal; growth on the system disk has different consequences. |
| NFS availability | Shared storage availability following the [Proxmox startup incident](../operations/incidents/2026-07-proxmox-nfs-startup-dependency.md). The specific NFS metric and notification behavior are not documented. |
| Blackbox Exporter | HTTP health checks every 30 seconds for Jellyfin internally and over public HTTPS, and for Prometheus itself. The HTTPS probe also supplies certificate expiry data. |

## Alerting and validation

Prometheus evaluates [availability rules](alerting.md) for sustained probe failures, failed scrapes, and approaching certificate expiry. Alertmanager sends firing and recovery notifications to Discord.

In a [controlled Nginx outage](validation/2026-12-service-outage-test.md), the first failed probe appeared six seconds after the stop command. Discord received the firing notification about two minutes after the stop and the resolution about three minutes after restart. These timings describe one test, not a service objective.

## Limitations and planned work

- The [monitoring stack](architecture.md) shares the Proxmox host with monitored workloads. The public HTTPS check also originates inside the home network. Independent monitoring from an external VPS is planned.
- Storage capacity alerts and dedicated availability dashboards are planned. The existing resource dashboards do not provide those alerts.
- Grafana persistence still needs remediation. Alertmanager has persistent storage, but recovery of the full monitoring stack has not been tested as part of the outage exercise.
