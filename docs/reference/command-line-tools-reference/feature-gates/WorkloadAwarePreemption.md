# WorkloadAwarePreemption

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/WorkloadAwarePreemption/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/WorkloadAwarePreemption/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables the support for [Workload-aware preemption](https://kubernetes.io/docs/concepts/scheduling-eviction/workload-aware-preemption/). This feature gate was removed in 1.37 and merged together with the `GenericWorkload` feature gate.

When enabled, if a PodGroup fails to schedule, the scheduler will use a workload-aware preemption
algorithm to select victims to preempt instead of the default pod preemption algorithm.
