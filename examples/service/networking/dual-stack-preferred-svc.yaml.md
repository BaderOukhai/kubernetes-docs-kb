# service/networking/dual-stack-preferred-svc.yaml

> Source: [https://kubernetes.io/examples/service/networking/dual-stack-preferred-svc.yaml](https://kubernetes.io/examples/service/networking/dual-stack-preferred-svc.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
  labels:
    app.kubernetes.io/name: MyApp
spec:
  ipFamilyPolicy: PreferDualStack
  selector:
    app.kubernetes.io/name: MyApp
  ports:
    - protocol: TCP
      port: 80
```
