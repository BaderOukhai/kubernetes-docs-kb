# MemoryQoS

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/MemoryQoS/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/MemoryQoS/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable memory protection and usage throttling for Pods and containers using
the cgroup v2 memory controller. When `memoryThrottlingFactor` is set, the
`kubelet` sets `memory.high` for throttling on Burstable and BestEffort
containers. The `kubelet` optionally sets `memory.min` and `memory.low` for
tiered memory protection when `memoryReservationPolicy` is set to
`TieredReservation`. Feature requires both - feature gate enablement and
`kubelet` configuration setting.
