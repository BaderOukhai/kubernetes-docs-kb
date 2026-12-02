# priority-and-fairness/health-for-strangers.yaml

> Source: [https://kubernetes.io/examples/priority-and-fairness/health-for-strangers.yaml](https://kubernetes.io/examples/priority-and-fairness/health-for-strangers.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: flowcontrol.apiserver.k8s.io/v1
kind: FlowSchema
metadata:
  name: health-for-strangers
spec:
  matchingPrecedence: 1000
  priorityLevelConfiguration:
    name: exempt
  rules:
    - nonResourceRules:
      - nonResourceURLs:
          - "/healthz"
          - "/livez"
          - "/readyz"
        verbs:
          - "*"
      subjects:
        - kind: Group
          group:
            name: "system:unauthenticated"
```
