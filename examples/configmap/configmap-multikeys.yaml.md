# configmap/configmap-multikeys.yaml

> Source: [https://kubernetes.io/examples/configmap/configmap-multikeys.yaml](https://kubernetes.io/examples/configmap/configmap-multikeys.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: special-config
  namespace: default
data:
  SPECIAL_LEVEL: very
  SPECIAL_TYPE: charm
```
