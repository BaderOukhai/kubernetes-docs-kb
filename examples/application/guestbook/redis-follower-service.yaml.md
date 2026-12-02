# application/guestbook/redis-follower-service.yaml

> Source: [https://kubernetes.io/examples/application/guestbook/redis-follower-service.yaml](https://kubernetes.io/examples/application/guestbook/redis-follower-service.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
# SOURCE: https://cloud.google.com/kubernetes-engine/docs/tutorials/guestbook
apiVersion: v1
kind: Service
metadata:
  name: redis-follower
  labels:
    app: redis
    role: follower
    tier: backend
spec:
  ports:
    # the port that this service should serve on
  - port: 6379
  selector:
    app: redis
    role: follower
    tier: backend
```
