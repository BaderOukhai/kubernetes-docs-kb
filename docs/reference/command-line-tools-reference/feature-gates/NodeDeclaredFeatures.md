# NodeDeclaredFeatures

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/NodeDeclaredFeatures/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/NodeDeclaredFeatures/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables Nodes to report supported features via their `.status`. This enables the
scheduler and admission controller to prevent operations on nodes lacking features
required by the Pod. See [Node Declared Features](https://kubernetes.io/docs/concepts/scheduling-eviction/node-declared-features/).
