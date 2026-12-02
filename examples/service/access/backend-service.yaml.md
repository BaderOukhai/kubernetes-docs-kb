# service/access/backend-service.yaml

> Source: [https://kubernetes.io/examples/service/access/backend-service.yaml](https://kubernetes.io/examples/service/access/backend-service.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
---
apiVersion: v1
kind: Service
metadata:
  name: hello
spec:
  selector:
    app: hello
    tier: backend
  ports:
  - protocol: TCP
    port: 80
    targetPort: http
...
```
