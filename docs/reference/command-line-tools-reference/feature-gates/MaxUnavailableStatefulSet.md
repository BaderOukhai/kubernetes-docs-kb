# MaxUnavailableStatefulSet

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/MaxUnavailableStatefulSet/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/MaxUnavailableStatefulSet/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables setting the `maxUnavailable` field for the
[rolling update strategy](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#rolling-updates)
of a StatefulSet. The field specifies the maximum number of Pods
that can be unavailable during the update.
