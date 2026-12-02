# H2CContainerProbe

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/H2CContainerProbe/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/H2CContainerProbe/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables HTTP/2 cleartext (h2c) support for HTTP container probes. When enabled,
you can add the `protocol` field to the `httpGet` field in HTTP probes. Setting
`protocol: HTTP2` on a liveness, readiness, or startup probe causes the `kubelet` to
probe over h2c instead of HTTP/1.1.
See [Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#use-h2c-with-http-probes).
