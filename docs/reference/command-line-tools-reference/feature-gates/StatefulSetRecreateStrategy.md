# StatefulSetRecreateStrategy

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/StatefulSetRecreateStrategy/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/StatefulSetRecreateStrategy/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables the `Recreate` update strategy for StatefulSets, which deletes all of a
StatefulSet's Pods before creating new Pods that reflect modifications made to the
StatefulSet's `.spec.template`. See
[Recreate](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#recreate) for details.
