# access/certificate-signing-request/clusterrole-create.yaml

> Source: [https://kubernetes.io/examples/access/certificate-signing-request/clusterrole-create.yaml](https://kubernetes.io/examples/access/certificate-signing-request/clusterrole-create.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: csr-creator
rules:
- apiGroups:
  - certificates.k8s.io
  resources:
  - certificatesigningrequests
  verbs:
  - create
  - get
  - list
  - watch
```
