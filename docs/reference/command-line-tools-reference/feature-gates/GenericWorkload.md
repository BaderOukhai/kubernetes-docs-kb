# GenericWorkload

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/GenericWorkload/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/GenericWorkload/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables support for the [Workload API](https://kubernetes.io/docs/concepts/workloads/workload-api/) and [PodGroup API](https://kubernetes.io/docs/concepts/workloads/podgroup-api/) to express scheduling requirements at the workload level.

When enabled, Pods can reference a specific PodGroup to influence the way that they are scheduled. Starting in Kubernetes v1.37, this feature gate also encompasses [gang scheduling](https://kubernetes.io/docs/concepts/scheduling-eviction/gang-scheduling/), and [workload-aware preemption](https://kubernetes.io/docs/concepts/scheduling-eviction/workload-aware-preemption/).
