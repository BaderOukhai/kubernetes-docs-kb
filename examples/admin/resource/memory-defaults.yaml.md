# admin/resource/memory-defaults.yaml

> Source: [https://kubernetes.io/examples/admin/resource/memory-defaults.yaml](https://kubernetes.io/examples/admin/resource/memory-defaults.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: mem-limit-range
spec:
  limits:
  - default:
      memory: 512Mi
    defaultRequest:
      memory: 256Mi
    type: Container
```
