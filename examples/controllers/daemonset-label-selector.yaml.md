# controllers/daemonset-label-selector.yaml

> Source: [https://kubernetes.io/examples/controllers/daemonset-label-selector.yaml](https://kubernetes.io/examples/controllers/daemonset-label-selector.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: ssd-driver
  labels:
    app: nginx
spec:
  selector:
    matchLabels:
      app: ssd-driver-pod
  template:
    metadata:
      labels:
        app: ssd-driver-pod
    spec:
      nodeSelector:
        ssd: "true"
      containers:
        - name: example-container
          image: example-image
```
