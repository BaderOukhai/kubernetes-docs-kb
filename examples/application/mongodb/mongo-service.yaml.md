# application/mongodb/mongo-service.yaml

> Source: [https://kubernetes.io/examples/application/mongodb/mongo-service.yaml](https://kubernetes.io/examples/application/mongodb/mongo-service.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mongo
  labels:
    app.kubernetes.io/name: mongo
    app.kubernetes.io/component: backend
spec:
  ports:
  - port: 27017
    targetPort: 27017
  selector:
    app.kubernetes.io/name: mongo
    app.kubernetes.io/component: backend
```
