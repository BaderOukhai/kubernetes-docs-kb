# admin/dns/dnsutils.yaml

> Source: [https://kubernetes.io/examples/admin/dns/dnsutils.yaml](https://kubernetes.io/examples/admin/dns/dnsutils.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: dnsutils
  namespace: default
spec:
  containers:
  - name: dnsutils
    image: registry.k8s.io/e2e-test-images/agnhost:2.39
    imagePullPolicy: IfNotPresent
  restartPolicy: Always
```
