# PodGroupPreemptionPolicy

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/PodGroupPreemptionPolicy/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/PodGroupPreemptionPolicy/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables the support for `PreemptionPolicy` field in [PodGroup API](https://kubernetes.io/docs/concepts/workloads/podgroup-api/) and [Workload API](https://kubernetes.io/docs/concepts/workloads/workload-api/).

When enabled, if a PodGroup has `PreemptionPolicy: Never` it will not perform workload aware preemption.
