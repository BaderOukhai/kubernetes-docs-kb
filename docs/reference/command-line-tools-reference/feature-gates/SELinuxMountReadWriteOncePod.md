# SELinuxMountReadWriteOncePod

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/SELinuxMountReadWriteOncePod/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/SELinuxMountReadWriteOncePod/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Speeds up container startup by allowing kubelet to mount volumes
for a Pod directly with the correct SELinux label instead of changing each file on the volumes
recursively. The initial implementation focused on ReadWriteOncePod volumes.
