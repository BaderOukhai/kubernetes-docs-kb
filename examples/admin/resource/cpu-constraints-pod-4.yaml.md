# admin/resource/cpu-constraints-pod-4.yaml

> Source: [https://kubernetes.io/examples/admin/resource/cpu-constraints-pod-4.yaml](https://kubernetes.io/examples/admin/resource/cpu-constraints-pod-4.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: constraints-cpu-demo-4
spec:
  containers:
  - name: constraints-cpu-demo-4-ctr
    image: vish/stress
```
