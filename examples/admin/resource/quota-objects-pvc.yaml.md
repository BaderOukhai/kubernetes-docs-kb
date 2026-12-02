# admin/resource/quota-objects-pvc.yaml

> Source: [https://kubernetes.io/examples/admin/resource/quota-objects-pvc.yaml](https://kubernetes.io/examples/admin/resource/quota-objects-pvc.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-quota-demo
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 3Gi
```
