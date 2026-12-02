# pods/qos/qos-pod-4.yaml

> Source: [https://kubernetes.io/examples/pods/qos/qos-pod-4.yaml](https://kubernetes.io/examples/pods/qos/qos-pod-4.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: qos-demo-4
  namespace: qos-example
spec:
  containers:

  - name: qos-demo-4-ctr-1
    image: nginx
    resources:
      requests:
        memory: "200Mi"

  - name: qos-demo-4-ctr-2
    image: redis
```
