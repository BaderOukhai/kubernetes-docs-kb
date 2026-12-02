# access/simple-role.yaml

> Source: [https://kubernetes.io/examples/access/simple-role.yaml](https://kubernetes.io/examples/access/simple-role.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: default
  name: pod-reader
rules:
- apiGroups: [""] # "" indicates the core API group
  resources: ["pods"]
  verbs: ["get", "watch", "list"]
```
