# application/job/rabbitmq/job.yaml

> Source: [https://kubernetes.io/examples/application/job/rabbitmq/job.yaml](https://kubernetes.io/examples/application/job/rabbitmq/job.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: job-wq-1
spec:
  completions: 8
  parallelism: 2
  template:
    metadata:
      name: job-wq-1
    spec:
      containers:
      - name: c
        image: gcr.io/<project>/job-wq-1
        env:
        - name: BROKER_URL
          value: amqp://guest:guest@rabbitmq-service:5672
        - name: QUEUE
          value: job1
      restartPolicy: OnFailure
```
