# pods/inject/pod-secret-envFrom.yaml

> Source: [https://kubernetes.io/examples/pods/inject/pod-secret-envFrom.yaml](https://kubernetes.io/examples/pods/inject/pod-secret-envFrom.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: envfrom-secret
spec:
  containers:
  - name: envars-test-container
    image: nginx
    envFrom:
    - secretRef:
        name: test-secret
```
