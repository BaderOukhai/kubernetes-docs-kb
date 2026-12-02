# tls/role.yaml

> Source: [https://kubernetes.io/examples/tls/role.yaml](https://kubernetes.io/examples/tls/role.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["create", "get", "list", "update", "delete"]
```
