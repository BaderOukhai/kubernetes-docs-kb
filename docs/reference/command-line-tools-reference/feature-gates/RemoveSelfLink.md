# RemoveSelfLink

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/RemoveSelfLink/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/RemoveSelfLink/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Sets the `.metadata.selfLink` field to blank (empty string) for all
objects and collections. This field has been deprecated since the Kubernetes v1.16
release. When this feature is enabled, the `.metadata.selfLink` field remains part of
the Kubernetes API, but is always unset.
