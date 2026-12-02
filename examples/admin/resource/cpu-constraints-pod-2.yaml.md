# admin/resource/cpu-constraints-pod-2.yaml

> Source: [https://kubernetes.io/examples/admin/resource/cpu-constraints-pod-2.yaml](https://kubernetes.io/examples/admin/resource/cpu-constraints-pod-2.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: constraints-cpu-demo-2
spec:
  containers:
  - name: constraints-cpu-demo-2-ctr
    image: nginx
    resources:
      limits:
        cpu: "1.5"
      requests:
        cpu: "500m"
```
