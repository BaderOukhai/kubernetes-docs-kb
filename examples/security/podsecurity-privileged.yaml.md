# security/podsecurity-privileged.yaml

> Source: [https://kubernetes.io/examples/security/podsecurity-privileged.yaml](https://kubernetes.io/examples/security/podsecurity-privileged.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: my-privileged-namespace
  labels:
    pod-security.kubernetes.io/enforce: privileged
    pod-security.kubernetes.io/enforce-version: latest
```
