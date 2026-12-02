# DelegateFSGroupToCSIDriver

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/DelegateFSGroupToCSIDriver/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/DelegateFSGroupToCSIDriver/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

If supported by the CSI driver, delegates the
role of applying `fsGroup` from a Pod's `securityContext` to the driver by
passing `fsGroup` through the NodeStageVolume and NodePublishVolume CSI calls.
