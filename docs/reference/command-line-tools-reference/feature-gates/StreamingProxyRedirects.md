# StreamingProxyRedirects

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/StreamingProxyRedirects/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/StreamingProxyRedirects/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Instructs the API server to intercept (and follow) redirects from the
backend (kubelet) for streaming requests. Examples of streaming requests include the `exec`,
`attach` and `port-forward` requests.
