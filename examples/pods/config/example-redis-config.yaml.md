# pods/config/example-redis-config.yaml

> Source: [https://kubernetes.io/examples/pods/config/example-redis-config.yaml](https://kubernetes.io/examples/pods/config/example-redis-config.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: example-redis-config
data:
  redis-config: |
    maxmemory 2mb
    maxmemory-policy allkeys-lru
```
