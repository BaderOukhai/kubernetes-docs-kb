# service/simple-service.yaml

> Source: [https://kubernetes.io/examples/service/simple-service.yaml](https://kubernetes.io/examples/service/simple-service.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app.kubernetes.io/name: MyApp
  ports:
    - protocol: TCP
      port: 80
      targetPort: 9376
```
