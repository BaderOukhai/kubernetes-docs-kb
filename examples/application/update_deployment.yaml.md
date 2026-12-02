# application/update_deployment.yaml

> Source: [https://kubernetes.io/examples/application/update_deployment.yaml](https://kubernetes.io/examples/application/update_deployment.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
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
        image: nginx:1.16.1 # update the image
        ports:
        - containerPort: 80
```
