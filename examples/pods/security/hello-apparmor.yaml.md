# pods/security/hello-apparmor.yaml

> Source: [https://kubernetes.io/examples/pods/security/hello-apparmor.yaml](https://kubernetes.io/examples/pods/security/hello-apparmor.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hello-apparmor
spec:
  securityContext:
    appArmorProfile:
      type: Localhost
      localhostProfile: k8s-apparmor-example-deny-write
  containers:
  - name: hello
    image: busybox:1.28
    command: [ "sh", "-c", "echo 'Hello AppArmor!' && sleep 1h" ]
```
