# CompositePodGroup

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/CompositePodGroup/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/CompositePodGroup/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable hierarchical gang scheduling for [CompositePodGroups](https://kubernetes.io/docs/concepts/workloads/compositepodgroup-api/) and PodGroups.

Enabling the `CompositePodGroup` feature gate requires that the `GenericWorkload` and `TopologyAwareWorkloadScheduling`
feature gates are enabled as well.
