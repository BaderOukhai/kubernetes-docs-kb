# pods/pod-with-scheduling-gates.yaml

> Source: [https://kubernetes.io/examples/pods/pod-with-scheduling-gates.yaml](https://kubernetes.io/examples/pods/pod-with-scheduling-gates.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-pod
spec:
  schedulingGates:
  - name: example.com/foo
  - name: example.com/bar
  containers:
  - name: pause
    image: registry.k8s.io/pause:3.6
```
