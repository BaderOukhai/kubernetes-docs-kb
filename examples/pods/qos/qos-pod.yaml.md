# pods/qos/qos-pod.yaml

> Source: [https://kubernetes.io/examples/pods/qos/qos-pod.yaml](https://kubernetes.io/examples/pods/qos/qos-pod.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: qos-demo
  namespace: qos-example
spec:
  containers:
  - name: qos-demo-ctr
    image: nginx
    resources:
      limits:
        memory: "200Mi"
        cpu: "700m"
      requests:
        memory: "200Mi"
        cpu: "700m"
```
