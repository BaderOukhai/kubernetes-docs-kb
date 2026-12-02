# access/simple-rolebinding-with-clusterrole.yaml

> Source: [https://kubernetes.io/examples/access/simple-rolebinding-with-clusterrole.yaml](https://kubernetes.io/examples/access/simple-rolebinding-with-clusterrole.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
# This role binding allows "dave" to read secrets in the "development" namespace.
# You need to already have a ClusterRole named "secret-reader".
kind: RoleBinding
metadata:
  name: read-secrets
  #
  # The namespace of the RoleBinding determines where the permissions are granted.
  # This only grants permissions within the "development" namespace.
  namespace: development
subjects:
- kind: User
  name: dave # Name is case sensitive
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: secret-reader
  apiGroup: rbac.authorization.k8s.io
```
