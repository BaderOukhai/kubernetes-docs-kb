# service/networking/dual-stack-ipfamilies-ipv6.yaml

> Source: [https://kubernetes.io/examples/service/networking/dual-stack-ipfamilies-ipv6.yaml](https://kubernetes.io/examples/service/networking/dual-stack-ipfamilies-ipv6.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
  labels:
    app.kubernetes.io/name: MyApp
spec:
  ipFamilies:
  - IPv6
  selector:
    app.kubernetes.io/name: MyApp
  ports:
    - protocol: TCP
      port: 80
```
