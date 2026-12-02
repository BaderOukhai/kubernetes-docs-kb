# DRADerivedAttributes

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/DRADerivedAttributes/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/DRADerivedAttributes/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables `derivedAttributes` in Dynamic Resource Allocation (DRA), letting
ResourceClaim and ResourceClaimTemplate authors compute virtual device
attributes with per-device CEL expressions, for use in `matchAttribute` and
`distinctAttribute` constraints.

For more information, see
[Derived attributes](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/#derived-attributes)
in the DRA API Objects documentation.
