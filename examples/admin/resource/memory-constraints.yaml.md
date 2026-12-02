# admin/resource/memory-constraints.yaml

> Source: [https://kubernetes.io/examples/admin/resource/memory-constraints.yaml](https://kubernetes.io/examples/admin/resource/memory-constraints.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: mem-min-max-demo-lr
spec:
  limits:
  - max:
      memory: 1Gi
    min:
      memory: 500Mi
    type: Container
```
