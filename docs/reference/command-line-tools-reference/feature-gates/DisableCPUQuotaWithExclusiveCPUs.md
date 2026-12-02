# DisableCPUQuotaWithExclusiveCPUs

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/DisableCPUQuotaWithExclusiveCPUs/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/DisableCPUQuotaWithExclusiveCPUs/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

When the feature gate `DisableCPUQuotaWithExclusiveCPUs` is enabled (the default), then Kubernetes
does **not** enforce CPU quota for Pods that use the [Guaranteed](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/#guaranteed)
QoS class.

You can disable the `DisableCPUQuotaWithExclusiveCPUs` feature gate to restore the legacy behavior.
