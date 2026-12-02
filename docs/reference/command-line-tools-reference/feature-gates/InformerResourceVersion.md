# InformerResourceVersion

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/InformerResourceVersion/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/InformerResourceVersion/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Allow clients to use the `LastSyncResourceVersion()` call on informers, enabling
them to perform actions based on the current resource version. When disabled,
`LastSyncResourceVersion()` succeeds but returns an empty string. Used by
kube-controller-manager for StorageVersionMigration.
