# Controlled HTTP Outage Test

**Date:** 2026-12-16 · **Time zone:** EST (UTC−05:00)

## Method

I deployed a temporary Nginx container so I could interrupt an HTTP target without stopping Jellyfin or another user-facing service. I stopped the container, checked `probe_success` in Prometheus, and waited for the `ServiceDown` notification in Discord. I then restarted the container and checked both the probe and the resolved message.

## Timeline

| Time (EST) | Event |
|---|---|
| 11:16:21 | Issued the stop command. |
| 11:16:27 | First failed probe observed. |
| 11:18 | Discord displayed the firing notification. |
| 11:20:07 | Issued the restart command. |
| Shortly after restart | Probe returned to success; exact time not recorded. |
| 11:23 | Discord displayed the resolved notification. |

![Prometheus probe success falls from one to zero and returns to one](../../assets/prometheus-outage-validation.webp)

*The temporary target failed between two periods of successful checks. The graph shows the 16:xx hour, five hours ahead of the EST timeline.*

![Discord firing and resolved messages for the same critical ServiceDown alert](../../assets/discord-alert-lifecycle.webp)

*Discord recorded the firing message at 11:18 and the resolution at 11:23. Internal URLs and source links are redacted.*

## Results and limits

- **Stop to first failed probe:** 6 seconds. The stop fell shortly before a scheduled check; the configured interval was 30 seconds.
- **Stop to firing notification:** approximately 2 minutes, including the [rule's pending period](../alerting.md).
- **Stop to restart command:** 3 minutes, 46 seconds. This measures the command interval, not exact HTTP downtime.
- **Restart to resolved notification:** approximately 3 minutes. Discord timestamps have minute precision; the notification delay is not the service recovery time.

This single experiment validated HTTP failure detection, `ServiceDown` evaluation, and firing and recovery delivery through Alertmanager to Discord. It did not exercise scrape failure, certificate expiry, loss of the monitoring host, or an external client's path. The timings are neither averages nor guarantees.
