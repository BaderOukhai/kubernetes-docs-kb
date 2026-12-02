# pods/pod-configmap-envFrom.yaml

> Source: [https://kubernetes.io/examples/pods/pod-configmap-envFrom.yaml](https://kubernetes.io/examples/pods/pod-configmap-envFrom.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: dapi-test-pod
spec:
  containers:
    - name: test-container
      image: registry.k8s.io/busybox:1.27.2
      command: [ "/bin/sh", "-c", "env" ]
      envFrom:
      - configMapRef:
          name: special-config
  restartPolicy: Never
```
