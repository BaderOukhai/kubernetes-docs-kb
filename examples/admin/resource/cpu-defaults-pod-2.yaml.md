# admin/resource/cpu-defaults-pod-2.yaml

> Source: [https://kubernetes.io/examples/admin/resource/cpu-defaults-pod-2.yaml](https://kubernetes.io/examples/admin/resource/cpu-defaults-pod-2.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: default-cpu-demo-2
spec:
  containers:
  - name: default-cpu-demo-2-ctr
    image: nginx
    resources:
      limits:
        cpu: "1"
```
