# admin/resource/memory-constraints-pod-2.yaml

> Source: [https://kubernetes.io/examples/admin/resource/memory-constraints-pod-2.yaml](https://kubernetes.io/examples/admin/resource/memory-constraints-pod-2.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: constraints-mem-demo-2
spec:
  containers:
  - name: constraints-mem-demo-2-ctr
    image: nginx
    resources:
      limits:
        memory: "1.5Gi"
      requests:
        memory: "800Mi"
```
