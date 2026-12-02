# StaleControllerConsistencyStatefulSet

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/StaleControllerConsistencyStatefulSet/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/StaleControllerConsistencyStatefulSet/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables behavior within the StatefulSet controller to ensure that prior writes to
the API server are observed before proceeding with additional reconciliation for the same StatefulSet.
This is to prevent stale cache from causing incorrect or spurious updates to the StatefulSet.
