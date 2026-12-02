# policy/gold-vac-pvc.yaml

> Source: [https://kubernetes.io/examples/policy/gold-vac-pvc.yaml](https://kubernetes.io/examples/policy/gold-vac-pvc.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: gold-vac-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
  storageClassName:  # change this to the name of the storage class you want to use
  volumeAttributesClassName: gold
```
