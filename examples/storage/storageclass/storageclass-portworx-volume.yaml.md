# storage/storageclass/storageclass-portworx-volume.yaml

> Source: [https://kubernetes.io/examples/storage/storageclass/storageclass-portworx-volume.yaml](https://kubernetes.io/examples/storage/storageclass/storageclass-portworx-volume.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: portworx-io-priority-high
provisioner: kubernetes.io/portworx-volume # This provisioner is deprecated
parameters:
  repl: "1"
  snap_interval: "70"
  priority_io: "high"
```
