# service/networking/default-ingressclass.yaml

> Source: [https://kubernetes.io/examples/service/networking/default-ingressclass.yaml](https://kubernetes.io/examples/service/networking/default-ingressclass.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  labels:
    app.kubernetes.io/component: controller
  name: example-class
  annotations:
    ingressclass.kubernetes.io/is-default-class: "true"
spec:
  controller: k8s.io/example-class
```
