# validatingadmissionpolicy/binding-with-param-prod.yaml

> Source: [https://kubernetes.io/examples/validatingadmissionpolicy/binding-with-param-prod.yaml](https://kubernetes.io/examples/validatingadmissionpolicy/binding-with-param-prod.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: "replicalimit-binding-nontest"
spec:
  policyName: "replicalimit-policy.example.com"
  validationActions: [Deny]
  paramRef:
    name: "replica-limit-prod.example.com"
    namespace: "default"
    parameterNotFoundAction: Deny
  matchResources:
    namespaceSelector:
      matchExpressions:
      - key: environment
        operator: NotIn
        values:
        - test
```
