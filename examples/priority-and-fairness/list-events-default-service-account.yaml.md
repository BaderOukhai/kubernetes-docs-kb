# priority-and-fairness/list-events-default-service-account.yaml

> Source: [https://kubernetes.io/examples/priority-and-fairness/list-events-default-service-account.yaml](https://kubernetes.io/examples/priority-and-fairness/list-events-default-service-account.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: flowcontrol.apiserver.k8s.io/v1
kind: FlowSchema
metadata:
  name: list-events-default-service-account
spec:
  distinguisherMethod:
    type: ByUser
  matchingPrecedence: 8000
  priorityLevelConfiguration:
    name: catch-all
  rules:
    - resourceRules:
      - apiGroups:
          - '*'
        namespaces:
          - default
        resources:
          - events
        verbs:
          - list
      subjects:
        - kind: ServiceAccount
          serviceAccount:
            name: default
            namespace: default
```
