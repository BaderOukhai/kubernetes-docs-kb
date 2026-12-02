# admin/resource/limit-mem-cpu-pod.yaml

> Source: [https://kubernetes.io/examples/admin/resource/limit-mem-cpu-pod.yaml](https://kubernetes.io/examples/admin/resource/limit-mem-cpu-pod.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: limit-mem-cpu-per-pod
spec:
  limits:
  - max:
      cpu: "2"
      memory: "2Gi"
    type: Pod
```
