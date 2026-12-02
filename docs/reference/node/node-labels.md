# Node Labels Populated By The Kubelet

> Source: [https://kubernetes.io/docs/reference/node/node-labels/](https://kubernetes.io/docs/reference/node/node-labels/) · Kubernetes v1.37 official docs (kubernetes/website) · type: reference

Kubernetes nodes come pre-populated
with a standard set of labels.

You can also set your own labels on nodes, either through the kubelet configuration or
using the Kubernetes API.

## Preset labels

The preset labels that Kubernetes sets on nodes are:

* [`kubernetes.io/arch`](https://kubernetes.io/docs/reference/labels-annotations-taints/#kubernetes-io-arch)
* [`kubernetes.io/hostname`](https://kubernetes.io/docs/reference/labels-annotations-taints/#kubernetesiohostname)
* [`kubernetes.io/os`](https://kubernetes.io/docs/reference/labels-annotations-taints/#kubernetes-io-os)
* [`node.kubernetes.io/instance-type`](https://kubernetes.io/docs/reference/labels-annotations-taints/#nodekubernetesioinstance-type)
  (if known to the kubelet &ndash; Kubernetes may not have this information to set the label)
* [`topology.kubernetes.io/region`](https://kubernetes.io/docs/reference/labels-annotations-taints/#topologykubernetesioregion)
  (if known to the kubelet &ndash; Kubernetes may not have this information to set the label)
* [`topology.kubernetes.io/zone`](https://kubernetes.io/docs/reference/labels-annotations-taints/#topologykubernetesiozone)
  (if known to the kubelet &ndash; Kubernetes may not have this information to set the label)

> **Note:**
> The value of these labels is cloud provider specific and is not guaranteed to be reliable.
> For example, the value of `kubernetes.io/hostname` may be the same as the node name in some environments
> and a different value in other environments.

## What's next

- See [Well-Known Labels, Annotations and Taints](https://kubernetes.io/docs/reference/labels-annotations-taints/) for a list of common labels.
- Learn how to [add a label to a node](https://kubernetes.io/docs/tasks/configure-pod-container/assign-pods-nodes/#add-a-label-to-a-node).
