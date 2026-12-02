# security/podsecurity-baseline.yaml

> Source: [https://kubernetes.io/examples/security/podsecurity-baseline.yaml](https://kubernetes.io/examples/security/podsecurity-baseline.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: my-baseline-namespace
  labels:
    pod-security.kubernetes.io/enforce: baseline
    pod-security.kubernetes.io/enforce-version: latest
    pod-security.kubernetes.io/warn: baseline
    pod-security.kubernetes.io/warn-version: latest
```
