# application/canary/app-service.yaml

> Source: [https://kubernetes.io/examples/application/canary/app-service.yaml](https://kubernetes.io/examples/application/canary/app-service.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: rollout-demo-service
  labels:
    app.kubernetes.io/name: rollout-demo
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: rollout-demo
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8080
```
