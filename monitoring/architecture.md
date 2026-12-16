# Monitoring Architecture

**Implementation date:** 2026-12-16

Proxmox LXC 102 is an unprivileged guest with 1 GB RAM and 9 GB allocated storage. Docker Compose runs Prometheus v3.11.3, Grafana Enterprise, Blackbox Exporter v0.27.0, and Alertmanager. The Prometheus PVE Exporter runs directly in the guest under systemd. Node Exporter runs on the separate Ubuntu/Jellyfin host.

```mermaid
flowchart LR
    subgraph PVE["Proxmox host"]
        subgraph LXC["LXC 102"]
            EXP["PVE Exporter · systemd"]
            subgraph DC["Docker Compose"]
                PROM["Prometheus"]
                BB["Blackbox Exporter"]
                AM["Alertmanager"]
                G["Grafana Enterprise"]
            end
            RULES["Mounted rules directory"]
            STATE["Persistent alert state"]
        end
    end
    subgraph U["Ubuntu host"]
        NODE["Node Exporter"]
        INT["Jellyfin internal health"]
    end
    G -->|queries metrics| PROM
    PROM -->|scrape| EXP
    PROM -->|scrape| NODE
    PROM -->|probe requests every 30 s| BB
    BB -->|HTTP| INT
    BB -->|HTTPS| PUB["Public Jellyfin health endpoint"]
    BB -->|health check| PROM
    BB -.->|validation only| TEST["Temporary Nginx container"]
    RULES -->|rule definitions| PROM
    PROM -->|alerts| AM
    AM --> STATE
    AM -->|firing and resolved| DIS["Discord"]
```

The arrows show collection, probe, and alert paths. Grafana provides the resource dashboards; notification delivery does not depend on a dashboard being open. Prometheus reads rules from a directory mount, separate from the container image. Alertmanager uses persistent storage for its state.

## Diagnosing availability failures

I compare the two Jellyfin checks before attributing an outage to the application. Both run from inside the home network.

| Internal | Public HTTPS | Where to look first |
|---|---|---|
| Passing | Failing | Check public DNS, TLS, and the VPS/overlay path. Jellyfin still answers locally. |
| Failing | Passing | Check the internal target and the network path from the monitoring guest. |
| Failing | Failing | Check shared dependencies: Jellyfin, its host, and connectivity from the probe source. |
| Passing | Passing | Both health endpoints respond. Playback, authentication, and individual client paths can still fail. |

These comparisons require fresh probe results. A [failed scrape](alerting.md) can leave the endpoint state unknown. Likewise, probing Prometheus from the same stack cannot reliably notify me if Prometheus itself stops evaluating rules. Loss of Proxmox can take down both the probes and notification pipeline.
