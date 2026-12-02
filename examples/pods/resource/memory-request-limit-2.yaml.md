# pods/resource/memory-request-limit-2.yaml

> Source: [https://kubernetes.io/examples/pods/resource/memory-request-limit-2.yaml](https://kubernetes.io/examples/pods/resource/memory-request-limit-2.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: memory-demo-2
  namespace: mem-example
spec:
  containers:
  - name: memory-demo-2-ctr
    image: polinux/stress
    resources:
      requests:
        memory: "50Mi"
      limits:
        memory: "100Mi"
    command: ["stress"]
    args: ["--vm", "1", "--vm-bytes", "250M", "--vm-hang", "1"]
```
