# pods/pod-nginx-specific-node.yaml

> Source: [https://kubernetes.io/examples/pods/pod-nginx-specific-node.yaml](https://kubernetes.io/examples/pods/pod-nginx-specific-node.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  nodeName: foo-node # schedule pod to specific node
  containers:
  - name: nginx
    image: nginx
    imagePullPolicy: IfNotPresent
```
