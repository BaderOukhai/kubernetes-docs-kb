# LegacyServiceAccountTokenCleanUp

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/LegacyServiceAccountTokenCleanUp/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/LegacyServiceAccountTokenCleanUp/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable cleaning up Secret-based
[service account tokens](https://kubernetes.io/docs/concepts/security/service-accounts/#get-a-token)
when they are not used in a specified time (default to be one year).
