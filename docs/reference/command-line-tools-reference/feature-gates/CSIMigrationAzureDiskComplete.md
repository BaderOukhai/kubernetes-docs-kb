# CSIMigrationAzureDiskComplete

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/CSIMigrationAzureDiskComplete/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/CSIMigrationAzureDiskComplete/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Stops registering the Azure-Disk in-tree
plugin in kubelet and volume controllers and enables shims and translation
logic to route volume operations from the Azure-Disk in-tree plugin to
AzureDisk CSI plugin. Requires CSIMigration and CSIMigrationAzureDisk feature
flags enabled and AzureDisk CSI plugin installed and configured on all nodes
in the cluster. This flag has been deprecated in favor of the
`InTreePluginAzureDiskUnregister` feature flag which prevents the registration
of in-tree AzureDisk plugin.
