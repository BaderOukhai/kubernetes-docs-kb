# service/networking/network-policy-allow-all-egress.yaml

> Source: [https://kubernetes.io/examples/service/networking/network-policy-allow-all-egress.yaml](https://kubernetes.io/examples/service/networking/network-policy-allow-all-egress.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-all-egress
spec:
  podSelector: {}
  egress:
  - {}
  policyTypes:
  - Egress
```
