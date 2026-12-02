# service/networking/namespaced-params.yaml

> Source: [https://kubernetes.io/examples/service/networking/namespaced-params.yaml](https://kubernetes.io/examples/service/networking/namespaced-params.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  name: external-lb
spec:
  controller: example.com/ingress-controller
  parameters:
    apiGroup: k8s.example.com
    kind: IngressParameters
    name: external-lb
    namespace: external-configuration
    scope: Namespace
```
