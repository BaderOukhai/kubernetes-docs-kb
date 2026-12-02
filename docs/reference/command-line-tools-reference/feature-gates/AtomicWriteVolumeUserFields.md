# AtomicWriteVolumeUserFields

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/AtomicWriteVolumeUserFields/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/AtomicWriteVolumeUserFields/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

This feature gate exists in the Kubernetes API server and kubelet.

Used from the kube-apiserver, it allows users to set the `user` and `defaultUser` fields
across `configMap`, `secret`, `downwardAPI` and `projected` volumes.

In kubelet, if the `user` or `defaultUser` fields are specified for a volume,
it sets the owner UID of the volume's data files during file creation.
