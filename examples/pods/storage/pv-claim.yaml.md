# pods/storage/pv-claim.yaml

> Source: [https://kubernetes.io/examples/pods/storage/pv-claim.yaml](https://kubernetes.io/examples/pods/storage/pv-claim.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: task-pv-claim
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 3Gi
```
