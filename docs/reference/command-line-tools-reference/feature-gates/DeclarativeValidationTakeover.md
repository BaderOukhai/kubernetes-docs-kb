# DeclarativeValidationTakeover

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/DeclarativeValidationTakeover/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/DeclarativeValidationTakeover/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Deprecated: replaced by the
[`DeclarativeValidationBeta` feature gate](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/#DeclarativeValidationBeta).

Before Kubernetes v1.36, this gate made declarative validation errors authoritative,
replacing the hand-written errors for rules that had a declarative implementation.

The API server no longer honors this gate. Use `DeclarativeValidationBeta` instead to
control whether `+k8s:beta` rules are enforced.

This feature gate only operates on the `kube-apiserver` component.
