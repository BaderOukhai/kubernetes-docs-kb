# storage/storageclass-low-latency.yaml

> Source: [https://kubernetes.io/examples/storage/storageclass-low-latency.yaml](https://kubernetes.io/examples/storage/storageclass-low-latency.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: low-latency
  annotations:
    storageclass.kubernetes.io/is-default-class: "false"
provisioner: csi-driver.example-vendor.example
reclaimPolicy: Retain # default value is Delete
allowVolumeExpansion: true
mountOptions:
  - discard # this might enable UNMAP / TRIM at the block storage layer
volumeBindingMode: WaitForFirstConsumer
parameters:
  guaranteedReadWriteLatency: "true" # provider-specific
```
