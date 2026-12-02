# controllers/job.yaml

> Source: [https://kubernetes.io/examples/controllers/job.yaml](https://kubernetes.io/examples/controllers/job.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: pi
spec:
  template:
    spec:
      containers:
      - name: pi
        image: perl:5.34.0
        command: ["perl",  "-Mbignum=bpi", "-wle", "print bpi(2000)"]
      restartPolicy: Never
  backoffLimit: 4
```
