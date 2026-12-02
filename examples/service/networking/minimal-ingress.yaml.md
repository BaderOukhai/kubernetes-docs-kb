# service/networking/minimal-ingress.yaml

> Source: [https://kubernetes.io/examples/service/networking/minimal-ingress.yaml](https://kubernetes.io/examples/service/networking/minimal-ingress.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: minimal-ingress
spec:
  ingressClassName: nginx-example
  rules:
  - http:
      paths:
      - path: /testpath
        pathType: Prefix
        backend:
          service:
            name: test
            port:
              number: 80
```
