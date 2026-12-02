# admin/resource/cpu-defaults.yaml

> Source: [https://kubernetes.io/examples/admin/resource/cpu-defaults.yaml](https://kubernetes.io/examples/admin/resource/cpu-defaults.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: cpu-limit-range
spec:
  limits:
  - default:
      cpu: 1
    defaultRequest:
      cpu: 0.5
    type: Container
```
