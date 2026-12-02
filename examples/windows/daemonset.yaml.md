# windows/daemonset.yaml

> Source: [https://kubernetes.io/examples/windows/daemonset.yaml](https://kubernetes.io/examples/windows/daemonset.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: my-daemonset
  labels:
    app: foo
spec:
  selector:
    matchLabels:
      app: foo
  template:
    metadata:
      labels:
        app: foo
    spec:
      containers:
      - name: foo
        image: microsoft/windowsservercore:1709
      nodeSelector:
        kubernetes.io/os: windows
```
