# KubeletEnsureSecretPulledImages

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/KubeletEnsureSecretPulledImages/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/KubeletEnsureSecretPulledImages/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Ensure that pods requesting an image are authorized to access the image
with the provided credentials when the image is already present on the node.
See [Ensure Image Pull Credential Verification](https://kubernetes.io/docs/concepts/containers/images#ensureimagepullcredentialverification).
