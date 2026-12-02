# admin/resource/storagelimits.yaml

> Source: [https://kubernetes.io/examples/admin/resource/storagelimits.yaml](https://kubernetes.io/examples/admin/resource/storagelimits.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: storagelimits
spec:
  limits:
  - type: PersistentVolumeClaim
    max:
      storage: 2Gi
    min:
      storage: 1Gi
```
