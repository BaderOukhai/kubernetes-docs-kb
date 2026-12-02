# admin/resource/cpu-constraints-pod.yaml

> Source: [https://kubernetes.io/examples/admin/resource/cpu-constraints-pod.yaml](https://kubernetes.io/examples/admin/resource/cpu-constraints-pod.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: constraints-cpu-demo
spec:
  containers:
  - name: constraints-cpu-demo-ctr
    image: nginx
    resources:
      limits:
        cpu: "800m"
      requests:
        cpu: "500m"
```
