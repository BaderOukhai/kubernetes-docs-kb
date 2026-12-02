# application/job/redis/Dockerfile

> Source: [https://kubernetes.io/examples/application/job/redis/Dockerfile](https://kubernetes.io/examples/application/job/redis/Dockerfile) · example file from the Kubernetes docs (content/en/examples)

```
FROM python
RUN pip install redis
COPY ./worker.py /worker.py
COPY ./rediswq.py /rediswq.py

CMD  python worker.py
```
