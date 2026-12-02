# secret/ssh-auth-secret.yaml

> Source: [https://kubernetes.io/examples/secret/ssh-auth-secret.yaml](https://kubernetes.io/examples/secret/ssh-auth-secret.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: secret-ssh-auth
type: kubernetes.io/ssh-auth
data:
  # the data is abbreviated in this example
  ssh-privatekey: |
    UG91cmluZzYlRW1vdGljb24lU2N1YmE=
```
