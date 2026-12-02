# APIServerWebhookAuthenticationToken

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/APIServerWebhookAuthenticationToken/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/APIServerWebhookAuthenticationToken/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables the `kube-apiserver` to issue short-lived, scoped ServiceAccount tokens
for authenticating to
[admission webhooks](https://kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/#authenticating-to-admission-webhooks).
These tokens are bound to a specific ValidatingWebhookConfiguration or
MutatingWebhookConfiguration and are scoped to particular API groups
via attestation claims in the
[TokenRequest](https://kubernetes.io/docs/reference/kubernetes-api/authentication-resources/token-request-v1/) API.
