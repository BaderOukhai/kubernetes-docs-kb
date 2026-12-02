# ExcludeAdmissionWebhookVirtualResources

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ExcludeAdmissionWebhookVirtualResources/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ExcludeAdmissionWebhookVirtualResources/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Exclude non-persisted (virtual) authentication and authorization resources,
such as `TokenReview` and `SubjectAccessReview`, from admission webhooks.
This matches the set of resources that ValidatingAdmissionPolicy and
MutatingAdmissionPolicy already exclude, and prevents a misbehaving webhook
from blocking the cluster's own authentication and authorization requests.
Disable this feature gate to restore the previous behavior of dispatching
admission webhooks for these resources.
