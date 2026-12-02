# configmap/new-immutable-configmap.yaml

> Source: [https://kubernetes.io/examples/configmap/new-immutable-configmap.yaml](https://kubernetes.io/examples/configmap/new-immutable-configmap.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
data:
  company_name: "Fiktivesunternehmen GmbH" # new fictional company name
kind: ConfigMap
immutable: true
metadata:
  name: company-name-20240312
```
