# RetryGenerateName

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/RetryGenerateName/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/RetryGenerateName/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables retrying of object creation when the
API server
is expected to generate a [name](https://kubernetes.io/docs/concepts/overview/working-with-objects/names/#names).

When this feature is enabled, requests using `generateName` are retried automatically in case the
control plane detects a name conflict with an existing object, up to a limit of 8 total attempts.
