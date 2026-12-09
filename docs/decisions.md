# Decisions

## Tempo: single-binary chart

I used `grafana/tempo` 1.24.4. Helm prints that the chart is deprecated, but
it still works, and `tempo-distributed` needs object storage and many more
pods than a 3-day lab needs. I pinned the version. If this were long-lived
I would move to `tempo-distributed`.
