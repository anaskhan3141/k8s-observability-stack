# Decisions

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
