# pods/emptydir-volume-mode.yaml

> Source: [https://kubernetes.io/examples/pods/emptydir-volume-mode.yaml](https://kubernetes.io/examples/pods/emptydir-volume-mode.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: emptydir-mode-demo
spec:
  containers:
  - image: registry.k8s.io/busybox
    name: test-container
    command: ["sleep", "3600"]
    volumeMounts:
    - mountPath: /tmp
      name: tmp-volume
  volumes:
  - name: tmp-volume
    emptyDir:
      mode: 01777
```
