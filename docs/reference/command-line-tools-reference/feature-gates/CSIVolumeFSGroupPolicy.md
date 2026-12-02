# CSIVolumeFSGroupPolicy

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/CSIVolumeFSGroupPolicy/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/CSIVolumeFSGroupPolicy/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Allows CSIDrivers to use the `fsGroupPolicy` field.
This field controls whether volumes created by a CSIDriver support volume ownership
and permission modifications when these volumes are mounted.
