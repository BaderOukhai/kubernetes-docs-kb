# SELinuxMount

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/SELinuxMount/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/SELinuxMount/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Speeds up container startup by allowing kubelet to mount volumes
for a Pod directly with the correct SELinux label instead of changing each file on the volumes
recursively.
It widens the performance improvements behind the `SELinuxMountReadWriteOncePod`
feature gate by extending the implementation to all volumes.
