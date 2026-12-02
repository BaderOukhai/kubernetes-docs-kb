# VolumeLimitScaling

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/VolumeLimitScaling/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/VolumeLimitScaling/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables volume limit scaling for CSI drivers. This allows scheduler to
co-ordinate better with cluster-autoscaler for storage limits.
See [Storage Limits](https://kubernetes.io/docs/concepts/storage/storage-limits/)
for more information.
