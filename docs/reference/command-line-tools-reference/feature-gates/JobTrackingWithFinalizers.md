# JobTrackingWithFinalizers

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/JobTrackingWithFinalizers/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/JobTrackingWithFinalizers/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables tracking [Job](https://kubernetes.io/docs/concepts/workloads/controllers/job)
completions without relying on Pods remaining in the cluster indefinitely.
The Job controller uses Pod finalizers and a field in the Job status to keep
track of the finished Pods to count towards completion.
