# admin/resource/memory-constraints-pod.yaml

> Source: [https://kubernetes.io/examples/admin/resource/memory-constraints-pod.yaml](https://kubernetes.io/examples/admin/resource/memory-constraints-pod.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: constraints-mem-demo
spec:
  containers:
  - name: constraints-mem-demo-ctr
    image: nginx
    resources:
      limits:
        memory: "800Mi"
      requests:
        memory: "600Mi"
```
