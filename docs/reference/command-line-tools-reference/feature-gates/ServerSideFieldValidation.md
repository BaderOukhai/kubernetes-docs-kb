# ServerSideFieldValidation

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ServerSideFieldValidation/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ServerSideFieldValidation/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables server-side field validation. This means the validation
of resource schema is performed at the API server side rather than the client side
(for example, the `kubectl create` or `kubectl apply` command line).
