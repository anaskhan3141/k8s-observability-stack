# Cluster

Existing kubeadm cluster, about 7 months old. I did not build the base
cluster. It came with the platform add-ons below.

- Kubernetes v1.34.3, containerd 2.2.3, Ubuntu 24.04
- 3 control plane nodes, 3 workers
- CNI: Calico
- Storage: Longhorn (default StorageClass), worker nodes only
- Load balancer: MetalLB
- Ingress: ingress-nginx

## Added for this project

- Argo CD: chart 10.20.4 (v3.6.4), installed from `bootstrap/argocd`

## Namespaces for this project

- `argocd`: Argo CD
- `monitoring`: Prometheus, Grafana, Alertmanager, Loki, Tempo, collector
- `otel-demo`: the sample app

