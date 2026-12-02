# pods/security/seccomp/alpha/default-pod.yaml

> Source: [https://kubernetes.io/examples/pods/security/seccomp/alpha/default-pod.yaml](https://kubernetes.io/examples/pods/security/seccomp/alpha/default-pod.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: default-pod
  labels:
    app: default-pod
  annotations:
    seccomp.security.alpha.kubernetes.io/pod: runtime/default
spec:
  containers:
  - name: test-container
    image: hashicorp/http-echo:0.2.3
    args:
    - "-text=just made some syscalls!"
    securityContext:
      allowPrivilegeEscalation: false
```
