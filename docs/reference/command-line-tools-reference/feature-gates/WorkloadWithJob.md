# WorkloadWithJob

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/WorkloadWithJob/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/WorkloadWithJob/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables the Job controller to compile a Job's `.spec.scheduling` configuration into
[Workload](https://kubernetes.io/docs/concepts/workloads/workload-api/) and [PodGroup](https://kubernetes.io/docs/concepts/workloads/podgroup-api/) 
objects before it creates any Pods.
When `.spec.scheduling` is omitted, the Job defaults to the `Basic` scheduling policy. See
[Integrate with Workload APIs](https://kubernetes.io/docs/concepts/workloads/controllers/job#integrate-with-workload-apis)
for details.
