# service/networking/network-policy-default-deny-egress.yaml

> Source: [https://kubernetes.io/examples/service/networking/network-policy-default-deny-egress.yaml](https://kubernetes.io/examples/service/networking/network-policy-default-deny-egress.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
spec:
  podSelector: {}
  policyTypes:
  - Egress
```
