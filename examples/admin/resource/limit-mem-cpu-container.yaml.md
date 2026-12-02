# admin/resource/limit-mem-cpu-container.yaml

> Source: [https://kubernetes.io/examples/admin/resource/limit-mem-cpu-container.yaml](https://kubernetes.io/examples/admin/resource/limit-mem-cpu-container.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: limit-mem-cpu-per-container
spec:
  limits:
  - max:
      cpu: "800m"
      memory: "1Gi"
    min:
      cpu: "100m"
      memory: "99Mi"
    default:
      cpu: "700m"
      memory: "900Mi"
    defaultRequest:
      cpu: "110m"
      memory: "111Mi"
    type: Container
```
