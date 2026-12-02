# admin/resource/quota-mem-cpu-pod-2.yaml

> Source: [https://kubernetes.io/examples/admin/resource/quota-mem-cpu-pod-2.yaml](https://kubernetes.io/examples/admin/resource/quota-mem-cpu-pod-2.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: quota-mem-cpu-demo-2
spec:
  containers:
  - name: quota-mem-cpu-demo-2-ctr
    image: redis
    resources:
      limits:
        memory: "1Gi"
        cpu: "800m"
      requests:
        memory: "700Mi"
        cpu: "400m"
```
