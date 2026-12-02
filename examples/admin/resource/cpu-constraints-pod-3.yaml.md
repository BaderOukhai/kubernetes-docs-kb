# admin/resource/cpu-constraints-pod-3.yaml

> Source: [https://kubernetes.io/examples/admin/resource/cpu-constraints-pod-3.yaml](https://kubernetes.io/examples/admin/resource/cpu-constraints-pod-3.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: constraints-cpu-demo-3
spec:
  containers:
  - name: constraints-cpu-demo-3-ctr
    image: nginx
    resources:
      limits:
        cpu: "800m"
      requests:
        cpu: "100m"
```
