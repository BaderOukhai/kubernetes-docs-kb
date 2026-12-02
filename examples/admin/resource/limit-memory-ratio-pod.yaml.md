# admin/resource/limit-memory-ratio-pod.yaml

> Source: [https://kubernetes.io/examples/admin/resource/limit-memory-ratio-pod.yaml](https://kubernetes.io/examples/admin/resource/limit-memory-ratio-pod.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: limit-memory-ratio-pod
spec:
  limits:
  - maxLimitRequestRatio:
      memory: 2
    type: Pod
```
