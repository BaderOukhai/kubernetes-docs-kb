# pods/qos/qos-pod-3.yaml

> Source: [https://kubernetes.io/examples/pods/qos/qos-pod-3.yaml](https://kubernetes.io/examples/pods/qos/qos-pod-3.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: qos-demo-3
  namespace: qos-example
spec:
  containers:
  - name: qos-demo-3-ctr
    image: nginx
```
