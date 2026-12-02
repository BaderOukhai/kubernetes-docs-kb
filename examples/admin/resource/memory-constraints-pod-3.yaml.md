# admin/resource/memory-constraints-pod-3.yaml

> Source: [https://kubernetes.io/examples/admin/resource/memory-constraints-pod-3.yaml](https://kubernetes.io/examples/admin/resource/memory-constraints-pod-3.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: constraints-mem-demo-3
spec:
  containers:
  - name: constraints-mem-demo-3-ctr
    image: nginx
    resources:
      limits:
        memory: "800Mi"
      requests:
        memory: "100Mi"
```
