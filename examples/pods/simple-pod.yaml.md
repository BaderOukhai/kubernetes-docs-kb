# pods/simple-pod.yaml

> Source: [https://kubernetes.io/examples/pods/simple-pod.yaml](https://kubernetes.io/examples/pods/simple-pod.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.14.2
    ports:
    - containerPort: 80
```
