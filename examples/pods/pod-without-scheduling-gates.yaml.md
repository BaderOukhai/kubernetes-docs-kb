# pods/pod-without-scheduling-gates.yaml

> Source: [https://kubernetes.io/examples/pods/pod-without-scheduling-gates.yaml](https://kubernetes.io/examples/pods/pod-without-scheduling-gates.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-pod
spec:
  containers:
  - name: pause
    image: registry.k8s.io/pause:3.6
```
