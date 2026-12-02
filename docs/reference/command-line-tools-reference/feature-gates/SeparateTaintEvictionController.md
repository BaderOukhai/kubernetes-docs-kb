# SeparateTaintEvictionController

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/SeparateTaintEvictionController/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/SeparateTaintEvictionController/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables running the _taint based eviction_ controller,
that performs [Taint-based Evictions](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/#taint-based-evictions),
as a standalone controller (separate from the _node lifecycle_ controller).
