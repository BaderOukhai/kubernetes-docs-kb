# dra/deviceclass.yaml

> Source: [https://kubernetes.io/examples/dra/deviceclass.yaml](https://kubernetes.io/examples/dra/deviceclass.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: resource.k8s.io/v1
kind: DeviceClass
metadata:
  name: example-device-class
spec:
  selectors:
  - cel:
      expression: |-
        device.driver == "driver.example.com"
```
