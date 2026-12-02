# service/networking/example-ingress.yaml

> Source: [https://kubernetes.io/examples/service/networking/example-ingress.yaml](https://kubernetes.io/examples/service/networking/example-ingress.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: example-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: hello-world.example
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 8080
```
