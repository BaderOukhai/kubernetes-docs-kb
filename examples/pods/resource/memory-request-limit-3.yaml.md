# pods/resource/memory-request-limit-3.yaml

> Source: [https://kubernetes.io/examples/pods/resource/memory-request-limit-3.yaml](https://kubernetes.io/examples/pods/resource/memory-request-limit-3.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: memory-demo-3
  namespace: mem-example
spec:
  containers:
  - name: memory-demo-3-ctr
    image: polinux/stress
    resources:
      requests:
        memory: "1000Gi"
      limits:
        memory: "1000Gi"
    command: ["stress"]
    args: ["--vm", "1", "--vm-bytes", "150M", "--vm-hang", "1"]
```
