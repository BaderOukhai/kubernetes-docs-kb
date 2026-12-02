# RemoteRequestHeaderUID

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/RemoteRequestHeaderUID/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/RemoteRequestHeaderUID/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable the API server to accept UIDs (user IDs) via request header authentication.
This will also make the `kube-apiserver`'s API aggregator add UIDs via standard headers when
forwarding requests to the servers serving the aggregated API.
