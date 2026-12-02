# pods/inject/pod-single-secret-env-variable.yaml

> Source: [https://kubernetes.io/examples/pods/inject/pod-single-secret-env-variable.yaml](https://kubernetes.io/examples/pods/inject/pod-single-secret-env-variable.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: env-single-secret
spec:
  containers:
  - name: envars-test-container
    image: nginx
    env:
    - name: SECRET_USERNAME
      valueFrom:
        secretKeyRef:
          name: backend-user
          key: backend-username
```
