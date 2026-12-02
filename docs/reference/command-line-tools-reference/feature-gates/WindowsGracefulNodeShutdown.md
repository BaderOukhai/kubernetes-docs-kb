# WindowsGracefulNodeShutdown

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/WindowsGracefulNodeShutdown/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/WindowsGracefulNodeShutdown/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables support for windows node graceful shutdown in kubelet.
During a system shutdown, kubelet will attempt to detect the shutdown event
and gracefully terminate pods running on the node. See
[Graceful Node Shutdown](https://kubernetes.io/docs/concepts/cluster-administration/node-shutdown/#graceful-node-shutdown)
for more details.
