# NodeOutOfServiceVolumeDetach

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/NodeOutOfServiceVolumeDetach/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/NodeOutOfServiceVolumeDetach/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

When a Node is marked out-of-service using the
`node.kubernetes.io/out-of-service` taint, Pods on the node will be forcefully deleted
 if they can not tolerate this taint, and the volume detach operations for Pods terminating
 on the node will happen immediately. The deleted Pods can recover quickly on different nodes.
