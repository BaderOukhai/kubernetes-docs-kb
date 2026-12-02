# application/nginx/nginx-deployment.yaml

> Source: [https://kubernetes.io/examples/application/nginx/nginx-deployment.yaml](https://kubernetes.io/examples/application/nginx/nginx-deployment.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-nginx
spec:
  selector:
    matchLabels:
      app: nginx
  replicas: 3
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
