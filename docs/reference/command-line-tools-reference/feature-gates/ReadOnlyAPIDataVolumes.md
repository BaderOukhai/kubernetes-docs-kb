# ReadOnlyAPIDataVolumes

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ReadOnlyAPIDataVolumes/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ReadOnlyAPIDataVolumes/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Set [`configMap`](https://kubernetes.io/docs/reference/storage/volume-types/#configmap), 
[`secret`](https://kubernetes.io/docs/reference/storage/volume-types/#secret), 
[`downwardAPI`](https://kubernetes.io/docs/reference/storage/volume-types/#downwardapi) and 
[`projected`](https://kubernetes.io/docs/reference/storage/volume-types/#projected) 
volumes to be mounted read-only.

Since Kubernetes v1.10, these volume types are always read-only and you cannot opt out.
