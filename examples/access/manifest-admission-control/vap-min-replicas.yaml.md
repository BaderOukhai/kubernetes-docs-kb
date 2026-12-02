# access/manifest-admission-control/vap-min-replicas.yaml

> Source: [https://kubernetes.io/examples/access/manifest-admission-control/vap-min-replicas.yaml](https://kubernetes.io/examples/access/manifest-admission-control/vap-min-replicas.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: "enforce-multiple-replicas-deployments"
  annotations:
    kubernetes.io/description: "Require that matching Deployments have multiple replicas"
spec:
  matchConstraints:
    resourceRules:
    - apiGroups:   ["apps"]
      apiVersions: ["v1"]
      resources:   ["deployments"]      # the Deployment API
      operations:  ["CREATE", "UPDATE"] # the API verb, converted to upper case
  validations:
    - expression: "object.spec.replicas >= 2"
```
