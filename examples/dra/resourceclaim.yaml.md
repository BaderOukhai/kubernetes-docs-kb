# dra/resourceclaim.yaml

> Source: [https://kubernetes.io/examples/dra/resourceclaim.yaml](https://kubernetes.io/examples/dra/resourceclaim.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata:
  name: example-resource-claim
spec:
  devices:
    requests:
    - name: single-gpu-claim
      exactly:
        deviceClassName: example-device-class
        allocationMode: All
        selectors:
        - cel:
            expression: |-
              device.attributes["driver.example.com"].type == "gpu" &&
              device.capacity["driver.example.com"].memory == quantity("64Gi")
```
