# UserNamespacesPodSecurityStandards

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/UserNamespacesPodSecurityStandards/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/UserNamespacesPodSecurityStandards/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable Pod Security Standards policies relaxation for pods
that run with namespaces. You must set the value of this feature gate consistently across all nodes in
your cluster, and you must also enable `UserNamespacesSupport` to use this feature.

This feature gate is not part of Kubernetes v1.35 (and onwards) because,
for those versions of Kubernetes, all supported kubelet versions will fail to
create a pod if it requests a user namespace, but the node does not.
