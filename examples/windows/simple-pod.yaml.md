# windows/simple-pod.yaml

> Source: [https://kubernetes.io/examples/windows/simple-pod.yaml](https://kubernetes.io/examples/windows/simple-pod.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: iis
  labels:
    name: iis
spec:
  containers:
    - name: iis
      image: microsoft/iis:windowsservercore-1709
      ports:
        - containerPort: 80
  nodeSelector:
    "kubernetes.io/os": windows
```
