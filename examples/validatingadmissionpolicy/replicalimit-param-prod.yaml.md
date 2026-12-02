# validatingadmissionpolicy/replicalimit-param-prod.yaml

> Source: [https://kubernetes.io/examples/validatingadmissionpolicy/replicalimit-param-prod.yaml](https://kubernetes.io/examples/validatingadmissionpolicy/replicalimit-param-prod.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: rules.example.com/v1
kind: ReplicaLimit
metadata:
  name: "replica-limit-prod.example.com"
maxReplicas: 100
```
