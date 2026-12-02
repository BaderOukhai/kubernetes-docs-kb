# pods/qos/qos-pod-2.yaml

> Source: [https://kubernetes.io/examples/pods/qos/qos-pod-2.yaml](https://kubernetes.io/examples/pods/qos/qos-pod-2.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: qos-demo-2
  namespace: qos-example
spec:
  containers:
  - name: qos-demo-2-ctr
    image: nginx
    resources:
      limits:
        memory: "200Mi"
      requests:
        memory: "100Mi"
```
