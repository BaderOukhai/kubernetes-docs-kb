# storage/storageclass/storageclass-local.yaml

> Source: [https://kubernetes.io/examples/storage/storageclass/storageclass-local.yaml](https://kubernetes.io/examples/storage/storageclass/storageclass-local.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-storage
provisioner: kubernetes.io/no-provisioner # indicates that this StorageClass does not support automatic provisioning
volumeBindingMode: WaitForFirstConsumer
```
