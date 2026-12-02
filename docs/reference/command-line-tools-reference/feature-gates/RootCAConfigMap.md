# RootCAConfigMap

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/RootCAConfigMap/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/RootCAConfigMap/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Configure the `kube-controller-manager` to publish a
ConfigMap named `kube-root-ca.crt`
to every namespace. This ConfigMap contains a CA bundle used for verifying connections
to the kube-apiserver. See
[Bound Service Account Tokens](https://github.com/kubernetes/enhancements/blob/master/keps/sig-auth/1205-bound-service-account-tokens/README.md)
for more details.
