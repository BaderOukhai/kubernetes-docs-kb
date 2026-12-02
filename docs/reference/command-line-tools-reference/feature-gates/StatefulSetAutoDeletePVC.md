# StatefulSetAutoDeletePVC

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/StatefulSetAutoDeletePVC/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/StatefulSetAutoDeletePVC/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Allows the use of the optional `.spec.persistentVolumeClaimRetentionPolicy` field, 
providing control over the deletion of PVCs in a StatefulSet's lifecycle.
See
[PersistentVolumeClaim retention](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#persistentvolumeclaim-retention)
for more details.
