# service/access/frontend-service.yaml

> Source: [https://kubernetes.io/examples/service/access/frontend-service.yaml](https://kubernetes.io/examples/service/access/frontend-service.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
---
apiVersion: v1
kind: Service
metadata:
  name: frontend
spec:
  selector:
    app: hello
    tier: frontend
  ports:
  - protocol: "TCP"
    port: 80
    targetPort: 80
  type: LoadBalancer
...
```
