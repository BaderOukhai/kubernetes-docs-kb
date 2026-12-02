# admin/resource/limit-range-pod-3.yaml

> Source: [https://kubernetes.io/examples/admin/resource/limit-range-pod-3.yaml](https://kubernetes.io/examples/admin/resource/limit-range-pod-3.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: busybox3
spec:
  containers:
  - name: busybox-cnt01
    image: busybox:1.28
    command: ["sleep", "3600"]
    resources:
      limits:
        memory: "300Mi"
      requests:
        memory: "100Mi"
```
