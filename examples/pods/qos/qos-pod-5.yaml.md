# pods/qos/qos-pod-5.yaml

> Source: [https://kubernetes.io/examples/pods/qos/qos-pod-5.yaml](https://kubernetes.io/examples/pods/qos/qos-pod-5.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: qos-demo-5
  namespace: qos-example
spec:
  containers:
  - name: qos-demo-ctr-5
    image: nginx
    resources:
      limits:
        memory: "200Mi"
        cpu: "700m"
      requests:
        memory: "200Mi"
        cpu: "700m"
```
