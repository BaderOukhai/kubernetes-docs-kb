# admin/resource/quota-pod.yaml

> Source: [https://kubernetes.io/examples/admin/resource/quota-pod.yaml](https://kubernetes.io/examples/admin/resource/quota-pod.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: pod-demo
spec:
  hard:
    pods: "2"
```
