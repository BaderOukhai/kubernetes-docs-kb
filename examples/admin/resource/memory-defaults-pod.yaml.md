# admin/resource/memory-defaults-pod.yaml

> Source: [https://kubernetes.io/examples/admin/resource/memory-defaults-pod.yaml](https://kubernetes.io/examples/admin/resource/memory-defaults-pod.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: default-mem-demo
spec:
  containers:
  - name: default-mem-demo-ctr
    image: nginx
```
