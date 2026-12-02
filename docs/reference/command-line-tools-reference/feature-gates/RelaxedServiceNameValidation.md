# RelaxedServiceNameValidation

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/RelaxedServiceNameValidation/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/RelaxedServiceNameValidation/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables relaxed validation for Service object names, allowing the use of [RFC 1123 label names](https://kubernetes.io/docs/concepts/overview/working-with-objects/names/#dns-label-names) instead of [RFC 1035 label names](https://kubernetes.io/docs/concepts/overview/working-with-objects/names/#rfc-1035-label-names).

This feature allows Service object names to start with a digit.
