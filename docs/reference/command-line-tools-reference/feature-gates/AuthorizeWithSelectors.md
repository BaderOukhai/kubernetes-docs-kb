# AuthorizeWithSelectors

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/AuthorizeWithSelectors/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/AuthorizeWithSelectors/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Allows authorization to use field and label selectors.
Enables `fieldSelector` and `labelSelector` fields in the [SubjectAccessReview API](https://kubernetes.io/docs/reference/kubernetes-api/definitions/subject-access-review-v1-authorization/),
passes field and label selector information to [authorization webhooks](https://kubernetes.io/docs/reference/access-authn-authz/webhook/),
enables `fieldSelector` and `labelSelector` functions in the [authorizer CEL library](https://pkg.go.dev/k8s.io/apiserver/pkg/cel/library#AuthzSelectors),
and enables checking `fieldSelector` and `labelSelector` fields in [authorization webhook `matchConditions`](https://kubernetes.io/docs/reference/access-authn-authz/authorization/#using-configuration-file-for-authorization).
