# admin/resource/quota-pod-deployment.yaml

> Source: [https://kubernetes.io/examples/admin/resource/quota-pod-deployment.yaml](https://kubernetes.io/examples/admin/resource/quota-pod-deployment.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pod-quota-demo
spec:
  selector:
    matchLabels:
      purpose: quota-demo
  replicas: 3
  template:
    metadata:
      labels:
        purpose: quota-demo
    spec:
      containers:
      - name: pod-quota-demo
        image: nginx
```
