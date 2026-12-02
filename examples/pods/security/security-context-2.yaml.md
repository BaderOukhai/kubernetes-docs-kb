# pods/security/security-context-2.yaml

> Source: [https://kubernetes.io/examples/pods/security/security-context-2.yaml](https://kubernetes.io/examples/pods/security/security-context-2.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: security-context-demo-2
spec:
  securityContext:
    runAsUser: 1000
  containers:
  - name: sec-ctx-demo-2
    image: gcr.io/google-samples/hello-app:2.0
    securityContext:
      runAsUser: 2000
      allowPrivilegeEscalation: false
```
