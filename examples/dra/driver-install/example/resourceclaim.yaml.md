# dra/driver-install/example/resourceclaim.yaml

> Source: [https://kubernetes.io/examples/dra/driver-install/example/resourceclaim.yaml](https://kubernetes.io/examples/dra/driver-install/example/resourceclaim.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata:
 name: some-gpu
 namespace: dra-tutorial
spec:
   devices:
     requests:
     - name: some-gpu
       exactly:
         deviceClassName: gpu.example.com
         selectors:
         - cel:
             expression: "device.capacity['gpu.example.com'].memory.compareTo(quantity('10Gi')) >= 0"
```
