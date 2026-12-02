# GRPCContainerProbeTLS

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/GRPCContainerProbeTLS/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/GRPCContainerProbeTLS/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables TLS support for gRPC container probes. When enabled,
you can add the `mode` field to the `grpc` field in gRPC probes. Setting
`mode: TLS` on a liveness, readiness, or startup probe causes the kubelet
to connect over TLS (with `InsecureSkipVerify`).
See [Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#grpc-probe-tls).
