# ClusterTrustBundle

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ClusterTrustBundle/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ClusterTrustBundle/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

This feature gate exists in the Kubernetes API server and the controller manager.

Used from the kube-apiserver, it enables ClusterTrustBundle support.

In the Kubernetes controller manager, it is used to control publishing of a ClusterTrustBundle
for the `kubernetes.io/kube-apiserver-serving` signer.
