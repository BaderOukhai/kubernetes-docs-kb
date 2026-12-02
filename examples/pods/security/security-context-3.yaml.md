# pods/security/security-context-3.yaml

> Source: [https://kubernetes.io/examples/pods/security/security-context-3.yaml](https://kubernetes.io/examples/pods/security/security-context-3.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: security-context-demo-3
spec:
  containers:
  - name: sec-ctx-3
    image: gcr.io/google-samples/hello-app:2.0
```
