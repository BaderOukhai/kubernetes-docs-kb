# service/access/Dockerfile

> Source: [https://kubernetes.io/examples/service/access/Dockerfile](https://kubernetes.io/examples/service/access/Dockerfile) · example file from the Kubernetes docs (content/en/examples)

```
FROM nginx:1.17.3

RUN rm /etc/nginx/conf.d/default.conf
COPY frontend-nginx.conf /etc/nginx/conf.d
```
