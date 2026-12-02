# LocalStorageCapacityIsolationFSQuotaMonitoring

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/LocalStorageCapacityIsolationFSQuotaMonitoring/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/LocalStorageCapacityIsolationFSQuotaMonitoring/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

When `LocalStorageCapacityIsolation` 
is enabled for 
[local ephemeral storage](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/), 
the backing filesystem for [emptyDir volumes](https://kubernetes.io/docs/reference/storage/volume-types/#emptydir) supports project quotas,
and `UserNamespacesSupport` is enabled, 
project quotas are used to monitor `emptyDir` volume storage consumption rather than using filesystem walk, ensuring better performance and accuracy.
