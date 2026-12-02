# application/guestbook/redis-leader-service.yaml

> Source: [https://kubernetes.io/examples/application/guestbook/redis-leader-service.yaml](https://kubernetes.io/examples/application/guestbook/redis-leader-service.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
# SOURCE: https://cloud.google.com/kubernetes-engine/docs/tutorials/guestbook
apiVersion: v1
kind: Service
metadata:
  name: redis-leader
  labels:
    app: redis
    role: leader
    tier: backend
spec:
  ports:
  - port: 6379
    targetPort: 6379
  selector:
    app: redis
    role: leader
    tier: backend
```
