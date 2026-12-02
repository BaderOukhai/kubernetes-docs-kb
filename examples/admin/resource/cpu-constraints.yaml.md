# admin/resource/cpu-constraints.yaml

> Source: [https://kubernetes.io/examples/admin/resource/cpu-constraints.yaml](https://kubernetes.io/examples/admin/resource/cpu-constraints.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: cpu-min-max-demo-lr
spec:
  limits:
  - max:
      cpu: "800m"
    min:
      cpu: "200m"
    type: Container
```
