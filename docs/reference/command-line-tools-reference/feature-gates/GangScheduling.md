# GangScheduling

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/GangScheduling/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/GangScheduling/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables the GangScheduling plugin in kube-scheduler, which implements "all-or-nothing"
scheduling algorithm. The [Workload API](https://kubernetes.io/docs/concepts/workloads/workload-api/) is used
to express the requirements.

This feature gate was removed in 1.37 and merged together with the `GenericWorkload` feature gate.
