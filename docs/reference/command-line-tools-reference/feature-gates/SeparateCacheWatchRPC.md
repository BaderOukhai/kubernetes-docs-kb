# SeparateCacheWatchRPC

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/SeparateCacheWatchRPC/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/SeparateCacheWatchRPC/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Allows the API server watch cache to create a watch on a dedicated RPC.
This prevents watch cache from being starved by other watches.
