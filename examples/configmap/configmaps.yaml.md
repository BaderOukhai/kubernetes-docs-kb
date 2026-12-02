# configmap/configmaps.yaml

> Source: [https://kubernetes.io/examples/configmap/configmaps.yaml](https://kubernetes.io/examples/configmap/configmaps.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: special-config
  namespace: default
data:
  special.how: very
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: env-config
  namespace: default
data:
  log_level: INFO
```
