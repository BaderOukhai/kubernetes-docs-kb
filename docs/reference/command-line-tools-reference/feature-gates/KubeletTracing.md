# KubeletTracing

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/KubeletTracing/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/KubeletTracing/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Add support for distributed tracing in the kubelet.
When enabled, kubelet CRI interface and authenticated http servers are instrumented to generate
OpenTelemetry trace spans.
See [Traces for Kubernetes System Components](https://kubernetes.io/docs/concepts/cluster-administration/system-traces) for more details.
