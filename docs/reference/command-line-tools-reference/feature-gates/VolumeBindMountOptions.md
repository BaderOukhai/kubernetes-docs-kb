# VolumeBindMountOptions

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/VolumeBindMountOptions/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/VolumeBindMountOptions/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables setting bind mount options (`noexec`, `nodev`, `nosuid`) per container
volume mount using the `bindMountOptions` field in `volumeMounts`. When enabled,
the kubelet passes these options to the container runtime, which applies them as
Linux bind mount flags. The container runtime must support the `mount_options`
field in the CRI `Mount` message. This field has no effect on Windows nodes.
