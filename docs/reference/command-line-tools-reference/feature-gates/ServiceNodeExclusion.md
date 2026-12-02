# ServiceNodeExclusion

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ServiceNodeExclusion/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ServiceNodeExclusion/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable the exclusion of nodes from load balancers created by a cloud provider.
A node is eligible for exclusion if labelled with "`node.kubernetes.io/exclude-from-external-load-balancers`".
