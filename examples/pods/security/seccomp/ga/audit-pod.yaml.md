# pods/security/seccomp/ga/audit-pod.yaml

> Source: [https://kubernetes.io/examples/pods/security/seccomp/ga/audit-pod.yaml](https://kubernetes.io/examples/pods/security/seccomp/ga/audit-pod.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: audit-pod
  labels:
    app: audit-pod
spec:
  securityContext:
    seccompProfile:
      type: Localhost
      localhostProfile: profiles/audit.json
  containers:
  - name: test-container
    image: hashicorp/http-echo:1.0
    args:
    - "-text=just made some syscalls!"
    securityContext:
      allowPrivilegeEscalation: false
```
