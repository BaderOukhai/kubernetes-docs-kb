# dra/driver-install/priorityclass.yaml

> Source: [https://kubernetes.io/examples/dra/driver-install/priorityclass.yaml](https://kubernetes.io/examples/dra/driver-install/priorityclass.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: dra-driver-high-priority
value: 1000000
globalDefault: false
description: "This priority class should be used for DRA driver pods only."
```
