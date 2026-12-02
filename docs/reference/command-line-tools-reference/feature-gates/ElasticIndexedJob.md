# ElasticIndexedJob

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ElasticIndexedJob/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ElasticIndexedJob/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables Indexed Jobs to be scaled up or down by mutating both
`spec.completions` and `spec.parallelism` together such that `spec.completions == spec.parallelism`.
See docs on [elastic Indexed Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job#elastic-indexed-jobs)
for more details.
