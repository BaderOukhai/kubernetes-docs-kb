# service/networking/network-policy-default-deny-all.yaml

> Source: [https://kubernetes.io/examples/service/networking/network-policy-default-deny-all.yaml](https://kubernetes.io/examples/service/networking/network-policy-default-deny-all.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```
