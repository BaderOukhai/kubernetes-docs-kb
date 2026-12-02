# CSIMigrationOpenStackComplete

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/CSIMigrationOpenStackComplete/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/CSIMigrationOpenStackComplete/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Stops registering the Cinder in-tree plugin in
kubelet and volume controllers and enables shims and translation logic to route
volume operations from the Cinder in-tree plugin to Cinder CSI plugin.
Requires CSIMigration and CSIMigrationOpenStack feature flags enabled and Cinder
CSI plugin installed and configured on all nodes in the cluster. This flag has
been deprecated in favor of the `InTreePluginOpenStackUnregister` feature flag
which prevents the registration of in-tree openstack cinder plugin.
