# admin/resource/quota-objects-pvc-2.yaml

> Source: [https://kubernetes.io/examples/admin/resource/quota-objects-pvc-2.yaml](https://kubernetes.io/examples/admin/resource/quota-objects-pvc-2.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-quota-demo-2
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 4Gi
```
