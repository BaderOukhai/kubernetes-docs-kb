# SidecarContainers

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/SidecarContainers/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/SidecarContainers/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Allow setting the `restartPolicy` of an init container to
`Always` so that the container becomes a sidecar container (restartable init containers).
See [Sidecar containers and restartPolicy](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)
for more details.
