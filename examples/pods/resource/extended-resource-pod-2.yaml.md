# pods/resource/extended-resource-pod-2.yaml

> Source: [https://kubernetes.io/examples/pods/resource/extended-resource-pod-2.yaml](https://kubernetes.io/examples/pods/resource/extended-resource-pod-2.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: extended-resource-demo-2
spec:
  containers:
  - name: extended-resource-demo-2-ctr
    image: nginx
    resources:
      requests:
        example.com/dongle: 2
      limits:
        example.com/dongle: 2
```
