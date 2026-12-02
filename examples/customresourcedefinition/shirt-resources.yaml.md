# customresourcedefinition/shirt-resources.yaml

> Source: [https://kubernetes.io/examples/customresourcedefinition/shirt-resources.yaml](https://kubernetes.io/examples/customresourcedefinition/shirt-resources.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
---
apiVersion: stable.example.com/v1
kind: Shirt
metadata:
  name: example1
spec:
  color: blue
  size: S
---
apiVersion: stable.example.com/v1
kind: Shirt
metadata:
  name: example2
spec:
  color: blue
  size: M
---
apiVersion: stable.example.com/v1
kind: Shirt
metadata:
  name: example3
spec:
  color: green
  size: M
```
