# configmap/immutable-configmap.yaml

> Source: [https://kubernetes.io/examples/configmap/immutable-configmap.yaml](https://kubernetes.io/examples/configmap/immutable-configmap.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
data:
  company_name: "ACME, Inc." # existing fictional company name
kind: ConfigMap
immutable: true
metadata:
  name: company-name-20150801
```
