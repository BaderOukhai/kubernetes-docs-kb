# validatingadmissionpolicy/replicalimit-param.yaml

> Source: [https://kubernetes.io/examples/validatingadmissionpolicy/replicalimit-param.yaml](https://kubernetes.io/examples/validatingadmissionpolicy/replicalimit-param.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: rules.example.com/v1
kind: ReplicaLimit
metadata:
  name: "replica-limit-test.example.com"
  namespace: "default"
maxReplicas: 3
```
