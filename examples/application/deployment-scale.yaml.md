# application/deployment-scale.yaml

> Source: [https://kubernetes.io/examples/application/deployment-scale.yaml](https://kubernetes.io/examples/application/deployment-scale.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  selector:
    matchLabels:
      app: nginx
  replicas: 4 # Update the replicas from 2 to 4
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.16.1
        ports:
        - containerPort: 80
```
