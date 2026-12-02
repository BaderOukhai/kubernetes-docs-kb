# admin/resource/pvc-limit-lower.yaml

> Source: [https://kubernetes.io/examples/admin/resource/pvc-limit-lower.yaml](https://kubernetes.io/examples/admin/resource/pvc-limit-lower.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-limit-lower
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
```
