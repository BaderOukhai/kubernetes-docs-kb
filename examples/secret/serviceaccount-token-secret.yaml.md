# secret/serviceaccount-token-secret.yaml

> Source: [https://kubernetes.io/examples/secret/serviceaccount-token-secret.yaml](https://kubernetes.io/examples/secret/serviceaccount-token-secret.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: secret-sa-sample
  annotations:
    kubernetes.io/service-account.name: "sa-name"
type: kubernetes.io/service-account-token
data:
  extra: YmFyCg==
```
