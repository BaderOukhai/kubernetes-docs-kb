# CRDValidationRatcheting

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/CRDValidationRatcheting/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/CRDValidationRatcheting/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable updates to custom resources to contain
violations of their OpenAPI schema if the offending portions of the resource
update did not change. See [Validation Ratcheting](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/#validation-ratcheting) for more details.
