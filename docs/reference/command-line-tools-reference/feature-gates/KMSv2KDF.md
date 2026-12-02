# KMSv2KDF

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/KMSv2KDF/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/KMSv2KDF/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables KMS v2 to generate single use data encryption keys.
See [Using a KMS Provider for data encryption](https://kubernetes.io/docs/tasks/administer-cluster/kms-provider) for more details.
If the `KMSv2` feature gate is not enabled in your cluster, the value of the `KMSv2KDF` feature gate has no effect.
