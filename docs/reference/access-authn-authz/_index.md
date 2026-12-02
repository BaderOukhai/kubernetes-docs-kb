# API Access Control

> Source: [https://kubernetes.io/docs/reference/access-authn-authz/](https://kubernetes.io/docs/reference/access-authn-authz/) · Kubernetes v1.37 official docs (kubernetes/website)

For an introduction to how Kubernetes implements and controls API access,
read [Controlling Access to the Kubernetes API](https://kubernetes.io/docs/concepts/security/controlling-access/).

Reference documentation:

- [Authenticating](https://kubernetes.io/docs/reference/access-authn-authz/authentication/)
   - [Authenticating with Bootstrap Tokens](https://kubernetes.io/docs/reference/access-authn-authz/bootstrap-tokens/)
- [Admission Controllers](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)
   - [Dynamic Admission Control](https://kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/)
   - [Manifest-Based Admission Control](https://kubernetes.io/docs/reference/access-authn-authz/manifest-admission-control/)
- [Authorization](https://kubernetes.io/docs/reference/access-authn-authz/authorization/)
   - [Role Based Access Control](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
   - [Attribute Based Access Control](https://kubernetes.io/docs/reference/access-authn-authz/abac/)
   - [Node Authorization](https://kubernetes.io/docs/reference/access-authn-authz/node/)
   - [Webhook Authorization](https://kubernetes.io/docs/reference/access-authn-authz/webhook/)
- [Certificate Signing Requests](https://kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/)
   - including [CSR approval](https://kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/#approval-rejection)
     and [certificate signing](https://kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/#signing)
- Service accounts
  - [Developer guide](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/)
  - [Administration](https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/)
- [Kubelet Authentication & Authorization](https://kubernetes.io/docs/reference/access-authn-authz/kubelet-authn-authz/)
  - including kubelet [TLS bootstrapping](https://kubernetes.io/docs/reference/access-authn-authz/kubelet-tls-bootstrapping/)
