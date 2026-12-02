# StructuredAuthenticationConfigurationJWKSMetrics

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/StructuredAuthenticationConfigurationJWKSMetrics/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/StructuredAuthenticationConfigurationJWKSMetrics/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables additional metrics for JSON Web Key Set (JWKS) operations in JWT authenticators
configured via `--authentication-config`. When enabled, the API server records metrics about
the last time JWKS was fetched and the hash value of the JWKS response.
See the [metrics reference](https://kubernetes.io/docs/reference/instrumentation/metrics/) for details.
