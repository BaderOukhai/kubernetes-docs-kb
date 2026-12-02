# BtreeWatchCache

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/BtreeWatchCache/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/BtreeWatchCache/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

When enabled, the API server will replace the legacy HashMap-based _watch cache_
with a BTree-based implementation. This replacement may bring performance improvements.
