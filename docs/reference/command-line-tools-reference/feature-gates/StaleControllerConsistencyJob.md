# StaleControllerConsistencyJob

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/StaleControllerConsistencyJob/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/StaleControllerConsistencyJob/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables behavior within the Job controller to ensure that prior writes to
the API server are observed before proceeding with additional reconciliation for the same Job.
This is to prevent stale cache from causing incorrect or spurious updates to the Job.
