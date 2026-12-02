# application/job/redis/redis-pod.yaml

> Source: [https://kubernetes.io/examples/application/job/redis/redis-pod.yaml](https://kubernetes.io/examples/application/job/redis/redis-pod.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: redis-master
  labels:
    app: redis
spec:
  containers:
    - name: master
      image: redis
      env:
        - name: MASTER
          value: "true"
      ports:
        - containerPort: 6379
```
