# service/networking/dual-stack-preferred-ipfamilies-svc.yaml

> Source: [https://kubernetes.io/examples/service/networking/dual-stack-preferred-ipfamilies-svc.yaml](https://kubernetes.io/examples/service/networking/dual-stack-preferred-ipfamilies-svc.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
  labels:
    app.kubernetes.io/name: MyApp
spec:
  ipFamilyPolicy: PreferDualStack
  ipFamilies:
  - IPv6
  - IPv4
  selector:
    app.kubernetes.io/name: MyApp
  ports:
    - protocol: TCP
      port: 80
```
