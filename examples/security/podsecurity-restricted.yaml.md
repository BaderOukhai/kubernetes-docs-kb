# security/podsecurity-restricted.yaml

> Source: [https://kubernetes.io/examples/security/podsecurity-restricted.yaml](https://kubernetes.io/examples/security/podsecurity-restricted.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: my-restricted-namespace
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: latest
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/warn-version: latest
```
