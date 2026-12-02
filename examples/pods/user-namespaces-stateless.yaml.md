# pods/user-namespaces-stateless.yaml

> Source: [https://kubernetes.io/examples/pods/user-namespaces-stateless.yaml](https://kubernetes.io/examples/pods/user-namespaces-stateless.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: userns
spec:
  hostUsers: false
  containers:
  - name: shell
    command: ["sleep", "infinity"]
    image: debian
```
