# service/networking/network-policy-allow-all-ingress.yaml

> Source: [https://kubernetes.io/examples/service/networking/network-policy-allow-all-ingress.yaml](https://kubernetes.io/examples/service/networking/network-policy-allow-all-ingress.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-all-ingress
spec:
  podSelector: {}
  ingress:
  - {}
  policyTypes:
  - Ingress
```
