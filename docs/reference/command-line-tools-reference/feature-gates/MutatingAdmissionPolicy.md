# MutatingAdmissionPolicy

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/MutatingAdmissionPolicy/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/MutatingAdmissionPolicy/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable [MutatingAdmissionPolicy](https://kubernetes.io/docs/reference/access-authn-authz/mutating-admission-policy/) support, which allows
[CEL](https://kubernetes.io/docs/reference/using-api/cel/) mutations to
be applied during admission control.

For Kubernetes v1.30 and v1.31, this feature gate existed but had no effect.
