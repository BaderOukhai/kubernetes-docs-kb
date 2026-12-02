# admin/resource/quota-mem-cpu-pod.yaml

> Source: [https://kubernetes.io/examples/admin/resource/quota-mem-cpu-pod.yaml](https://kubernetes.io/examples/admin/resource/quota-mem-cpu-pod.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: quota-mem-cpu-demo
spec:
  containers:
  - name: quota-mem-cpu-demo-ctr
    image: nginx
    resources:
      limits:
        memory: "800Mi"
        cpu: "800m"
      requests:
        memory: "600Mi"
        cpu: "400m"
```
