# CSIServiceAccountTokenSecrets

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/CSIServiceAccountTokenSecrets/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/CSIServiceAccountTokenSecrets/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables CSI drivers to opt-in for receiving service account tokens from kubelet
through the dedicated secrets field in NodePublishVolumeRequest instead of the volume_context field.
