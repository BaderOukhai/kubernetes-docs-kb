# validatingadmissionpolicy/failure-policy-ignore.yaml

> Source: [https://kubernetes.io/examples/validatingadmissionpolicy/failure-policy-ignore.yaml](https://kubernetes.io/examples/validatingadmissionpolicy/failure-policy-ignore.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
spec:
...
failurePolicy: Ignore # The default is "Fail"
validations:
- expression: "object.spec.xyz == params.x"
```
