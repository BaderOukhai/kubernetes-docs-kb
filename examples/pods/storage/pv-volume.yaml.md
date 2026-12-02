# pods/storage/pv-volume.yaml

> Source: [https://kubernetes.io/examples/pods/storage/pv-volume.yaml](https://kubernetes.io/examples/pods/storage/pv-volume.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: task-pv-volume
  labels:
    type: local
spec:
  storageClassName: manual
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/mnt/data"
```
