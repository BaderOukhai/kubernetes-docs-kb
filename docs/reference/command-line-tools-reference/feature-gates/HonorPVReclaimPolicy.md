# HonorPVReclaimPolicy

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/HonorPVReclaimPolicy/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/HonorPVReclaimPolicy/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Honor persistent volume reclaim policy when it is `Delete` irrespective of PV-PVC deletion ordering.
For more details, check the
[PersistentVolume deletion protection finalizer](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolume-deletion-protection-finalizer)
documentation.
