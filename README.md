# Portfolio App | Kubernetes Helm Chart

A lightweight **NGINX application packaged as a Helm chart**, prepared for deployment to Kubernetes on AWS EKS. This repository provides reusable chart templates and environment-specific values for `dev`, `test`, and `prod`. It is part of a wider infrastructure and GitOps portfolio.

> **Status:** The Helm chart has been linted and rendered successfully for the development configuration. Argo CD integration is **planned**, not yet completed. The environment values files exist, but this does not imply that all three environments have been deployed or tested.

## Repository structure

```text
portfolio-app/
├── .gitignore
├── .helmignore
├── Chart.yaml
├── templates/
│   ├── _helpers.tpl
│   ├── deployment.yaml
│   └── service.yaml
├── values.yaml
├── values-dev.yaml
├── values-test.yaml
├── values-prod.yaml
├── cluster-addons/
│   └── cluster-autoscaler-values.yaml
└── monitoring-values.yaml
```

| Path | Purpose |
| --- | --- |
| `Chart.yaml` | Chart metadata and version. |
| `templates/` | Templates for the NGINX Deployment and ClusterIP Service. |
| `values.yaml` | Default chart configuration. |
| `values-dev.yaml` | Development overrides. |
| `values-test.yaml` | Test environment overrides. |
| `values-prod.yaml` | Production environment overrides. |
| `cluster-addons/cluster-autoscaler-values.yaml` | Temporary home for Cluster Autoscaler custom values; see migration note below. |
| `monitoring-values.yaml` | Temporary home for monitoring stack custom values; see migration note below. |

Downloaded copies of upstream charts and upstream reference values are deliberately not committed. The custom values files are retained.

## Prerequisites

- Helm installed locally.
- Optional for cluster deployment: a Kubernetes cluster, `kubectl` access, and a suitable namespace.

## Validate locally (no cluster required)

Run from the repository root:

```bash
helm lint . -f values-dev.yaml

helm template portfolio-app . \
  --namespace portfolio \
  -f values-dev.yaml
```

To check the other environment configurations:

```bash
helm lint . -f values-test.yaml
helm lint . -f values-prod.yaml
```

**Validation recorded:** The development chart passed `helm lint` with zero failed charts and rendered a Deployment and Service. The rendered development configuration included one NGINX replica, the `nginx:alpine` image, and a ClusterIP Service on port 80. These checks do **not** establish that a cluster deployment succeeded.

## Manual Helm deployment (reference only)

Before the GitOps migration, a manual installation can be performed against an appropriately configured Kubernetes cluster:

```bash
kubectl create namespace portfolio --dry-run=client -o yaml | kubectl apply -f -

helm upgrade --install portfolio-app . \
  --namespace portfolio \
  -f values-dev.yaml
```

Confirm the active Kubernetes context before deploying. **Do not deploy the same application through manual Helm and Argo CD simultaneously**, since that creates competing ownership of the resources.

## GitOps migration plan

This repository will become the **application source repository** for Argo CD. The separate `platform-gitops` project is intended to hold Argo CD bootstrap and Application/AppProject definitions.

The proposed first Argo CD Application will:

- Pull the Helm chart from this repository's `main` branch, from the repository root (`path: .`).
- Render the chart using `values-dev.yaml`.
- Deploy to the `portfolio` namespace of the selected Kubernetes cluster.
- Manage application reconciliation through Argo CD rather than manual Helm upgrades.

**Planned maintenance change: move platform add-on configuration out of this application repository.**

| Current location in `portfolio-app` | Planned future owner | Status |
| --- | --- | --- |
| `cluster-addons/cluster-autoscaler-values.yaml` | `platform-gitops` | Pending migration |
| `monitoring-values.yaml` | `platform-gitops` | Pending migration |

These files are currently kept here to preserve the values used in earlier manual deployment tests. They are **not application workload configuration**. When platform add-ons are onboarded into GitOps, move their values to `platform-gitops`, update the corresponding chart sources and value file references, and only then remove the originals. Avoid introducing two active controllers for the same resources.

### Versioning decisions

- **Cluster Autoscaler:** selected Helm chart `9.51.0` (application `1.33.0`) for the previously tested EKS Kubernetes 1.33 environment. The remote chart was successfully retrieved and rendered with custom values. Its EKS IAM service-account role annotation is provided separately from the Terraform output during deployment, not by the offline render test.
- **Monitoring:** `kube-prometheus-stack` has previously been installed successfully, but the exact version used was **not recorded**. Select, validate, and pin a specific chart version before treating a new installation as reproducible.
- **Argo CD:** initial chart selection `10.20.12`; GitOps onboarding is still pending.

## Related repositories

- `client-a-infrastructure`: client-specific Terraform deployments and operational documentation.
- `terraform-aws-eks-platform-modules`: reusable infrastructure modules.
- `platform-gitops`: planned GitOps control repository.

## Notes

- Do not commit secrets, credentials, kubeconfig files, or Terraform state.
- The Helm chart and IaC repositories have separate responsibilities. The chart does not provision AWS infrastructure.
- This README describes the configuration and tests completed so far, and marks future architectural changes as planned rather than implemented.

## References

- [Helm chart rendering documentation](https://helm.sh/docs/v3/helm/helm_template/)
- [Argo CD Helm integration documentation](https://argo-cd.readthedocs.io/en/stable/user-guide/helm/)
