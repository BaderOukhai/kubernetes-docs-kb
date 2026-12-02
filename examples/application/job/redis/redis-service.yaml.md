# application/job/redis/redis-service.yaml

> Source: [https://kubernetes.io/examples/application/job/redis/redis-service.yaml](https://kubernetes.io/examples/application/job/redis/redis-service.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: redis
spec:
  ports:
    - port: 6379
      targetPort: 6379
  selector:
    app: redis
```
