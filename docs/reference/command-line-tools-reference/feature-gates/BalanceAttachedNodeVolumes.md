# BalanceAttachedNodeVolumes

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/BalanceAttachedNodeVolumes/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/BalanceAttachedNodeVolumes/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Include volume count on node to be considered for
balanced resource allocation while scheduling. A node which has closer CPU,
memory utilization, and volume count is favored by the scheduler while making decisions.
