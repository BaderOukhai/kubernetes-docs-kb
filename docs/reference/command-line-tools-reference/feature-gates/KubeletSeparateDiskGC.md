# KubeletSeparateDiskGC

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/KubeletSeparateDiskGC/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/KubeletSeparateDiskGC/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

The split image filesystem feature enables kubelet to perform garbage collection
of images (read-only layers) and/or containers (writeable layers) deployed on
separate filesystems.
