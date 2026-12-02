# access/simple-clusterrolebinding.yaml

> Source: [https://kubernetes.io/examples/access/simple-clusterrolebinding.yaml](https://kubernetes.io/examples/access/simple-clusterrolebinding.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
# This cluster role binding allows anyone in the "manager" group to read secrets in any namespace.
kind: ClusterRoleBinding
metadata:
  name: read-secrets-global
subjects:
- kind: Group
  name: manager # Name is case sensitive
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: secret-reader
  apiGroup: rbac.authorization.k8s.io
```
