# application/job/rabbitmq/rabbitmq-service.yaml

> Source: [https://kubernetes.io/examples/application/job/rabbitmq/rabbitmq-service.yaml](https://kubernetes.io/examples/application/job/rabbitmq/rabbitmq-service.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Service
metadata:
  labels:
    component: rabbitmq
  name: rabbitmq-service
spec:
  ports:
  - port: 5672
  selector:
    app.kubernetes.io/name: task-queue
    app.kubernetes.io/component: rabbitmq
```
