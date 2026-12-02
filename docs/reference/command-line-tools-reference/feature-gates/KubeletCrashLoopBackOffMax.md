# KubeletCrashLoopBackOffMax

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/KubeletCrashLoopBackOffMax/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/KubeletCrashLoopBackOffMax/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables support for configurable per-node backoff maximums for restarting
containers in the `CrashLoopBackOff` state.
For more details, check the `crashLoopBackOff.maxContainerRestartPeriod` field in the
[kubelet config file](https://kubernetes.io/docs/reference/config-api/kubelet-config.v1beta1/).
