# pods/security/seccomp/kind.yaml

> Source: [https://kubernetes.io/examples/pods/security/seccomp/kind.yaml](https://kubernetes.io/examples/pods/security/seccomp/kind.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: kind.x-k8s.io/v1alpha4
kind: Cluster
nodes:
- role: control-plane
  extraMounts:
  - hostPath: "./profiles"
    containerPath: "/var/lib/kubelet/seccomp/profiles"
```
