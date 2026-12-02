# secret/dockercfg-secret.yaml

> Source: [https://kubernetes.io/examples/secret/dockercfg-secret.yaml](https://kubernetes.io/examples/secret/dockercfg-secret.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: secret-dockercfg
type: kubernetes.io/dockercfg
data:
  .dockercfg: |
    eyJhdXRocyI6eyJodHRwczovL2V4YW1wbGUvdjEvIjp7ImF1dGgiOiJvcGVuc2VzYW1lIn19fQo=
```
