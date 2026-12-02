# application/job/rabbitmq/worker.py

> Source: [https://kubernetes.io/examples/application/job/rabbitmq/worker.py](https://kubernetes.io/examples/application/job/rabbitmq/worker.py) · example file from the Kubernetes docs (content/en/examples)

```python
#!/usr/bin/env python

# Just prints standard out and sleeps for 10 seconds.
import sys
import time
print("Processing " + sys.stdin.readlines()[0])
time.sleep(10)
```
