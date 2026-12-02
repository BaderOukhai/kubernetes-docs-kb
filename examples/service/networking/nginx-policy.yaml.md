# service/networking/nginx-policy.yaml

> Source: [https://kubernetes.io/examples/service/networking/nginx-policy.yaml](https://kubernetes.io/examples/service/networking/nginx-policy.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: access-nginx
spec:
  podSelector:
    matchLabels:
      app: nginx
  ingress:
  - from:
    - podSelector:
        matchLabels:
          access: "true"
```
