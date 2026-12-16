# Availability Alerting

**Implementation date:** 2026-12-16

## Prometheus rules

| Rule | Condition | Pending duration | Severity |
|---|---|---:|---|
| `ServiceDown` | Blackbox HTTP probe returns `probe_success == 0` | 2 minutes | Critical |
| `ExporterDown` | Prometheus scrape fails (`up == 0`) | 2 minutes | Critical |
| `SSLCertificateExpiring` | Earliest certificate expiry is less than 14 days away | 10 minutes | Warning |

A successful scrape can return a failed HTTP probe. In that case Prometheus collected a result, but the application check failed. `ExporterDown` covers any failed scrape, not just exporter processes. A missing probe result alone does not show that the application is down.

I set the two-minute pending period to tolerate brief interruptions across multiple 30-second probe intervals. Certificate renewal needs lead time rather than an immediate outage response. The 14-day threshold leaves time to investigate, and the ten-minute hold filters short-lived changes in the certificate presented.

[Sanitized Prometheus rule example](rules/availability.yml)

![Prometheus Alerts view with the three availability rules expanded](../assets/prometheus-alert-rules.webp)

*The three rules were loaded and inactive at capture time. Each entry shows its expression, pending duration, severity, and notification annotations.*

## Alertmanager and Discord

Alertmanager groups notifications by alert name and service. The Discord webhook URL is stored separately from the configuration. Recovery notifications are enabled.

```yaml
# Sanitized routing excerpt; receiver configuration omitted.
route:
  group_by: [alertname, service]
  group_wait: 10s
  group_interval: 5m
  repeat_interval: 4h
```

- **Group wait:** Ten seconds lets related alerts arrive together before the first notification.
- **Group interval:** Five minutes between checks for changes to an existing group limits bursts of updates. A resolution can therefore arrive after the probe has recovered.
- **Repeat interval:** Four hours keeps an unchanged incident visible without repeating it on every scrape.

The pending period starts with rule evaluation, not the moment a service stops. Scrape timing, evaluation, grouping, and delivery all affect the [measured notification delay](validation/2026-12-service-outage-test.md).
