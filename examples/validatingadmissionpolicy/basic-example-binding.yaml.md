# validatingadmissionpolicy/basic-example-binding.yaml

> Source: [https://kubernetes.io/examples/validatingadmissionpolicy/basic-example-binding.yaml](https://kubernetes.io/examples/validatingadmissionpolicy/basic-example-binding.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: "demo-binding-test.example.com"
spec:
  policyName: "demo-policy.example.com"
  validationActions: [Deny]
  matchResources:
    namespaceSelector:
      matchLabels:
        environment: test
```
