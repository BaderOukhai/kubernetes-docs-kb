# application/job/job-tmpl.yaml

> Source: [https://kubernetes.io/examples/application/job/job-tmpl.yaml](https://kubernetes.io/examples/application/job/job-tmpl.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: process-item-$ITEM
  labels:
    jobgroup: jobexample
spec:
  template:
    metadata:
      name: jobexample
      labels:
        jobgroup: jobexample
    spec:
      containers:
      - name: c
        image: busybox:1.28
        command: ["sh", "-c", "echo Processing item $ITEM && sleep 5"]
      restartPolicy: Never
```
