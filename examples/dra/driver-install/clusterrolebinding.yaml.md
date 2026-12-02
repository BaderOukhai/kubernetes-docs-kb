# dra/driver-install/clusterrolebinding.yaml

> Source: [https://kubernetes.io/examples/dra/driver-install/clusterrolebinding.yaml](https://kubernetes.io/examples/dra/driver-install/clusterrolebinding.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: dra-example-driver-role-binding
subjects:
- kind: ServiceAccount
  name: dra-example-driver-service-account
  namespace: dra-tutorial
roleRef:
  kind: ClusterRole
  name: dra-example-driver-role
  apiGroup: rbac.authorization.k8s.io
```
