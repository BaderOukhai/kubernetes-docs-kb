# JobReadyPods

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/JobReadyPods/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/JobReadyPods/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables tracking the number of Pods that have a `Ready`
[condition](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-conditions).
The count of `Ready` pods is recorded in the
[status](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/job-v1/#JobStatus)
of a [Job](https://kubernetes.io/docs/concepts/workloads/controllers/job) status.
