# storage/storageclass/storageclass-ceph-rbd.yaml

> Source: [https://kubernetes.io/examples/storage/storageclass/storageclass-ceph-rbd.yaml](https://kubernetes.io/examples/storage/storageclass/storageclass-ceph-rbd.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast
provisioner: kubernetes.io/rbd # This provisioner is deprecated
parameters:
  monitors: 198.19.254.105:6789
  adminId: kube
  adminSecretName: ceph-secret
  adminSecretNamespace: kube-system
  pool: kube
  userId: kube
  userSecretName: ceph-secret-user
  userSecretNamespace: default
  fsType: ext4
  imageFormat: "2"
  imageFeatures: "layering"
```
