# application/job/redis/job.yaml

> Source: [https://kubernetes.io/examples/application/job/redis/job.yaml](https://kubernetes.io/examples/application/job/redis/job.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: job-wq-2
spec:
  parallelism: 2
  template:
    metadata:
      name: job-wq-2
    spec:
      containers:
      - name: c
        image: gcr.io/myproject/job-wq-2
      restartPolicy: OnFailure
```
