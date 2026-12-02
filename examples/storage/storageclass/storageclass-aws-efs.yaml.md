# storage/storageclass/storageclass-aws-efs.yaml

> Source: [https://kubernetes.io/examples/storage/storageclass/storageclass-aws-efs.yaml](https://kubernetes.io/examples/storage/storageclass/storageclass-aws-efs.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
kind: StorageClass
apiVersion: storage.k8s.io/v1
metadata:
  name: efs-sc
provisioner: efs.csi.aws.com
parameters:
  provisioningMode: efs-ap
  fileSystemId: fs-92107410
  directoryPerms: "700"
```
