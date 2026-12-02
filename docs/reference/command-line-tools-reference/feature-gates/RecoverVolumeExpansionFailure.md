# RecoverVolumeExpansionFailure

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/RecoverVolumeExpansionFailure/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/RecoverVolumeExpansionFailure/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables users to edit their PVCs to smaller
sizes so as they can recover from previously issued volume expansion failures.
See [Recovering from Failure when Expanding Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#recovering-from-failure-when-expanding-volumes)
for more details.
