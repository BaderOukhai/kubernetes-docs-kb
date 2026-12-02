# dra/resourceclaimtemplate.yaml

> Source: [https://kubernetes.io/examples/dra/resourceclaimtemplate.yaml](https://kubernetes.io/examples/dra/resourceclaimtemplate.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata:
  name: example-resource-claim-template
spec:
  spec:
    devices:
      requests:
      - name: gpu-claim
        exactly:
          deviceClassName: example-device-class
          selectors:
            - cel:
                expression: |-
                  device.attributes["driver.example.com"].type == "gpu" &&
                  device.capacity["driver.example.com"].memory == quantity("64Gi")
```
