# security/example-baseline-pod.yaml

> Source: [https://kubernetes.io/examples/security/example-baseline-pod.yaml](https://kubernetes.io/examples/security/example-baseline-pod.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
    - image: nginx
      name: nginx
      ports:
        - containerPort: 80
```
