# VolumeScheduling

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/VolumeScheduling/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/VolumeScheduling/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable volume topology aware scheduling and make the PersistentVolumeClaim
(PVC) binding aware of scheduling decisions. It also enables the usage of
[`local`](https://kubernetes.io/docs/reference/storage/volume-types/#local) volume type when used together with the
`PersistentLocalVolumes` feature gate.
