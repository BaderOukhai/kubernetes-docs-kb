# pods/storage/redis.yaml

> Source: [https://kubernetes.io/examples/pods/storage/redis.yaml](https://kubernetes.io/examples/pods/storage/redis.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: redis
spec:
  containers:
  - name: redis
    image: redis
    volumeMounts:
    - name: redis-storage
      mountPath: /data/redis
  volumes:
  - name: redis-storage
    emptyDir: {}
```
