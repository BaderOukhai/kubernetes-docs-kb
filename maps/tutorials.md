# Carte détaillée : Tutorials

> Généré depuis kubernetes/website (0458d99, 2026-12-01) · Kubernetes v1.37. Ne pas modifier à la main.

Apprendre en construisant : parcours complets de bout en bout.

Chaque ligne : chemin de la page dans la base — titre — description officielle.

- `docs/tutorials/_index.md` — **Tutorials** (page d'accueil de la section)
- `docs/tutorials/hello-minikube.md` — **Hello Minikube**
- **Learn Kubernetes Basics** (`docs/tutorials/kubernetes-basics/_index.md`, 13 pages)
  - **Create a Cluster** (`docs/tutorials/kubernetes-basics/create-cluster/_index.md`, 2 pages)
    - `docs/tutorials/kubernetes-basics/create-cluster/cluster-intro.md` — **Using Minikube to Create a Cluster**
  - **Deploy an App** (`docs/tutorials/kubernetes-basics/deploy-app/_index.md`, 2 pages)
    - `docs/tutorials/kubernetes-basics/deploy-app/deploy-intro.md` — **Using kubectl to Create a Deployment**
  - **Explore Your App** (`docs/tutorials/kubernetes-basics/explore/_index.md`, 2 pages)
    - `docs/tutorials/kubernetes-basics/explore/explore-intro.md` — **Viewing Pods and Nodes**
  - **Expose Your App Publicly** (`docs/tutorials/kubernetes-basics/expose/_index.md`, 2 pages)
    - `docs/tutorials/kubernetes-basics/expose/expose-intro.md` — **Using a Service to Expose Your App**
  - **Scale Your App** (`docs/tutorials/kubernetes-basics/scale/_index.md`, 2 pages)
    - `docs/tutorials/kubernetes-basics/scale/scale-intro.md` — **Running Multiple Instances of Your App**
  - **Update Your App** (`docs/tutorials/kubernetes-basics/update/_index.md`, 2 pages)
    - `docs/tutorials/kubernetes-basics/update/update-intro.md` — **Performing a Rolling Update**
- **Configuration** (`docs/tutorials/configuration/_index.md`, 5 pages)
  - `docs/tutorials/configuration/updating-configuration-via-a-configmap.md` — **Updating Configuration via a ConfigMap**
  - `docs/tutorials/configuration/configure-redis-using-configmap.md` — **Configuring Redis using a ConfigMap**
  - `docs/tutorials/configuration/pod-sidecar-containers.md` — **Adopting Sidecar Containers**
  - `docs/tutorials/configuration/configure-persistent-volume-storage.md` — **Configure a Pod to Use a PersistentVolume for Storage**
- **Security** (`docs/tutorials/security/_index.md`, 5 pages)
  - `docs/tutorials/security/cluster-level-pss.md` — **Apply Pod Security Standards at the Cluster Level**
  - `docs/tutorials/security/ns-level-pss.md` — **Apply Pod Security Standards at the Namespace Level**
  - `docs/tutorials/security/apparmor.md` — **Restrict a Container's Access to Resources with AppArmor**
  - `docs/tutorials/security/seccomp.md` — **Restrict a Container's Syscalls with seccomp**
- **Stateless Applications** (`docs/tutorials/stateless-application/_index.md`, 4 pages)
  - `docs/tutorials/stateless-application/canary-deployment.md` — **Deploy a Release Using a Canary Deployment**
  - `docs/tutorials/stateless-application/expose-external-ip-address.md` — **Exposing an External IP Address to Access an Application in a Cluster**
  - `docs/tutorials/stateless-application/guestbook.md` — **Example: Deploying PHP Guestbook application with Redis**
- **Stateful Applications** (`docs/tutorials/stateful-application/_index.md`, 5 pages)
  - `docs/tutorials/stateful-application/basic-stateful-set.md` — **StatefulSet Basics**
  - `docs/tutorials/stateful-application/mysql-wordpress-persistent-volume.md` — **Example: Deploying WordPress and MySQL with Persistent Volumes**
  - `docs/tutorials/stateful-application/cassandra.md` — **Example: Deploying Cassandra with a StatefulSet**
  - `docs/tutorials/stateful-application/zookeeper.md` — **Running ZooKeeper, A Distributed System Coordinator**
- **Cluster Management** (`docs/tutorials/cluster-management/_index.md`, 7 pages)
  - `docs/tutorials/cluster-management/kubelet-standalone.md` — **Running Kubelet in Standalone Mode**
  - `docs/tutorials/cluster-management/provision-swap-memory.md` — **Configuring swap memory on Kubernetes nodes**
  - `docs/tutorials/cluster-management/use-pod-level-resource-managers.md` — **Use Pod-Level Resources with kubelet Resource Managers**
  - `docs/tutorials/cluster-management/install-use-dra.md` — **Install Drivers and Allocate Devices with DRA**
  - `docs/tutorials/cluster-management/admission-policies.md` — **Explore Validating and Mutating Admission Policies** — Use declarative admission policies to validate or mutate resources at admission time using Common Expression Language (CEL).
  - `docs/tutorials/cluster-management/namespaces-walkthrough.md` — **Namespaces Walkthrough**
- **Services** (`docs/tutorials/services/_index.md`, 4 pages)
  - `docs/tutorials/services/connect-applications-service.md` — **Connecting Applications with Services**
  - `docs/tutorials/services/source-ip.md` — **Using Source IP**
  - `docs/tutorials/services/pods-and-endpoint-termination-flow.md` — **Explore Termination Behavior for Pods And Their Endpoints**
