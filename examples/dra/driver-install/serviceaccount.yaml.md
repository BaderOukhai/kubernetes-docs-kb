# dra/driver-install/serviceaccount.yaml

> Source: [https://kubernetes.io/examples/dra/driver-install/serviceaccount.yaml](https://kubernetes.io/examples/dra/driver-install/serviceaccount.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: dra-example-driver-service-account
  namespace: dra-tutorial
  labels:
    app.kubernetes.io/name: dra-example-driver
    app.kubernetes.io/instance: dra-example-driver
```
