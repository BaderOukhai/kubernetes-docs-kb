# admin/resource/cpu-defaults-pod.yaml

> Source: [https://kubernetes.io/examples/admin/resource/cpu-defaults-pod.yaml](https://kubernetes.io/examples/admin/resource/cpu-defaults-pod.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: default-cpu-demo
spec:
  containers:
  - name: default-cpu-demo-ctr
    image: nginx
```
