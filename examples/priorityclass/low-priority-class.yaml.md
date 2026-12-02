# priorityclass/low-priority-class.yaml

> Source: [https://kubernetes.io/examples/priorityclass/low-priority-class.yaml](https://kubernetes.io/examples/priorityclass/low-priority-class.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: placeholder # these Pods represent placeholder capacity
value: -1000
globalDefault: false
description: "Negative priority for placeholder pods to enable overprovisioning."
```
