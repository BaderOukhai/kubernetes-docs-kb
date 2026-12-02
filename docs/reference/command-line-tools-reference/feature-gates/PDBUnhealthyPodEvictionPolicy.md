# PDBUnhealthyPodEvictionPolicy

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/PDBUnhealthyPodEvictionPolicy/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/PDBUnhealthyPodEvictionPolicy/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables the `unhealthyPodEvictionPolicy` field of a `PodDisruptionBudget`. This specifies
when unhealthy pods should be considered for eviction. Please see [Unhealthy Pod Eviction Policy](https://kubernetes.io/docs/tasks/run-application/configure-pdb/#unhealthy-pod-eviction-policy)
for more details.
