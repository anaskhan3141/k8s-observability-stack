# k8s-observability-stack

Observability stack on a kubeadm cluster. I instrument the OpenTelemetry Demo
end to end, then break it on purpose and use the telemetry to find and fix the failures.

Work in progress. Notes on what I did and what broke are in `docs/`.


## Limits

Retention is 3 days for metrics, logs and traces because the lab has
limited disk. See `docs/decisions.md`.

