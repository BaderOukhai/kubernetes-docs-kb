# pods/security/security-context-4.yaml

> Source: [https://kubernetes.io/examples/pods/security/security-context-4.yaml](https://kubernetes.io/examples/pods/security/security-context-4.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: security-context-demo-4
spec:
  containers:
  - name: sec-ctx-4
    image: gcr.io/google-samples/hello-app:2.0
    securityContext:
      capabilities:
        add: ["NET_ADMIN", "SYS_TIME"]
```
