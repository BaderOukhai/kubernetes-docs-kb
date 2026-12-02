# admin/resource/pvc-limit-greater.yaml

> Source: [https://kubernetes.io/examples/admin/resource/pvc-limit-greater.yaml](https://kubernetes.io/examples/admin/resource/pvc-limit-greater.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-limit-greater
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
```
