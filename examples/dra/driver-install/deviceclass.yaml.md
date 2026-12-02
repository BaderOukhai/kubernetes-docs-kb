# dra/driver-install/deviceclass.yaml

> Source: [https://kubernetes.io/examples/dra/driver-install/deviceclass.yaml](https://kubernetes.io/examples/dra/driver-install/deviceclass.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: resource.k8s.io/v1
kind: DeviceClass
metadata:
  name: gpu.example.com
spec:
  selectors:
  - cel: 
      expression: "device.driver == 'gpu.example.com'"
```
