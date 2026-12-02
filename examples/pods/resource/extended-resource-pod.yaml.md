# pods/resource/extended-resource-pod.yaml

> Source: [https://kubernetes.io/examples/pods/resource/extended-resource-pod.yaml](https://kubernetes.io/examples/pods/resource/extended-resource-pod.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: extended-resource-demo
spec:
  containers:
  - name: extended-resource-demo-ctr
    image: nginx
    resources:
      requests:
        example.com/dongle: 3
      limits:
        example.com/dongle: 3
```
