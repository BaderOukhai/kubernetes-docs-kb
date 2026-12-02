# Kubernetes — carte générale de la documentation officielle

> Kubernetes v1.37 · instantané de kubernetes/website du 2026-12-01 (commit 0458d99). Généré, ne pas modifier à la main.

Vue d'ensemble : les sections et leurs sous-parties, avec le nombre de pages. Pour la liste complète des pages d'une section (avec descriptions), ouvrir `maps/<section>.md`.

## Concepts — `maps/concepts.md` (189 pages)

Comprendre : ce que sont les objets et mécanismes, et pourquoi ils existent.

- **Overview** — `docs/concepts/overview/` (15 pages) — Kubernetes is a portable, extensible, open source platform for managing containerized workloads and services that facilitate both…
  - sous-dossiers : Objects In Kubernetes (11)
- **Cluster Architecture** — `docs/concepts/architecture/` (10 pages) — The architectural concepts behind Kubernetes.
- **Containers** — `docs/concepts/containers/` (6 pages) — Technology for packaging an application along with its runtime dependencies.
- **Workloads** — `docs/concepts/workloads/` (39 pages) — Understand Pods, the smallest deployable compute object in Kubernetes, and the higher-level abstractions that help you to run them.
  - sous-dossiers : Pods (16) · Workload Management (9) · Workload API (5) · PodGroup API (2) · CompositePodGroup API (2) · autoscaling (2)
- **Services, Load Balancing, and Networking** — `docs/concepts/services-networking/` (13 pages) — Concepts and resources behind networking in Kubernetes.
- **Storage** — `docs/concepts/storage/` (17 pages) — Ways to provide both long-term and temporary storage to Pods in your cluster.
- **Configuration** — `docs/concepts/configuration/` (6 pages) — Configuration mechanisms within Kubernetes.
- **Security** — `docs/concepts/security/` (19 pages) — Concepts for keeping your cloud-native workload secure.
  - sous-dossiers : hardening-guide (3)
- **Policies** — `docs/concepts/policy/` (4 pages) — Manage security and best-practices with policies.
- **Scheduling, Preemption and Eviction** — `docs/concepts/scheduling-eviction/` (19 pages)
- **Resource Management** — `docs/concepts/resource-management/` (10 pages) — How Kubernetes represents, requests, allocates, and constrains the resources that workloads consume.
  - sous-dossiers : Dynamic Resource Allocation (6)
- **Cluster Administration** — `docs/concepts/cluster-administration/` (19 pages) — Lower-level detail relevant to creating or administering a Kubernetes cluster.
- **Windows in Kubernetes** — `docs/concepts/windows/` (3 pages) — Kubernetes supports nodes that run Microsoft Windows.
- **Extending Kubernetes** — `docs/concepts/extend-kubernetes/` (8 pages) — Different ways to change the behavior of your Kubernetes cluster.
  - sous-dossiers : Extending the Kubernetes API (3) · Compute, Storage, and Networking Extensions (3)

## Tasks — `maps/tasks.md` (214 pages)

Faire : procédures pas à pas pour une opération précise.

- **Install Tools** — `docs/tasks/tools/` (4 pages) — Set up Kubernetes tools on your computer.
- **Administer a Cluster** — `docs/tasks/administer-cluster/` (71 pages) — Learn common tasks for administering a cluster.
  - sous-dossiers : Administration with kubeadm (9) · Migrating from dockershim (6) · Manage Memory, CPU, and API Resources (7) · Install a Network Policy Provider (5)
- **Configure Pods and Containers** — `docs/tasks/configure-pod-container/` (36 pages) — Perform common configuration tasks for Pods and containers.
  - sous-dossiers : Assign Devices to Pods and Containers (4)
- **Monitoring, Logging, and Debugging** — `docs/tasks/debug/` (22 pages) — Set up monitoring and logging to troubleshoot a cluster, or debug a containerized application.
  - sous-dossiers : Troubleshooting Applications (8) · Troubleshooting Clusters (11) · Logging in Kubernetes (1) · Monitoring in Kubernetes (1)
- **Manage Kubernetes Objects** — `docs/tasks/manage-kubernetes-objects/` (7 pages) — Declarative and imperative paradigms for interacting with the Kubernetes API.
- **Managing Secrets** — `docs/tasks/configmap-secret/` (4 pages) — Managing confidential settings data using Secrets.
- **Inject Data Into Applications** — `docs/tasks/inject-data-application/` (8 pages) — Specify configuration and other data for the Pods that run your workload.
- **Run Applications** — `docs/tasks/run-application/` (12 pages) — Run and manage both stateless and stateful applications.
- **Run Jobs** — `docs/tasks/job/` (8 pages) — Run Jobs using parallel processing.
- **Access Applications in a Cluster** — `docs/tasks/access-application-cluster/` (13 pages) — Configure load balancing, port forwarding, or setup firewall or DNS configurations to access applications in a cluster.
- **Extend Kubernetes** — `docs/tasks/extend-kubernetes/` (10 pages) — Understand advanced ways to adapt your Kubernetes cluster to the needs of your work environment.
  - sous-dossiers : Use Custom Resources (3)
- **TLS** — `docs/tasks/tls/` (5 pages) — Understand how to protect traffic within your cluster using Transport Layer Security (TLS).
- **Manage Cluster Daemons** — `docs/tasks/manage-daemon/` (5 pages) — Perform common tasks for managing a DaemonSet, such as performing a rolling update.
- **Networking** — `docs/tasks/network/` (5 pages) — Learn how to configure networking for your cluster.
- **extend-kubectl** — `docs/tasks/extend-kubectl/` (1 pages)
- **manage-gpus** — `docs/tasks/manage-gpus/` (1 pages)
- **manage-hugepages** — `docs/tasks/manage-hugepages/` (1 pages)

## Tutorials — `maps/tutorials.md` (45 pages)

Apprendre en construisant : parcours complets de bout en bout.

- `docs/tutorials/hello-minikube.md` — Hello Minikube
- **Learn Kubernetes Basics** — `docs/tutorials/kubernetes-basics/` (13 pages)
  - sous-dossiers : Create a Cluster (2) · Deploy an App (2) · Explore Your App (2) · Expose Your App Publicly (2) · Scale Your App (2) · Update Your App (2)
- **Configuration** — `docs/tutorials/configuration/` (5 pages)
- **Security** — `docs/tutorials/security/` (5 pages)
- **Stateless Applications** — `docs/tutorials/stateless-application/` (4 pages)
- **Stateful Applications** — `docs/tutorials/stateful-application/` (5 pages)
- **Cluster Management** — `docs/tutorials/cluster-management/` (7 pages)
- **Services** — `docs/tutorials/services/` (4 pages)

## Getting started / Setup — `maps/setup.md` (22 pages)

Installer un cluster (apprentissage ou production).

- **Learning environment** — `docs/setup/learning-environment/` (1 pages)
- **Production environment** — `docs/setup/production-environment/` (14 pages) — Create a production-quality Kubernetes cluster
  - sous-dossiers : Installing Kubernetes with deployment tools (11)
- **Best practices** — `docs/setup/best-practices/` (6 pages)

## Reference — `maps/reference.md` (1038 pages)

Exact : champs d'API, options de kubectl et des binaires, labels, ports, glossaire.

- `docs/reference/deprecation-policy.md` — Kubernetes Deprecation Policy
- **API Overview** — `docs/reference/using-api/` (8 pages)
- **API Access Control** — `docs/reference/access-authn-authz/` (19 pages)
- **Well-Known Labels, Annotations and Taints** — `docs/reference/labels-annotations-taints/` (2 pages)
- **Kubernetes API** — `docs/reference/kubernetes-api/` (162 pages)
  - sous-dossiers : Admissionregistration (7) · Apiextensions (2) · Apiregistration (2) · Apiserverinternal (2) · Apps (6) · Autoscaling (2) · Batch (3) · Certificates (4) · Coordination (3) · Discovery (2) · Events (2) · Core (17) · Flowcontrol (3) · Lifecycle (3) · Networking (6) · Node (2) · Policy (2) · Rbac (5) · Resource (7) · Scheduling (5) · Storage (7) · Storagemigration (2) · Definitions (66)
- **Instrumentation** — `docs/reference/instrumentation/` (8 pages)
- **Kubernetes Issues and Security** — `docs/reference/issues-security/` (4 pages)
- **Node Reference Information** — `docs/reference/node/` (18 pages)
- **Networking Reference** — `docs/reference/networking/` (4 pages)
- **Storage Reference** — `docs/reference/storage/` (2 pages)
- **Setup tools** — `docs/reference/setup-tools/` (153 pages)
- **Encodings** — `docs/reference/encodings/` (2 pages)
- **Command line tool (kubectl)** — `docs/reference/kubectl/` (120 pages)
- **Component tools** — `docs/reference/command-line-tools-reference/` (498 pages)
- **Debug cluster** — `docs/reference/debug-cluster/` (2 pages)
- **Configuration APIs** — `docs/reference/config-api/` (23 pages)
- **External APIs** — `docs/reference/external-api/` (5 pages)
- **Kubelet APIs** — `docs/reference/kubelet-api/` (2 pages)
- **Scheduling** — `docs/reference/scheduling/` (3 pages)
- **Other Tools** — `docs/reference/tools/` (1 pages)

## Contribute — `maps/contribute.md` (44 pages)

Contribuer au site kubernetes.io lui-même (à ignorer sauf question à ce sujet).

- `docs/contribute/docs.md` — Contribute to Kubernetes Documentation
- `docs/contribute/suggesting-improvements.md` — Suggesting content improvements
- `docs/contribute/localization.md` — Localizing Kubernetes documentation
- `docs/contribute/advanced.md` — Advanced contributing
- `docs/contribute/analytics.md` — Viewing Site Analytics
- **Contributing to Kubernetes blogs** — `docs/contribute/blog/` (6 pages)
- **Contributing new content** — `docs/contribute/new-content/` (5 pages)
- **Reviewing changes** — `docs/contribute/review/` (3 pages)
- **Participating in SIG Docs** — `docs/contribute/participate/` (4 pages)
- **Updating Reference Documentation** — `docs/contribute/generate-ref-docs/` (10 pages)
- **Documentation style overview** — `docs/contribute/style/` (10 pages)
  - sous-dossiers : Custom Hugo Shortcodes (3)

## Points d'entrée utiles

- Vue d'ensemble de l'architecture : `docs/concepts/overview/components.md`, `docs/concepts/architecture/_index.md`
- Objets de base : `docs/concepts/workloads/pods/_index.md`, `docs/concepts/workloads/controllers/deployment.md`, `docs/concepts/services-networking/service.md`
- Stockage : `docs/concepts/storage/persistent-volumes.md`, `docs/concepts/storage/storage-classes.md`
- Namespaces : `docs/concepts/overview/working-with-objects/namespaces.md`
- Aide-mémoire kubectl : `docs/reference/kubectl/quick-reference.md`
- Glossaire complet : `GLOSSARY.md`
