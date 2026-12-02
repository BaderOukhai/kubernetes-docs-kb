# pods/pod-with-toleration.yaml

> Source: [https://kubernetes.io/examples/pods/pod-with-toleration.yaml](https://kubernetes.io/examples/pods/pod-with-toleration.yaml) · example file from the Kubernetes docs (content/en/examples)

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
  tolerations:
  - key: "example-key"
    operator: "Exists"
    effect: "NoSchedule"
```
