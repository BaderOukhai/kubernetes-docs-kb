# validatingadmissionpolicy/binding-with-param.yaml

> Source: [https://kubernetes.io/examples/validatingadmissionpolicy/binding-with-param.yaml](https://kubernetes.io/examples/validatingadmissionpolicy/binding-with-param.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: "replicalimit-binding-test.example.com"
spec:
  policyName: "replicalimit-policy.example.com"
  validationActions: [Deny]
  paramRef:
    name: "replica-limit-test.example.com"
    namespace: "default"
    parameterNotFoundAction: Deny
  matchResources:
    namespaceSelector:
      matchLabels:
        environment: test
```
