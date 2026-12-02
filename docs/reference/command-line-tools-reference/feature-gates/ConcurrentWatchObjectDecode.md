# ConcurrentWatchObjectDecode

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ConcurrentWatchObjectDecode/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ConcurrentWatchObjectDecode/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable concurrent watch object decoding. This is to avoid starving the API server's
watch cache when a conversion webhook is installed.
