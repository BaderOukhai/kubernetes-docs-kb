# SeccompDefault

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/SeccompDefault/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/SeccompDefault/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables the use of `RuntimeDefault` as the default seccomp profile
for all workloads.
The seccomp profile is specified in the `securityContext` of a Pod and/or a Container.
