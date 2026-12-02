# AggregatedDiscoveryEndpoint

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/AggregatedDiscoveryEndpoint/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/AggregatedDiscoveryEndpoint/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable a single HTTP endpoint `/discovery/<version>` which
supports native HTTP caching with ETags containing all APIResources known to the API server.
