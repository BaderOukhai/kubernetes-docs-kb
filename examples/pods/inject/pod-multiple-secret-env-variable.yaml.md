# pods/inject/pod-multiple-secret-env-variable.yaml

> Source: [https://kubernetes.io/examples/pods/inject/pod-multiple-secret-env-variable.yaml](https://kubernetes.io/examples/pods/inject/pod-multiple-secret-env-variable.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: envvars-multiple-secrets
spec:
  containers:
  - name: envars-test-container
    image: nginx
    env:
    - name: BACKEND_USERNAME
      valueFrom:
        secretKeyRef:
          name: backend-user
          key: backend-username
    - name: DB_USERNAME
      valueFrom:
        secretKeyRef:
          name: db-user
          key: db-username
```
