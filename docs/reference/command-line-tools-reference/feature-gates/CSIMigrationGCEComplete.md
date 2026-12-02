# CSIMigrationGCEComplete

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/CSIMigrationGCEComplete/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/CSIMigrationGCEComplete/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Stops registering the GCE-PD in-tree plugin in
kubelet and volume controllers and enables shims and translation logic to
route volume operations from the GCE-PD in-tree plugin to PD CSI plugin.
Requires CSIMigration and CSIMigrationGCE feature flags enabled and PD CSI
plugin installed and configured on all nodes in the cluster. This flag has
been deprecated in favor of the `InTreePluginGCEUnregister` feature flag which
prevents the registration of in-tree GCE PD plugin.
