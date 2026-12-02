# admin/resource/memory-constraints-pod-4.yaml

> Source: [https://kubernetes.io/examples/admin/resource/memory-constraints-pod-4.yaml](https://kubernetes.io/examples/admin/resource/memory-constraints-pod-4.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: constraints-mem-demo-4
spec:
  containers:
  - name: constraints-mem-demo-4-ctr
    image: nginx
```
