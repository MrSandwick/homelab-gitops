# homelab-gitops

The configuration behind my home Kubernetes cluster. Application manifests, platform settings and maintenance scripts live here, so changes to the cluster are made and reviewed in Git.

The story of how the cluster was built, with decisions and troubleshooting, is in [homelab-doc](https://github.com/MrSandwick/homelab-doc).

## What runs here

- **Apps:** my [portfolio site](https://github.com/MrSandwick/Render-Resume), [MC Butter](https://github.com/MrSandwick/mc-butter) (a Minecraft web panel) and a small static site
- **Traffic:** Cilium, MetalLB, Envoy Gateway and cert-manager
- **Observability:** Prometheus, Grafana, Alertmanager, Loki and Alloy
- **Data:** Kafka (Strimzi) as a log buffer, MongoDB for the portfolio
- **Delivery:** Argo CD

## Layout

| Folder | Contents |
|---|---|
| [`apps/`](apps/) | Kubernetes manifests for the applications |
| [`platform/`](platform/) | Helm values and configuration for cluster components. [Releases and chart versions](platform/README.md) |
| [`ops/ansible/`](ops/ansible/) | Node setup (`site.yml`) and Kubernetes upgrades (`upgrade-k8s.yml`) |
| [`ops/backup/`](ops/backup/) | Backup of cluster state, with Slack reports on failure |
| [`ops/deadman/`](ops/deadman/) | A timer that checks the cluster and alerting, and posts to Slack directly |

## How a change reaches the cluster

For the applications built from my own code:

1. A push to the app's repository runs GitHub Actions.
2. The workflow builds an image and publishes it to GHCR.
3. It commits the new image tag to this repository.
4. Argo CD applies the change.

Platform components are installed and upgraded with Helm, using the values in `platform/`.

## Secrets

Secrets are created directly in the cluster and are not stored here.

This is a personal setup. Addresses, names and storage assume my hardware, so borrow ideas rather than applying it as it is.

## License

[MIT](LICENSE)
