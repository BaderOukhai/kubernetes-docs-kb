# application/ssa/nginx-deployment-no-replicas.yaml

> Source: [https://kubernetes.io/examples/application/ssa/nginx-deployment-no-replicas.yaml](https://kubernetes.io/examples/application/ssa/nginx-deployment-no-replicas.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
```
