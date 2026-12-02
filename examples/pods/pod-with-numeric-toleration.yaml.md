# pods/pod-with-numeric-toleration.yaml

> Source: [https://kubernetes.io/examples/pods/pod-with-numeric-toleration.yaml](https://kubernetes.io/examples/pods/pod-with-numeric-toleration.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-numeric-toleration
  labels:
    env: test
spec:
  containers:
    - name: nginx
      image: nginx
      imagePullPolicy: IfNotPresent
  tolerations:
    - key: "servicelevel.organization.example/agreed-service-level"
      operator: "Gt"
      value: "900"
      effect: "NoSchedule"
```
