# AllowParsingUserUIDFromCertAuth

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/AllowParsingUserUIDFromCertAuth/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/AllowParsingUserUIDFromCertAuth/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

When this feature is enabled, the subject name attribute `1.3.6.1.4.1.57683.2`
in an X.509 certificate will be parsed as the user UID during certificate authentication.
