# admin/resource/quota-objects.yaml

> Source: [https://kubernetes.io/examples/admin/resource/quota-objects.yaml](https://kubernetes.io/examples/admin/resource/quota-objects.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: object-quota-demo
spec:
  hard:
    persistentvolumeclaims: "1"
    services.loadbalancers: "2"
    services.nodeports: "0"
```
