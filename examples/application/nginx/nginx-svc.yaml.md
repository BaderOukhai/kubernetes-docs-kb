# application/nginx/nginx-svc.yaml

> Source: [https://kubernetes.io/examples/application/nginx/nginx-svc.yaml](https://kubernetes.io/examples/application/nginx/nginx-svc.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-nginx-svc
  labels:
    app: nginx
spec:
  type: LoadBalancer
  ports:
  - port: 80
  selector:
    app: nginx
```
