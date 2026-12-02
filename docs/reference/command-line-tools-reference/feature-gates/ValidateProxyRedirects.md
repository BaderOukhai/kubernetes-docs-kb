# ValidateProxyRedirects

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ValidateProxyRedirects/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ValidateProxyRedirects/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

This flag controls whether the API server should validate that redirects
are only followed to the same host. Only used if the `StreamingProxyRedirects` flag is enabled.
