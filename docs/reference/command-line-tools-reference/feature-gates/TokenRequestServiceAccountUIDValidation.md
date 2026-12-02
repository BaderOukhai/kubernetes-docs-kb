# TokenRequestServiceAccountUIDValidation

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/TokenRequestServiceAccountUIDValidation/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/TokenRequestServiceAccountUIDValidation/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

This is used to ensure that the UID provided in the TokenRequest matches
the UID of the ServiceAccount for which the token is being requested.
It helps prevent misuse of the TokenRequest API by ensuring that
tokens are only issued for the correct ServiceAccount.
