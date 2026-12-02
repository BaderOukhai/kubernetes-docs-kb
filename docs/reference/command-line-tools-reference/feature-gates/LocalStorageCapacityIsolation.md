# LocalStorageCapacityIsolation

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/LocalStorageCapacityIsolation/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/LocalStorageCapacityIsolation/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable the consumption of
[local ephemeral storage](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
and also the `sizeLimit` property of an
[emptyDir volume](https://kubernetes.io/docs/reference/storage/volume-types/#emptydir).
