# ReduceDefaultCrashLoopBackOffDecay

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ReduceDefaultCrashLoopBackOffDecay/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ReduceDefaultCrashLoopBackOffDecay/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enabled reduction of both the initial delay and the maximum delay accrued
between container restarts for a node for containers in `CrashLoopBackOff`
across the cluster to `1s` initial delay and `60s` maximum delay.
