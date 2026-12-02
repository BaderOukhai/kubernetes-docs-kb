# controllers/replication-nginx-1.14.2.yaml

> Source: [https://kubernetes.io/examples/controllers/replication-nginx-1.14.2.yaml](https://kubernetes.io/examples/controllers/replication-nginx-1.14.2.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: my-nginx
spec:
  replicas: 5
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
