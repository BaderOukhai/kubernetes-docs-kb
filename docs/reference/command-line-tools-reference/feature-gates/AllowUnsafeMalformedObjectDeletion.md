# AllowUnsafeMalformedObjectDeletion

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/AllowUnsafeMalformedObjectDeletion/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/AllowUnsafeMalformedObjectDeletion/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables the cluster operator to identify corrupt resource(s) using the **list**
operation, and introduces an option `ignoreStoreReadErrorWithClusterBreakingPotential`
that the operator can set to perform unsafe and force **delete** operation of
such corrupt resource(s) using the Kubernetes API.
