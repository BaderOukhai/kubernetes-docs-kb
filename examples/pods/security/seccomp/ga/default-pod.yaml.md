# pods/security/seccomp/ga/default-pod.yaml

> Source: [https://kubernetes.io/examples/pods/security/seccomp/ga/default-pod.yaml](https://kubernetes.io/examples/pods/security/seccomp/ga/default-pod.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: default-pod
  labels:
    app: default-pod
spec:
  securityContext:
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: test-container
    image: hashicorp/http-echo:1.0
    args:
    - "-text=just made some more syscalls!"
    securityContext:
      allowPrivilegeEscalation: false
```
