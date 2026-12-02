# service/networking/test-ingress.yaml

> Source: [https://kubernetes.io/examples/service/networking/test-ingress.yaml](https://kubernetes.io/examples/service/networking/test-ingress.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: test-ingress
spec:
  defaultBackend:
    service:
      name: test
      port:
        number: 80
```
