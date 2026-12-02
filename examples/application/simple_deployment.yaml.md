# application/simple_deployment.yaml

> Source: [https://kubernetes.io/examples/application/simple_deployment.yaml](https://kubernetes.io/examples/application/simple_deployment.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  selector:
    matchLabels:
      app: nginx
  minReadySeconds: 5
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80
```
