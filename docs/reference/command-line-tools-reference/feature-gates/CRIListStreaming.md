# CRIListStreaming

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/CRIListStreaming/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/CRIListStreaming/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable streaming RPCs for CRI list operations (`ListContainers`,
`ListPodSandbox`, `ListImages`). When enabled, the kubelet uses server-side
streaming RPCs (e.g., `StreamContainers`, `StreamPodSandboxes`) that allow the
container runtime to divide results across multiple response messages,
bypassing the 16 MiB gRPC message size limit. This allows listing containers
on nodes with thousands of containers without failures. If the container
runtime does not support streaming RPCs, the kubelet falls back to unary RPCs.
