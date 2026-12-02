# service/access/frontend-deployment.yaml

> Source: [https://kubernetes.io/examples/service/access/frontend-deployment.yaml](https://kubernetes.io/examples/service/access/frontend-deployment.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  selector:
    matchLabels:
      app: hello
      tier: frontend
      track: stable
  replicas: 1
  template:
    metadata:
      labels:
        app: hello
        tier: frontend
        track: stable
    spec:
      containers:
        - name: nginx
          image: "gcr.io/google-samples/hello-frontend:1.0"
          lifecycle:
            preStop:
              exec:
                command: ["/usr/sbin/nginx","-s","quit"]
...
```
