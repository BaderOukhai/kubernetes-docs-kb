# application/deployment-retainkeys.yaml

> Source: [https://kubernetes.io/examples/application/deployment-retainkeys.yaml](https://kubernetes.io/examples/application/deployment-retainkeys.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: retainkeys-demo
spec:
  selector:
    matchLabels:
      app: nginx
  strategy:
    rollingUpdate:
      maxSurge: 30%
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: retainkeys-demo-ctr
        image: nginx
```
