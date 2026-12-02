# secret/serviceaccount/mysecretname.yaml

> Source: [https://kubernetes.io/examples/secret/serviceaccount/mysecretname.yaml](https://kubernetes.io/examples/secret/serviceaccount/mysecretname.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Secret
type: kubernetes.io/service-account-token
metadata:
  name: mysecretname
  annotations:
    kubernetes.io/service-account.name: myserviceaccount
```
