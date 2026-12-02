# SupportNodePidsLimit

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/SupportNodePidsLimit/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/SupportNodePidsLimit/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable the support to limiting PIDs on the Node.  The parameter
`pid=<number>` in the `--system-reserved` and `--kube-reserved` options can be specified to
ensure that the specified number of process IDs will be reserved for the system as a whole and for
 Kubernetes system daemons respectively.
