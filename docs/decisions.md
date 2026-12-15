# Decisions

## Prometheus: 3 days of retention because of lab disk space

Prometheus keeps 3 days on a 10Gi volume. That used about 2.9 GiB with
218k active series. A week of data would need roughly 7 GiB plus WAL.
Longhorn showed only 24-30 GiB free on each worker, with 3 replicas per
volume, so I did not grow the volume. This is a lab constraint, not a
design choice. A real setup would use a longer retention with larger
volumes or remote storage such as Thanos or Mimir.

Effect on SLOs: I cannot evaluate a 7 or 30 day window with 3 days of
data. The SLO uses a short period and I treat the fast burn alerts
(5m/1h and 30m/6h) as the meaningful ones. The slow 1d and 3d burn
windows are at the edge of what Prometheus holds.


## Tempo: single-binary chart

I used `grafana/tempo` 1.24.4. Helm prints that the chart is deprecated, but
it still works, and `tempo-distributed` needs object storage and many more
pods than a 3-day lab needs. I pinned the version. If this were long-lived
I would move to `tempo-distributed`.


## Loki: single binary, filesystem storage

Loki defaults to a distributed mode that needs S3 or MinIO. For a lab with
3 days of retention, I run the single binary on a Longhorn volume. No
replication, so losing the volume loses the logs. Fine here, not for
production.


## Demo collector: kubeletstats off

The collector's kubeletstats receiver failed TLS verification because the
kubelet certs have no IP SANs. kube-prometheus-stack already scrapes the
kubelet, so I turned the preset off instead of skipping verification.


## Sloth with a 7 day custom window

Sloth only ships 30d and 28d periods, and I only have 3 days of metrics.
I loaded a custom 7d window catalog (the example from the Sloth docs).
The slow ticket alert uses a 3d window, which is all Prometheus holds, and
the remaining error budget over 7d is computed from at most 3 days of
data. I turned off the common SLI plugins since I use my own queries.
