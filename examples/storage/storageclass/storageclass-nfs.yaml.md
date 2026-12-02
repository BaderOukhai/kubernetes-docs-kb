# storage/storageclass/storageclass-nfs.yaml

> Source: [https://kubernetes.io/examples/storage/storageclass/storageclass-nfs.yaml](https://kubernetes.io/examples/storage/storageclass/storageclass-nfs.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: example-nfs
provisioner: example.com/external-nfs
parameters:
  server: nfs-server.example.com
  path: /share
  readOnly: "false"
```
