# admin/resource/quota-mem-cpu.yaml

> Source: [https://kubernetes.io/examples/admin/resource/quota-mem-cpu.yaml](https://kubernetes.io/examples/admin/resource/quota-mem-cpu.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: mem-cpu-demo
spec:
  hard:
    requests.cpu: "1"
    requests.memory: 1Gi
    limits.cpu: "2"
    limits.memory: 2Gi
```
