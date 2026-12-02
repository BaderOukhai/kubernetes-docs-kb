# service/networking/network-policy-default-deny-ingress.yaml

> Source: [https://kubernetes.io/examples/service/networking/network-policy-default-deny-ingress.yaml](https://kubernetes.io/examples/service/networking/network-policy-default-deny-ingress.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
spec:
  podSelector: {}
  policyTypes:
  - Ingress
```
