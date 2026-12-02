# HugepageAwareEviction

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/HugepageAwareEviction/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/HugepageAwareEviction/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Subtracts hugepage capacity from `memory.available` so the kubelet's eviction
signal reflects actual regular-memory availability. Without this gate, hugepage
reservations inflate `AvailableBytes`, delaying eviction and causing OOM kills
on nodes with hugepages configured.
