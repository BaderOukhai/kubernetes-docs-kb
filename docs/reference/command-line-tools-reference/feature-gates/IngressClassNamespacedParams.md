# IngressClassNamespacedParams

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/IngressClassNamespacedParams/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/IngressClassNamespacedParams/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Allow namespace-scoped parameters reference in
`IngressClass` resource. This feature adds two fields - `Scope` and `Namespace`
to `IngressClass.spec.parameters`.
