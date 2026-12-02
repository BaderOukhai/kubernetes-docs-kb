# RelaxedDNSSearchValidation

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/RelaxedDNSSearchValidation/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/RelaxedDNSSearchValidation/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Relax the server side validation for the DNS search string
(`.spec.dnsConfig.searches`) for containers. For example,
with this gate enabled, it is okay to include the `_` character
in the DNS name search string.
