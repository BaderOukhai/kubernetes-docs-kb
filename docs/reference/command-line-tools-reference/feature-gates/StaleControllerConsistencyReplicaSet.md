# StaleControllerConsistencyReplicaSet

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/StaleControllerConsistencyReplicaSet/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/StaleControllerConsistencyReplicaSet/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables behavior within the ReplicaSet controller to ensure that prior writes to
the API server are observed before proceeding with additional reconciliation for the same ReplicaSet.
This is to prevent stale cache from causing incorrect or spurious updates to the ReplicaSet.
