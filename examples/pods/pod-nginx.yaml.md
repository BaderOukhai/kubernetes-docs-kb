# pods/pod-nginx.yaml

> Source: [https://kubernetes.io/examples/pods/pod-nginx.yaml](https://kubernetes.io/examples/pods/pod-nginx.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  labels:
    env: test
spec:
  containers:
  - name: nginx
    image: nginx
    imagePullPolicy: IfNotPresent
  nodeSelector:
    disktype: ssd
```
