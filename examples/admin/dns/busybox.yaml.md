# admin/dns/busybox.yaml

> Source: [https://kubernetes.io/examples/admin/dns/busybox.yaml](https://kubernetes.io/examples/admin/dns/busybox.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: busybox
  namespace: default
spec:
  containers:
  - name: busybox
    image: busybox:1.28
    command:
      - sleep
      - "3600"
    imagePullPolicy: IfNotPresent
  restartPolicy: Always
```
