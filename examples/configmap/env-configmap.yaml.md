# configmap/env-configmap.yaml

> Source: [https://kubernetes.io/examples/configmap/env-configmap.yaml](https://kubernetes.io/examples/configmap/env-configmap.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: env-configmap
spec:
  containers:
    - name: app
      command: ["/bin/sh", "-c", "printenv"]
      image: busybox:latest
      envFrom:
        - configMapRef:
            name: myconfigmap
```
