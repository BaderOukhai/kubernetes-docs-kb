# Carte détaillée : Getting started / Setup

> Généré depuis kubernetes/website (0458d99, 2026-12-01) · Kubernetes v1.37. Ne pas modifier à la main.

Installer un cluster (apprentissage ou production).

Chaque ligne : chemin de la page dans la base — titre — description officielle.

- `docs/setup/_index.md` — **Getting started** (page d'accueil de la section)
- **Learning environment** (`docs/setup/learning-environment/_index.md`, 1 pages)
- **Production environment** (`docs/setup/production-environment/_index.md`, 14 pages) — Create a production-quality Kubernetes cluster
  - `docs/setup/production-environment/container-runtimes.md` — **Container Runtimes**
  - **Installing Kubernetes with deployment tools** (`docs/setup/production-environment/tools/_index.md`, 11 pages)
    - **Bootstrapping clusters with kubeadm** (`docs/setup/production-environment/tools/kubeadm/_index.md`, 10 pages)
      - `docs/setup/production-environment/tools/kubeadm/install-kubeadm.md` — **Installing kubeadm**
      - `docs/setup/production-environment/tools/kubeadm/troubleshooting-kubeadm.md` — **Troubleshooting kubeadm**
      - `docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm.md` — **Creating a cluster with kubeadm**
      - `docs/setup/production-environment/tools/kubeadm/control-plane-flags.md` — **Customizing components with the kubeadm API**
      - `docs/setup/production-environment/tools/kubeadm/ha-topology.md` — **Options for Highly Available Topology**
      - `docs/setup/production-environment/tools/kubeadm/high-availability.md` — **Creating Highly Available Clusters with kubeadm**
      - `docs/setup/production-environment/tools/kubeadm/setup-ha-etcd-with-kubeadm.md` — **Set up a High Availability etcd Cluster with kubeadm**
      - `docs/setup/production-environment/tools/kubeadm/kubelet-integration.md` — **Configuring each kubelet in your cluster using kubeadm**
      - `docs/setup/production-environment/tools/kubeadm/dual-stack-support.md` — **Dual-stack support with kubeadm**
  - `docs/setup/production-environment/turnkey-solutions.md` — **Turnkey Cloud Solutions**
- **Best practices** (`docs/setup/best-practices/_index.md`, 6 pages)
  - `docs/setup/best-practices/cluster-large.md` — **Considerations for large clusters**
  - `docs/setup/best-practices/multiple-zones.md` — **Running in multiple zones**
  - `docs/setup/best-practices/node-conformance.md` — **Validate node setup**
  - `docs/setup/best-practices/enforcing-pod-security-standards.md` — **Enforcing Pod Security Standards**
  - `docs/setup/best-practices/certificates.md` — **PKI certificates and requirements**
