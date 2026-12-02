# application/cassandra/cassandra-service.yaml

> Source: [https://kubernetes.io/examples/application/cassandra/cassandra-service.yaml](https://kubernetes.io/examples/application/cassandra/cassandra-service.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Service
metadata:
  labels:
    app: cassandra
  name: cassandra
spec:
  clusterIP: None
  ports:
  - port: 9042
  selector:
    app: cassandra
```
