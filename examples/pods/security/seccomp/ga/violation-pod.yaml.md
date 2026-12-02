# pods/security/seccomp/ga/violation-pod.yaml

> Source: [https://kubernetes.io/examples/pods/security/seccomp/ga/violation-pod.yaml](https://kubernetes.io/examples/pods/security/seccomp/ga/violation-pod.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: violation-pod
  labels:
    app: violation-pod
spec:
  securityContext:
    seccompProfile:
      type: Localhost
      localhostProfile: profiles/violation.json
  containers:
  - name: test-container
    image: hashicorp/http-echo:1.0
    args:
    - "-text=just made some syscalls!"
    securityContext:
      allowPrivilegeEscalation: false
```
