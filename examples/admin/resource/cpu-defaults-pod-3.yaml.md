# admin/resource/cpu-defaults-pod-3.yaml

> Source: [https://kubernetes.io/examples/admin/resource/cpu-defaults-pod-3.yaml](https://kubernetes.io/examples/admin/resource/cpu-defaults-pod-3.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: default-cpu-demo-3
spec:
  containers:
  - name: default-cpu-demo-3-ctr
    image: nginx
    resources:
      requests:
        cpu: "0.75"
```
