# Kubernetes API

> Source: [https://kubernetes.io/docs/reference/kubernetes-api/](https://kubernetes.io/docs/reference/kubernetes-api/) · Kubernetes v1.37 official docs (kubernetes/website)

Kubernetes' API is the HTTP API that lets users, cluster components, and external components communicate with one another and query or manipulate the state of Kubernetes objects.

Kubernetes resources and "records of intent" are all stored as API objects, and modified via RESTful calls to the API. The API allows configuration to be managed in a declarative way. Users can interact with the Kubernetes API directly, or via tools like `kubectl`. The core Kubernetes API is flexible and can also be extended to support custom resources.
